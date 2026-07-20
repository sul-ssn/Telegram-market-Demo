# Telegram-бот для продажи цифровых товаров

Продакшн Telegram-бот, продающий цифровые товары (подписки, подарочные карты, игровая валюта) реальным платящим клиентам. Разработан и поддерживается одним человеком, работает 24/7 на Railway, обрабатывает живые платежи и автоматическую выдачу товара.

> **Важно:** это кейс-стади, а не сам репозиторий. Бот обслуживает реальных клиентов с реальными поставщиками и ценами, поэтому исходный код закрыт — здесь разбор архитектуры и несколько инженерных задач, код местами обобщён/переименован там, где он касается бизнес-специфики.

## Стек

`Python 3.12` · `aiogram 3` (Telegram Bot API) · `PostgreSQL` · `aiohttp` (вебхук-сервер + админка) · `Jinja2` · Telegram **Mini App** (WebApp) для самообслуживания · Railway (хостинг, Postgres, деплой по git push)

## Что делает бот

- Каталог из 90+ товаров в нескольких категориях, у каждого — свой механизм выдачи
- Оформление заказа — многошаговый FSM-флоу: выбор товара → оплата (баланс / карта / Telegram Stars) → выдача
- Выдача **подключаемая для каждого товара**: одни товары получают код через API поставщика вживую, другие — из заранее закупленного пула кодов с fallback между каналами, третьи уходят оператору в ручную очередь
- Веб-админка (отдельно от бота) — управление каталогом/ценами/остатками, поиск заказов, видимость по каналам
- Mini App для клиентов: история заказов, погашение ваучеров, статус заказа в реальном времени — вместо `window.prompt()`-диалогов нормальный интерфейс внутри Telegram

```mermaid
flowchart LR
    U[Клиент в Telegram] -->|FSM checkout| B[Бот]
    B -->|создание заказа| DB[(PostgreSQL)]
    B -->|оплата| PAY[Платёжный провайдер]
    B -->|выдача| ROUTER{Роутер доставки}
    ROUTER -->|API вживую| P1[Поставщик A]
    ROUTER -->|пул кодов + fallback| P2[Поставщик B / C / D]
    ROUTER -->|нужен человек| OPS[Очередь оператора]
    ADMIN[Веб-админка] --> DB
    MINI[Mini App / WebApp] --> DB
```

## Инженерные задачи, которые стоит показать

### 1. Выдача через несколько каналов с автоматическим fallback

Некоторые товары можно выдать через разных поставщиков с разной надёжностью и остатками. Вместо жёсткого фейла при отсутствии кода или ошибке у одного канала, доставка проходит по цепочке fallback и фейлит заказ только после того, как перепробованы все каналы:

```python
async def activate_with_fallback(order_id: str, account_id: str) -> ActivationResult:
    channels = [
        (channel_a, "A"),
        (channel_b, "B"),
        (channel_c, "C"),
    ]
    errors: list[str] = []
    for activate, name in channels:
        code = pop_stock_code(channel=name)
        if not code:
            errors.append(f"{name}: нет кодов на складе")
            continue
        try:
            return await activate(code, account_id)
        except TemporaryProviderError as exc:
            release_stock_code(code, channel=name)  # код не израсходован, вернуть обратно
            errors.append(f"{name}: {exc}")
            continue
        except PermanentCodeError as exc:
            mark_code_bad(code, channel=name, reason=str(exc))  # сжечь код, не ретраить
            errors.append(f"{name}: {exc}")
            continue
    raise ActivationError("; ".join(errors))
```

Разделение на *временную* ошибку провайдера (сетевой сбой, рейт-лимит — код возвращается в пул) и *постоянную* (код уже использован, невалиден — код сжигается) — то, что держит счётчики остатков честными на тысячах заказов.

### 2. Идемпотентность при повторных нажатиях

Реальный баг, найденный по обращению клиента: из-за лага клиент нажал inline-кнопку подтверждения 2-3 раза подряд. Каждое нажатие запускало независимый callback-хендлер, и ни один из них не проверял, не обрабатывается ли заказ уже — поэтому каждое нажатие независимо забирало новый код и выдавало его, по цене одного заказа.

Фикс — атомарный «захват» строки заказа, чтобы выигрывал только первый из параллельных хендлеров:

```python
def begin_order_processing(self, order_id: int, user_id: int) -> dict | None:
    """Атомарно переводит заказ из 'paid' в 'processing'.
    Возвращает processing_started=False, если заказ уже захвачен другим хендлером."""
    with self._connect() as conn:
        cur = conn.cursor(cursor_factory=RealDictCursor)
        cur.execute(
            """
            UPDATE orders SET status = 'processing'
            WHERE id = %s AND user_id = %s AND status = 'paid'
            RETURNING *
            """,
            (order_id, user_id),
        )
        row = cur.fetchone()
        if row:
            return {**dict(row), "processing_started": True}
        cur.execute("SELECT * FROM orders WHERE id = %s", (order_id,))
        row = cur.fetchone()
        return {**dict(row), "processing_started": False} if row else None
```

```python
@router.callback_query(F.data.startswith("order:confirm:"))
async def confirm_delivery(callback: CallbackQuery, db: Database) -> None:
    order_id = int(callback.data.split(":")[-1])
    state = db.begin_order_processing(order_id, callback.from_user.id)
    if not state or not state["processing_started"]:
        await callback.answer("Заказ уже обрабатывается.", show_alert=True)
        return
    # ... сюда доходит только одно из параллельных нажатий
```

Тот же паттерн, что и SQL `SELECT ... FOR UPDATE SKIP LOCKED` в очереди задач, просто выраженный одним условным `UPDATE ... RETURNING`.

### 3. Защита от «протухшего» состояния в долгоживущем FSM

`state.update_data()` в aiogram **мёрджит** данные в существующий словарь состояния, а не заменяет его целиком. В флоу с большим числом веток (разные типы товаров используют одни и те же состояния) забытый флаг из более раннего, брошенного заказа мог незаметно пережить и попасть в совершенно другую, позднейшую покупку — и неправильно её маршрутизировать. Фикс — перепроверять такой флаг по свежему чтению из БД для *текущего* заказа, а не доверять слепо тому, что лежит в состоянии:

```python
async def handle_activation_input(message: Message, state: FSMContext, db: Database) -> None:
    data = await state.get_data()
    order = db.get_order(data["order_id"])
    # никогда не доверяем флагу состояния, выставленному в другом, несвязанном флоу
    is_special_flow = order["product_key"] == SPECIAL_PRODUCT_KEY
    if is_special_flow:
        await handle_special_flow(message, state, db)
    else:
        await handle_default_flow(message, state, db)
```

## Результаты

- Разработан и поддерживается одним человеком: каталог, оформление заказа, доставка, админка и Mini App
- Работает вживую с реальным объёмом платежей и круглосуточной автоматической выдачей по десятку+ категорий товаров
- *(сюда можно добавить свои цифры: аптайм, объём заказов, время ответа и т.д.)*

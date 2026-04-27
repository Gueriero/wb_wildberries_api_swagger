# Wildberries Seller API

OpenAPI 3.0 спецификации для API личного кабинета продавца Wildberries.

## Содержание

| Файл | Описание |
|------|---------|
| `general.yaml` | Общая информация, авторизация, токены, статус-коды |
| `work_with_goos.yaml` | Товары, категории, характеристики, медиафайлы, цены, остатки |
| `orders_DBW.yaml` | Заказы с доставкой курьером WB |
| `orders_DBS.yaml` | Заказы Delivery by Seller |
| `orders_in-store-pickup.yaml` | Заказы с самовывозом |
| `ordes_FBS.yaml` | Заказы Fulfillment by Seller |
| `orders_reports.yaml` | Отчёты: остатки, продажи, возвраты, удержания |
| `orders_customer-communication.yaml` | Общение с покупателями, отзывы, чаты |
| `orders_marketing.yaml` | Кампании продвижения и медиакампании |
| `orders_tariffs.yaml` | Тарифы и комиссии |
| `orders_fbw.yaml` | Поставки FBW |
| `orders_finances.yaml` | Баланс, финансовые отчёты, документы |
| `analitics_data.yaml` | Аналитика, воронка продаж, поисковые запросы |

## API серверы

- `https://common-api.wildberries.ru` — общие эндпоинты
- `https://content-api.wildberries.ru` — контент товаров
- `https://marketplace-api.wildberries.ru` — заказы
- `https://statistics-api.wildberries.ru` — статистика
- `https://supplier-api.wildberries.ru` — операции поставщика

## Актуальность

Документация актуальна на **27.04.2026**.

## Использование

Спецификации можно использовать для:

- Генерации клиентского кода
- Валидации запросов и ответов
- Документирования API

## Примечание

Файл `ordes_FBS.yaml` содержит опечатку в названии — должен называться `orders_FBS.yaml`.

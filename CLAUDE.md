# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains OpenAPI 3.0 specifications for the Wildberries Seller API. Each YAML file documents a separate API domain.

## File Naming Convention

Files use `x-file-name` field from OpenAPI spec to determine naming. A typo exists: `ordes_FBS.yaml` should be named `orders_FBS.yaml`.

## Repository Structure

| File | Title | Description |
|------|-------|-------------|
| `general.yaml` | Общее | Информация о WB API, авторизация, токены, статус-коды, лимиты, поддержка. Методы: ping, новости, информация о продавце, управление пользователями |
| `work_with_goos.yaml` | Работа с товарами | Создание и редактирование карточек товаров, категории/характеристики/бренды, медиафайлы, ярлыки, цены и скидки, остатки и склады продавца |
| `orders_DBW.yaml` | Заказы DBW | Доставка курьером WB. Сборочные задания (получение, статусы, отмена), метаданные |
| `orders_DBS.yaml` | Заказы DBS | Delivery by Seller. Сборочные задания и метаданные заказов DBS |
| `orders_in-store-pickup.yaml` | Заказы Самовывоз | Сборочные задания и метаданные заказов модели Самовывоз |
| `ordes_FBS.yaml` | Заказы FBS | Fulfillment by Seller. Сборочные задания, статусы, стикеры, метаданные, поставки, пропуска на склады WB |
| `orders_reports.yaml` | Отчёты | Основные отчёты: остатки на складах, товары с маркировкой, удержания, операции приёмки, платное хранение, продажи по регионам, доля бренда, скрытые товары, возвраты |
| `orders_customer-communication.yaml` | Общение с покупателями | Вопросы и отзывы покупателей, закреплённые отзывы, чаты, заявки на возврат |
| `orders_marketing.yaml` | Маркетинг и продвижение | Кампании продвижения и медиакампании, создание/управление кампаниями, финансы кампаний, статистика, календарь акций |
| `orders_tariffs.yaml` | Тарифы | Комиссии, тарифы на остаток, стоимость возврата товаров продавцу |
| `orders_fbw.yaml` | Поставки FBW | Информация для формирования поставок, информация о поставках FBW |
| `orders_finances.yaml` | Документы и бухгалтерия | Баланс, финансовые отчёты, документы продавца |
| `analitics_data.yaml` | Аналитика и данные | Воронка продаж, поисковые запросы по товарам, история остатков, аналитика в формате CSV |

## API Servers

- `https://common-api.wildberries.ru` - General endpoints
- `https://content-api.wildberries.ru` - Product content
- `https://marketplace-api.wildberries.ru` - Marketplace orders
- `https://statistics-api.wildberries.ru` - Statistics
- `https://supplier-api.wildberries.ru` - Supplier operations
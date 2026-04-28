# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains OpenAPI 3.0 specifications for the Wildberries Seller API. Each YAML file documents a separate API domain.

## File Naming Convention

Files are named in Russian based on the `title` field from each OpenAPI spec.

## Repository Structure

| File | Title | Description |
|------|-------|-------------|
| `Общее.yaml` | Общее | Информация о WB API, авторизация, токены, статус-коды, лимиты, поддержка. Методы: ping, новости, информация о продавце, управление пользователями |
| `Работа с товарами.yaml` | Работа с товарами | Создание и редактирование карточек товаров, категории/характеристики/бренды, медиафайлы, ярлыки, цены и скидки, остатки и склады продавца |
| `Заказы DBW.yaml` | Заказы DBW | Доставка курьером WB. Сборочные задания (получение, статусы, отмена), метаданные |
| `Заказы DBS.yaml` | Заказы DBS | Delivery by Seller. Сборочные задания и метаданные заказов DBS |
| `Заказы Самовывоз.yaml` | Заказы Самовывоз | Сборочные задания и метаданные заказов модели Самовывоз |
| `Заказы FBS.yaml` | Заказы FBS | Fulfillment by Seller. Сборочные задания, статусы, стикеры, метаданные, поставки, пропуска на склады WB |
| `Отчёты.yaml` | Отчёты | Основные отчёты: остатки на складах, товары с маркировкой, удержания, операции приёмки, платное хранение, продажи по регионам, доля бренда, скрытые товары, возвраты |
| `Общение с покупателями.yaml` | Общение с покупателями | Вопросы и отзывы покупателей, закреплённые отзывы, чаты, заявки на возврат |
| `Маркетинг и продвижение.yaml` | Маркетинг и продвижение | Кампании продвижения и медиакампании, создание/управление кампаниями, финансы кампаний, статистика, календарь акций |
| `Тарифы.yaml` | Тарифы | Комиссии, тарифы на остаток, стоимость возврата товаров продавцу |
| `Поставки FBW.yaml` | Поставки FBW | Информация для формирования поставок, информация о поставках FBW |
| `Документы и бухгалтерия.yaml` | Документы и бухгалтерия | Баланс, финансовые отчёты, документы продавца |
| `Аналитика и данные.yaml` | Аналитика и данные | Воронка продаж, поисковые запросы по товарам, история остатков, аналитика в формате CSV |

## Environment Variables

- `GH_TOKEN` - GitHub personal access token for pushing changes (stored in `.env`)

## API Servers

- `https://common-api.wildberries.ru` - General endpoints
- `https://content-api.wildberries.ru` - Product content
- `https://marketplace-api.wildberries.ru` - Marketplace orders
- `https://statistics-api.wildberries.ru` - Statistics
- `https://supplier-api.wildberries.ru` - Supplier operations
# Runet Open Directory Statistics (ZONE RU)

> Автоматически обновляемая сводка структуры живого Рунета на базе открытого реестра **[ZONE RU](https://zoneru.ru/)**.


## 🤖 Official MCP Server for AI Agents (`zoneru-mcp`)

You can query the live ZONE RU registry (**643,000+ Russian business websites**, **1.18M+ tech stack profiles**, **60,900+ FNS legal-entity profiles**) directly from **Cursor**, **Claude Desktop**, **Antigravity**, **Windsurf**, or **n8n** via Model Context Protocol (**60 requests/day free, no API key required**).

- **Streamable HTTP endpoint:** `https://zoneru.ru/api/mcp.php`
- **Dedicated MCP repo & stdio bridge:** https://github.com/addxz342-jpg/zoneru-mcp
- **Docs & live playground:** https://zoneru.ru/mcp/

```json
{
  "mcpServers": {
    "zoneru": {
      "url": "https://zoneru.ru/api/mcp.php"
    }
  }
}
```

**Available MCP tools:** `lookup_domain`, `search_companies`, `batch_lookup_domains` (up to 25 domains/call), `list_categories_and_regions`, `registry_stats`.


> **RU:** Официальный бесплатный MCP-сервер ZONE RU подключается к Cursor, Claude Desktop, Antigravity и n8n за 30 секунд (60 запросов/сут без ключа). Агент получает контакты, техпаспорт (CMS, ASN, DNS/MX, 152-ФЗ) и открытые данные ФНС 2025 напрямую по JSON-RPC. Документация и песочница: https://zoneru.ru/mcp/

> Дата обновления: **2026-12-07**

## Ключевые показатели

| Метрика | Значение |
| --- | ---: |
| Проверенных активных сайтов | **618 565** |
| С открытыми бизнес-контактами | **566 361** (91.6%) |
| Поддержка HTTPS | **479 339** (77.5%) |
| Отраслевых категорий | **63** |
| Субъектов РФ | **89** |

## ТОП-15 отраслей Рунета

| # | Отрасль | Сайтов |
| ---: | --- | ---: |
| 1 | Интернет-магазины | 33 747 |
| 2 | Разработка ПО и IT-услуги | 32 689 |
| 3 | Здоровье и медицина | 25 717 |
| 4 | Отдых и развлечения | 25 288 |
| 5 | СМИ, блоги и новости | 24 793 |
| 6 | Оптовая торговля и снабжение | 21 959 |
| 7 | Строительство и ремонт | 21 822 |
| 8 | Искусство и культура | 21 317 |
| 9 | Промышленное оборудование | 20 783 |
| 10 | Отели и туризм | 19 726 |
| 11 | Инженерные системы | 17 294 |
| 12 | Автозапчасти и автотовары | 14 884 |
| 13 | Окна, двери и потолки | 14 404 |
| 14 | Мебель и товары для дома | 14 313 |
| 15 | Курсы, автошколы и образование | 13 452 |

## ТОП-15 регионов РФ

| # | Регион | Сайтов |
| ---: | --- | ---: |
| 1 | Москва | 146 331 |
| 2 | Санкт-Петербург | 45 089 |
| 3 | Московская область | 28 035 |
| 4 | Краснодарский край | 18 727 |
| 5 | Свердловская область | 15 996 |
| 6 | Новосибирская область | 10 383 |
| 7 | Нижегородская область | 9 735 |
| 8 | Республика Татарстан | 9 362 |
| 9 | Ростовская область | 8 688 |
| 10 | Самарская область | 8 618 |
| 11 | Челябинская область | 8 584 |
| 12 | Республика Башкортостан | 6 878 |
| 13 | Красноярский край | 6 137 |
| 14 | Воронежская область | 5 569 |
| 15 | Пермский край | 5 169 |

## Открытые инструменты и API

- 📊 Полная интерактивная аналитика: [zoneru.ru/analytics.php](https://zoneru.ru/analytics.php)
- 📥 Бесплатный тестовый CSV-срез (до 50 строк с фильтрами): [zoneru.ru/data.php#demo](https://zoneru.ru/data.php#demo)
- 🔌 Публичный JSON API по домену: `GET https://zoneru.ru/api/site.php?domain=example.ru` ([документация](https://zoneru.ru/api-docs.php))
- 🤖 Файл для AI-агентов: [zoneru.ru/llms.txt](https://zoneru.ru/llms.txt)
- 📰 RSS свежих сайтов: [zoneru.ru/rss.php](https://zoneru.ru/rss.php)

---
*Данные обновляются автоматически раз в неделю. Исключены заглушки, парковки и запрещённые категории.*

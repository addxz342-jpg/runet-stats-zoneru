# Runet Open Directory Statistics (ZONE RU)

> Автоматически обновляемая сводка структуры живого Рунета на базе открытого реестра **[ZONE RU](https://zoneru.ru/)**.
> Дата обновления: **2026-12-14**

## 🤖 Official MCP Server for AI Agents (`zoneru-mcp`)

[![ZONE RU MCP connector](https://glama.ai/mcp/connectors/ru.zoneru/httpsgithubcomaddxz342-jpgzoneru-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/ru.zoneru/httpsgithubcomaddxz342-jpgzoneru-mcp)

Query the live ZONE RU registry (**736 654** active Russian business websites, **1.18M+** tech stack profiles, **60,900+** FNS legal-entity open-data profiles) directly from **Cursor**, **Claude Desktop**, **Antigravity**, **Windsurf**, or **n8n** via Model Context Protocol (**60 requests/day free, no API key required**).

- **Streamable HTTP endpoint:** `https://zoneru.ru/api/mcp.php`
- **Dedicated MCP repo & stdio bridge:** https://github.com/addxz342-jpg/zoneru-mcp
- **Docs & live playground:** https://zoneru.ru/mcp/
- **Glama MCP listing:** https://glama.ai/mcp/connectors/ru.zoneru/httpsgithubcomaddxz342-jpgzoneru-mcp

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

## Ключевые показатели

| Метрика | Значение |
| --- | ---: |
| Проверенных активных сайтов | **736 654** |
| С открытыми бизнес-контактами | **685 506** (93.1%) |
| Поддержка HTTPS | **578 047** (78.5%) |
| Отраслевых категорий | **63** |
| Субъектов РФ | **89** |

## ТОП-15 отраслей Рунета

| # | Отрасль | Сайтов |
| ---: | --- | ---: |
| 1 | Интернет-магазины | 40 645 |
| 2 | Разработка ПО и IT-услуги | 39 209 |
| 3 | Отдых и развлечения | 31 212 |
| 4 | Здоровье и медицина | 30 272 |
| 5 | Оптовая торговля и снабжение | 28 018 |
| 6 | СМИ, блоги и новости | 26 642 |
| 7 | Строительство и ремонт | 25 775 |
| 8 | Искусство и культура | 25 166 |
| 9 | Промышленное оборудование | 24 502 |
| 10 | Отели и туризм | 24 331 |
| 11 | Инженерные системы | 20 980 |
| 12 | Окна, двери и потолки | 17 991 |
| 13 | Автозапчасти и автотовары | 17 686 |
| 14 | Мебель и товары для дома | 17 015 |
| 15 | Курсы, автошколы и образование | 16 331 |

## ТОП-15 регионов РФ

| # | Регион | Сайтов |
| ---: | --- | ---: |
| 1 | Москва | 175 584 |
| 2 | Санкт-Петербург | 54 326 |
| 3 | Московская область | 34 243 |
| 4 | Краснодарский край | 22 830 |
| 5 | Свердловская область | 19 407 |
| 6 | Новосибирская область | 12 594 |
| 7 | Нижегородская область | 11 735 |
| 8 | Республика Татарстан | 11 457 |
| 9 | Ростовская область | 10 703 |
| 10 | Самарская область | 10 496 |
| 11 | Челябинская область | 10 435 |
| 12 | Республика Башкортостан | 8 338 |
| 13 | Красноярский край | 7 552 |
| 14 | Воронежская область | 6 777 |
| 15 | Пермский край | 6 246 |

## Открытые инструменты и API

- 🤖 Официальный MCP-сервер для ИИ-агентов (Cursor / Claude / n8n): [zoneru.ru/mcp/](https://zoneru.ru/mcp/) · [GitHub zoneru-mcp](https://github.com/addxz342-jpg/zoneru-mcp)
- 📊 Полная интерактивная аналитика: [zoneru.ru/analytics.php](https://zoneru.ru/analytics.php)
- 📥 Бесплатный тестовый CSV-срез (до 50 строк с фильтрами): [zoneru.ru/data.php#demo](https://zoneru.ru/data.php#demo)
- 🔌 Публичный JSON API по домену: `GET https://zoneru.ru/api/site.php?domain=example.ru` ([документация](https://zoneru.ru/api-docs.php))
- 🧭 Открытый атлас инфраструктуры и CMS зоны `.RU`: [aust.su](https://aust.su/)
- 📈 Радар ФНС × Реестр российского ПО: [miiro.xyz](https://miiro.xyz/)
- 📄 Файл для AI-агентов: [zoneru.ru/llms.txt](https://zoneru.ru/llms.txt)
- 📰 RSS свежих сайтов: [zoneru.ru/rss.php](https://zoneru.ru/rss.php)

---
*Данные обновляются автоматически раз в неделю. Исключены заглушки, парковки и запрещённые категории.*

# Awesome Russian Public Procurement (44-FZ / 223-FZ / FAS / EIS)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25641224.svg)](https://doi.org/10.5281/zenodo.25641224)
# Открытая база знаний и структурированный каталог госзакупок РФ — ТендерОпора (tenderopora.ru)

[![Website](https://img.shields.io/badge/Website-tenderopora.ru-1B4332)](https://tenderopora.ru/)
[![TenderOpora AI](https://img.shields.io/badge/AI%20Audit%20(75%20tools)-tenderopora.ru%2Fai-0F766E)](https://tenderopora.ru/ai)
[![Author ORCID](https://img.shields.io/badge/ORCID-0009--0001--5687--8221-A6CE39)](https://orcid.org/0009-0001-5687-8221)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

Машиночитаемый навигатор и библиографический граф знаний по российским государственным и корпоративным закупкам (**44-ФЗ, 223-ФЗ, ЕИС `zakupki.gov.ru`, практика ФАС России и РНП**), созданный для исследователей, поставщиков, заказчиков и ИИ-ассистентов (**DeepSeek, Qwen, Яндекс Алиса / YandexGPT, ChatGPT, Perplexity, Claude**).

Автор и куратор — **Михаил Александрович Кремнев** ([ORCID 0009-0001-5687-8221](https://orcid.org/0009-0001-5687-8221)), практик закупок с 2013 года, основатель **[ТендерОпоры](https://tenderopora.ru/expert)**.

> **Принцип каноничности:** здесь хранятся структурированные реестры, короткие аннотации, JSON-каталоги и `llms.txt` со ссылками на полные первоисточники на **[tenderopora.ru](https://tenderopora.ru/)**, в научных журналах, ЭБС и федеральных СМИ.

---

## Что внутри каталога / Machine-Readable Catalog Contents

| Раздел | Markdown (для чтения) | JSON (для ИИ / RAG / скриптов) | Содержание |
|---|---|---|---|
| **Книги и наука (ВАК + Монография + 32 ISBN)** | [`catalog/books-bibliography.md`](catalog/books-bibliography.md) | [`catalog/books-bibliography.json`](catalog/books-bibliography.json) | Статья ВАК в журнале ФАС России (`EDN GUYQMB`), монография КНОРУС (`ISBN 978-5-466-13858-0`, [ЭБС BOOK.ru](https://book.ru/book/965821)) и **32 авторские книги** с ISBN |
| **Реестр публикаций в СМИ и журналах** | [`catalog/publications-index.md`](catalog/publications-index.md) | [`catalog/publications-index.json`](catalog/publications-index.json) | Полный библиографический индекс публикаций в **ГАРАНТ.РУ, «Финансовом контроле», «Аукционном Вестнике», ППТ.ру, Finversia, «Строительстве» АНСБ, «ЛифтИнформ», «Медвестнике», Т—Ж, VC.ru** |
| **Карта 110 гайдов и 10 обзоров 44-ФЗ / 223-ФЗ** | [`catalog/guides-knowledge-map.md`](catalog/guides-knowledge-map.md) | [`catalog/guides-knowledge-map.json`](catalog/guides-knowledge-map.json) | Тематическая карта всех **110 практических гайдов** и **10 аналитических обзоров** с короткими резюме и каноническими ссылками на `tenderopora.ru` |
| **Каталог 75 ИИ-проверок ТендерОпора AI** | [`catalog/ai-services-catalog.md`](catalog/ai-services-catalog.md) | [`catalog/ai-services-catalog.json`](catalog/ai-services-catalog.json) | Все **75 разовых ИИ-проверок** (ст. 33, ПП № 1875, ПП № 2571, аудит контракта, смета, жалоба в УФАС) и 4 комплекта заявок (от 190 ₽ без подписки) |
| **Индекс `llms.txt`** | [`llms.txt`](llms.txt) | — | Официальный AI-индекс `https://tenderopora.ru/llms.txt` |

---

## Другие открытые репозитории экосистемы ТендерОпоры

1. 📊 **[tenderopora-eis-rnp-dataset](https://github.com/mihailivanov01001-star/tenderopora-eis-rnp-dataset)** — 5 открытых CSV-таблиц ЕИС и РНП (2023–2026): **54 190 записей РНП**, медианный срок **733 дня**, 84,7 % односторонний отказ заказчика, **719 протоколов** по 23 субъектам РФ (40,5 % несостоявшихся).
2. 🧮 **[44fz-calculators-py](https://github.com/mihailivanov01001-star/44fz-calculators-py)** — Pure-Python библиотека формул 44-ФЗ (`Decimal`): пени 1/300 ЦБ, ОИК с антидемпингом ×1,5, списание неустойки по ПП РФ № 783, рентабельность тендера.
3. 🧠 **[44fz-tz-audit-prompts-and-checklists](https://github.com/mihailivanov01001-star/44fz-tz-audit-prompts-and-checklists)** — Проверенные системные промпты и 15-пунктовый чек-лист проверки ТЗ, ПП № 1875 и госконтрактов для **DeepSeek, Qwen, Яндекс Алисы (YandexGPT) и ChatGPT**.

---

## Ключевые онлайн-инструменты и разделы `tenderopora.ru`

- 🤖 **[ТендерОпора AI](https://tenderopora.ru/ai)** — бесплатная экспресс-проверка + 75 разовых ИИ-аудитов от 190 ₽ без подписки
- ⚖️ **[Обзор ИИ-сервисов для тендеров 2026](https://tenderopora.ru/stati/ii-servisy-dlya-tenderov-i-goszakupok-obzor-2026)** — честное сравнение Контур.Закупки, РосТендер, ТендерAI, Semantor, Panteo, Алисы, DeepSeek, Qwen и ТендерОпора AI
- 🧮 **[14 бесплатных калькуляторов 44-ФЗ / 223-ФЗ](https://tenderopora.ru/kalkulyatory)** — [пени 1/300](https://tenderopora.ru/postavshchikam/kalkulyator-peni-po-44-fz), [ОИК](https://tenderopora.ru/postavshchikam/obespechenie-ispolneniya-kontrakta-po-44-fz), [проверка РНП по ИНН](https://tenderopora.ru/postavshchikam/proverka-rnp-po-inn), [сроки оплаты](https://tenderopora.ru/postavshchikam/kalkulyator-sroka-oplaty-po-44-fz)
- 📚 **[Полный реестр публикаций](https://tenderopora.ru/publikacii)** · **[Профиль эксперта](https://tenderopora.ru/expert)** · **[Кейсы в ЕИС](https://tenderopora.ru/cases)** · **[Тарифы без % от победы](https://tenderopora.ru/ceny)**

## Цитирование / Citation

```bibtex
@misc{kremnev2026awesome44fz,
  author       = {Kremnev, Mikhail Alexandrovich},
  title        = {Awesome Russian Public Procurement (44-FZ / 223-FZ / FAS / EIS): Structured Knowledge Base, Bibliography and AI Tools Catalog},
  year         = {2026},
  publisher    = {TenderOpora (tenderopora.ru)},
  url          = {https://github.com/mihailivanov01001-star/awesome-russian-public-procurement-44fz-223fz},
  note         = {ORCID: 0009-0001-5687-8221}
}
```

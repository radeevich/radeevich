<div align="center">

<img src="./yuri_radeevich.png" alt="Юрий Радеевич" width="130" height="130" style="border-radius:50%; box-shadow:0 8px 24px rgba(0,0,0,0.25); margin-bottom:12px;" />

# Юрий Радеевич · Цифровые сервисы для бизнеса: веб, Telegram, MAX, VK

**Проектирую и собираю цифровые сервисы на чистом коде (FastAPI + React): веб-приложения, ботов и Mini Apps для Telegram, MAX и VK, AI-ассистентов**
*Исходный код — в вашем GitHub с первого дня · Документация и схема БД входят в работу*

[![Website](https://img.shields.io/badge/Официальный_сайт-radeevich.ru-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://radeevich.ru)
[![Telegram](https://img.shields.io/badge/Telegram-@radeevich-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/radeevich)
[![Mini App](https://img.shields.io/badge/Telegram_Mini_App-Демо_шоурум-8b5cf6?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/radeevich_bot/app)

---

### 💻 Технологический стек

```
Backend:      Python 3.11+ · FastAPI · AsyncIO · Pydantic v2 · SQLAlchemy / Alembic
Frontend:     React 18 · TypeScript · Telegram WebApp SDK 7.0+ · Tailwind / CSS Modules
Databases:    PostgreSQL 15+ · pgvector (RAG / Embeddings) · Redis (Cache & Rate Limits)
Integrations: СБП · amoCRM / Bitrix24 · 1C / МойСклад · Webhooks HMAC-SHA256
AI & LLM:     Groq LLM · OpenAI / Anthropic API · Hybrid RAG · ответы по согласованной базе знаний
DevOps:       Docker · Docker Compose · Nginx Reverse Proxy · CI/CD · Linux
```

</div>

---

## 🛡️ Инженерные принципы

1. **Не конструктор. Не студия. Инженер:** разрабатываю лично — без стажёров, аккаунт-менеджеров и испорченного телефона агентств.
2. **Код принадлежит заказчику:** 100% исходников в вашем GitHub с первого дня. Архитектурная карта, схема БД и docker-compose входят в работу — любой инженер развернёт проект без меня.
3. **Чистая архитектура без vendor lock-in:** FastAPI + React вместо конструкторов — никакой привязки к чужим платформам и их абонентской логике.
4. **Официальный формат:** работа по договору, письменная фиксация решений и сдача спринтов, закрывающие документы.

---

## 💼 Реальные проекты и демо-стенды

Проекты разделены честно: пять сервисов работают в продакшене у реальных бизнесов, остальные — интерактивные демо-стенды, показывающие механику и архитектуру, а не KPI клиентов.

### 🚀 Действующие сервисы (работают в продакшене)

| Проект | Индустрия | Что делает | Стек |
| :--- | :--- | :--- | :--- |
| **[xswapp2p.com](https://xswapp2p.com)** | Fintech / Web3 | Некастодиальный P2P и кросс-чейн обмен цифровых активов: расчёт спреда, AML-проверка адресов, бот-мониторинг курсов. | `React` · `FastAPI` · `PostgreSQL` · `AML API` |
| **[admin24-7.com](https://admin24-7.com)** | AI SaaS / B2B | Круглосуточный AI-диспетчер 1-й линии поддержки: ответы по базе знаний (RAG), генерация тикетов, маршрутизация в amoCRM. | `FastAPI` · `pgvector` · `amoCRM` |
| **[lekcia.com](https://lekcia.com)** | EdTech / LMS | Образовательная платформа онлайн-школ: модули курсов, трекинг прогресса, AI-тестирование студентов. | `Python/Django` · `React` · `PostgreSQL` |
| **[lotbase.net](https://lotbase.net)** | Fintech / Data | Мониторинг банкротных торгов и аукционов: парсинг реестров, фильтр дисконтных лотов, алерты в Telegram. | `AsyncIO` · `Redis` · `Telegram Bot API` |
| **[job888.app](https://job888.app)** | HR-Tech | Платформа первичного найма: скоринг резюме нейросетями, анкетирование в боте, выгрузка отобранных кандидатов в CRM. | `FastAPI` · `Groq LLM` · `PostgreSQL` |

### 🧪 Демо-стенды (интерактивные концепты)

*Демонстрационные стенды показывают механику и архитектуру решений, а не KPI клиентов.*

| Проект | Индустрия | Что показывает стенд | Стек |
| :--- | :--- | :--- | :--- |
| **[Рационы](https://t.me/radeevich_bot/app)** | E-commerce / Food | Демо-стенд доставки питания: каталог с расчётом КБЖУ, корзина, сценарий оплаты СБП в 1 клик. | `React` · `Telegram SDK` · `FastAPI` · `СБП` |
| **[Магазин техники](https://radeevich.ru/tech/)** | E-commerce / Electronics | Демо-стенд магазина электроники: подбор модификаций, 30-минутная защита от оверсейла, демо-панель менеджера. | `Telegram WebApp` · `SKU Matrix` · `Oversell Guard` |
| **[Парфюмерия](https://radeevich.ru/parfum/)** | E-commerce / Boutique | Демо-стенд бутика нишевой парфюмерии: выбор объёма флакона, конструктор аромабокса, защита остатков. | `React 18` · `Telegram WebApp` · `СБП` |
| **[Гастробар](https://t.me/radeevich_bot/app)** | HoReCa | Демо-стенд меню ресторана: интерактивная бронь столов на карте зала, предзаказ блюд. | `React 18` · `Canvas Layout` · `PostgreSQL` |
| **[ZAUM Hub](https://t.me/radeevich_bot/app)** | Community | Демо-стенд закрытого клуба: личный кабинет резидента, каталог базы знаний, сценарий платной подписки. | `Telegram Mini App` · `FastAPI` · `Paywall` |

---

## 🛠️ Открытые архитектурные шаблоны в профиле

- **[`living-context-agent-core`](https://github.com/radeevich/living-context-agent-core)** — FastAPI-ядро мультиагентного ассистента с живой документацией, изоляцией архивных версий и безопасным вызовом инструментов.
- **[`ai-webhook-workflow-starter`](https://github.com/radeevich/ai-webhook-workflow-starter)** — Промышленный шаблон интеграций: Telegram/CRM вебхуки, строгая идемпотентность, маскирование PII, фильтр Prompt Injection, Rate Limit и мониторинг.

---

<div align="center">

### 📬 Контакты и связь

[![Написать лично в Telegram](https://img.shields.io/badge/Написать_Юрию_лично-@radeevich-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/radeevich)
[![Запустить Mini App](https://img.shields.io/badge/Открыть_шоурум-Mini_App-8b5cf6?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/radeevich_bot/app)
[![Официальный сайт](https://img.shields.io/badge/Сайт--визитка-radeevich.ru-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://radeevich.ru)

*Консультации, согласования и сдача работ — письменно в Telegram, без созвонов.*

</div>

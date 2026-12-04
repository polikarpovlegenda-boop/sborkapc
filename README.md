# SBORKAPC — предварительный прототип

Русскоязычный адаптивный интерфейс конфигуратора ПК и периферии. Включены React + TypeScript + Vite + Tailwind, Hono API-заготовка, Drizzle-схема, PWA manifest, локальная SVG-иконка, SEO-заготовки.

## Запуск

```bash
npm install
npm run dev
```

API-заготовка:

```bash
cp .env.example .env
npm run server
```

Production-сборка: `npm run build`.

## Важно: границы текущего preview

Это интерактивный UI-прототип, а не production-магазин. Цены комплектующих и девайсов в интерфейсе демонстрационные. Реальный доступ к ОГО (актуальные карточки, остатки, прямые ссылки и время проверки), алгоритм полной аппаратной совместимости, AI-провайдер, Qwen image generation, объектное хранилище, полноценная статистика, Google verification и публичный домен не подключены. Поэтому приложение прямо помечает данные как непроверенные и API не возвращает выдуманные товары. Не использовать демонстрационные цены для покупки.

Перед публикацией нужно получить официальный/разрешённый источник каталога ОГО и проверить его условия, настроить серверные секреты, PostgreSQL, объектное хранилище, публичный домен, canonical/sitemap и пройти тесты на реальном окружении. Canonical и sitemap намеренно не содержат технический домен: замените `YOUR_PUBLIC_DOMAIN` на подтверждённый домен владельца.

## Реализовано в прототипе

- Адаптивный тёмный интерфейс; длинные названия переносятся.
- Настройки бюджета, назначения, разрешения, GPU, игры, корпуса, RGB и монитора.
- Три стратегии, демонстрационный состав, распределение цены, остаток, CSV-экспорт и ссылка с параметрами.
- Выбор категорий периферии, выбор всех/сброс, собственный бюджет, добавление и удаление устройств с проверкой лимита.
- AI-раздел с безопасной заглушкой, загрузка файла и слот генерации иллюстрации.
- Hono endpoints с базовой валидацией, rate limit и проверкой owner key.

## Production-пункты, требующие интеграции

1. OGO adapter: каждый запрос live, нормализация карточек, ссылка, цена, наличие, timestamp; запрет старого кэша как актуального.
2. Solver: CPU/board BIOS/socket, DDR generation, 2 DIMM, GPU/корпус clearance, PSU headroom >=20%, cooler height, monitor rules; hard budget assertion в solver/API/client.
3. AI: только серверный provider/model и tool calling к OGO + peripheral solver; image preprocessing incl. HEIC conversion.
4. Qwen/platform image generation + object storage.
5. Cookie-ID, SHA-256 visitor hashes, daily/returning stats, no IP persistence.
6. Automated tests for 35k–500k budgets, 1080p/1440p/2K, monitor on/off, peripheral category combinations/replacements, mobile/desktop and production build.

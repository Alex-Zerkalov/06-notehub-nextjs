# NoteHub

Застосунок для нотаток на Next.js: перегляд, пошук, створення та видалення. Дані першого екрана завантажує сервер.

**Виконав:** Зеркалов Олексій Олегович

## Запуск

```bash
npm install
cp .env.example .env.local   # вписати токен
npm run dev
```

Застосунок відкриється на http://localhost:3000.

## Змінна оточення

| Змінна | Опис |
|---|---|
| `NEXT_PUBLIC_NOTEHUB_TOKEN` | персональний токен з https://notehub-public.goit.study/api/docs (маршрут `/auth`). Префікс `NEXT_PUBLIC_` робить токен видимим у коді браузера, цього вимагає завдання |

Файл із токеном не потрапляє в репозиторій. На Vercel змінну треба додати в Settings → Environment Variables.

## Маршрути

| Маршрут | Сторінка |
|---|---|
| `/` | головна |
| `/notes` | список нотаток |
| `/notes/[id]` | деталі нотатки |

## Технології

Next.js (App Router), TypeScript, TanStack Query, Formik, Yup, axios, CSS Modules.

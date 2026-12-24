# Подключение общего онлайн-рейтинга (Supabase) и Telegram Mini App

## Часть 1. Общий рейтинг по всему Алматы (бесплатно через Supabase)
1. Зайди на https://supabase.com и создай бесплатный проект (`almaty-parking`).
2. Открой слева `SQL Editor` и выполни этот запрос:

```sql
create table if not exists players (
  nick_key text primary key,
  nick text not null,
  district text default 'Медеуский',
  pin text default '',
  best_score integer default 0,
  max_level integer default 1,
  coins integer default 0,
  updated_at timestamptz default now()
);

alter table players enable row level security;

create policy "Public read players" on players
  for select using (true);

create policy "Public insert players" on players
  for insert with check (true);

create policy "Public update players" on players
  for update using (true);
```

3. Открой `Project Settings -> API` и скопируй:
   - `Project URL`
   - `anon public` key
4. Открой `index.html`, найди в самом начале скрипта две строки:
```js
const SUPABASE_URL = '';
const SUPABASE_ANON_KEY = '';
```
   Вставь туда свои значения и сохрани файл на GitHub. После этого таблица лидеров и Битва районов станут общими для всех игроков!

## Часть 2. Запуск как Telegram Mini App (за 5 минут)
1. Открой `@BotFather` в Telegram.
2. Создай бота (`/newbot`) или выбери существующего.
3. Отправь команду `/newapp`, выбери своего бота, введи название (`Алматы Парковка 3D`), короткое описание и загрузи любую картинку 640x360.
4. Когда BotFather попросит **Web App URL**, отправь ссылку на свой GitHub Pages:
   `https://andariman14-ops.github.io/almaty-parking/`
5. Готово! Теперь у тебя есть ссылка вида `https://t.me/имя_бота/app`, которая открывает игру прямо внутри Telegram с вибрацией и автоподстановкой имени игрока.

## Часть 3. Как ставить рекламу на билборды вдоль дороги
Открой `index.html` и найди массив `BILLBOARD_ADS` в начале скрипта. Просто поменяй текст и цвета на реальных рекламодателей Алматы!

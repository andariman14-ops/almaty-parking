# Парковка в час пик: Алматы 3D (v2: Профили, 8 уровней, Топ игроков)

## Как обновить игру на GitHub Pages
1. Открой свой репозиторий `almaty-parking` на GitHub.
2. Загрузи новый файл `index.html` из этого архива (он заменит старый).
3. Через минуту сайт обновится автоматически. Каждый новый игрок на своём телефоне начинает с нуля (Уровень 1, 0 ₸, Camry 70).

## Как включить ОБЩУЮ онлайн базу (чтобы игроки с разных телефонов видели друг друга в Топ 20)
1. Зарегистрируйся бесплатно на `supabase.com` и создай новый проект.
2. В разделе **SQL Editor** выполни один запрос:
```sql
create table players (
  nick_key text primary key,
  nick text not null,
  district text,
  pin text not null,
  best_score int default 0,
  coins int default 0,
  max_level int default 1,
  total_parks int default 0,
  unlocked_cars jsonb default '["camry70"]'::jsonb
);
alter table players enable row level security;
create policy "public_access" on players for all using (true) with check (true);
```
3. Открой **Project Settings -> API**, скопируй `Project URL` и `anon public key` и вставь их в самые верхние две строчки `<script>` внутри `index.html` (`SUPABASE_URL` и `SUPABASE_ANON_KEY`).

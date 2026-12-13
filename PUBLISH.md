# Публикация — бесплатно

Два уровня, оба без денег:

1. **GitHub Pages** — сайт живёт по адресу `https://woody07102003-spec.github.io/`.
   Хостинг бесплатный, HTTPS бесплатный, лимиты щедрые (1 ГБ, 100 ГБ трафика в месяц).
2. **Домен** — бесплатный `sallyface.is-a.dev` через сервис is-a.dev (для разработчиков,
   выдаётся через pull request на GitHub). Карта не нужна. Проверено 2026-12-13: имя свободно.

Пока не сделан шаг 1, шаг 2 бессмысленен — домен должен указывать на работающий сайт.

---

## Шаг 1. Репозиторий (клики твои, ~1 минута)

Без токена GitHub я не могу создать репозиторий сам — нужен ты. Дальше всё делаю я.

1. Открой https://github.com/new
2. **Repository name:** `woody07102003-spec.github.io` — именно так, это даёт короткий адрес
   без `/site/` в конце.
3. **Public** (для бесплатных Pages обязательно). README, .gitignore, лицензию — **не добавлять**,
   иначе первый push упрётся в конфликт истории.
4. Create repository.

Затем подключи тот же ключ, что у `learning`:

5. В новом репозитории: **Settings → Deploy keys → Add deploy key**
6. Title: `home-pc`, Key: содержимое файла `~/.ssh/id_ed25519_github.pub`
   (показать: `cat ~/.ssh/id_ed25519_github.pub`), галочка **Allow write access** → Add key.

Скажи «готово» — я выполню:

```bash
git remote add origin git@github.com:woody07102003-spec.github.io.git
git push -u origin main
```

и проверю, что ветка `main` и файлы на месте.

## Шаг 2. Включить Pages (2 клика)

**Settings → Pages → Source: Deploy from a branch → Branch: `main`, папка `/ (root)` → Save.**

Через 1–2 минуты сайт откроется: `https://woody07102003-spec.github.io/`.
Проверить оттуда я могу сам — `curl` по адресу и `dig` по DNS.

## Шаг 3. Бесплатный домен `sallyface.is-a.dev`

Сервис просит, чтобы заявку оформлял человек, а не сгенерированный текст — поэтому файл
пишешь ты, я подсказываю и проверяю результат.

1. Гайд под GitHub Pages: https://docs.is-a.dev/guides/github-pages/
2. Формат файла: https://docs.is-a.dev/domain-structure/
3. Коротко: форк репозитория `is-a-dev/register`, в папке `domains/` создать
   `sallyface.json` вида

   ```json
   {
     "owner": { "username": "woody07102003-spec" },
     "records": { "CNAME": "woody07102003-spec.github.io" }
   }
   ```

   и открыть pull request. Ревью обычно занимает от часов до пары дней.
4. После merge: **Settings → Pages → Custom domain** = `sallyface.is-a.dev`,
   галочка **Enforce HTTPS**.
5. Позже можно пройти верификацию домена в настройках профиля GitHub (гайд это описывает) —
   она защищает домен от угона другим аккаунтом.

Когда домен заработает, я добавлю в репозиторий `CNAME`, `og:url` и `rel="canonical"`,
чтобы ссылки в мессенджерах показывали правильный адрес.

## Если is-a.dev не подойдёт

Бесплатные имена выдают ещё DigitalPlat (`sallyface.dpdns.org`, `sallyface.us.kg` —
регистрация по аккаунту, свой DNS) — проверено 2026-12-13, NXDOMAIN, то есть свободны.
Выглядит менее презентабельно, зато без ревью.

## Что уже готово в репозитории

- `.nojekyll` — Pages отдаёт файлы как есть, без обработки Jekyll.
- Все ссылки относительные, картинок и внешних шрифтов нет — подпапка и корень работают одинаково.
- `index.html` открывается и с диска, и по HTTP.

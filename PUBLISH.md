# Публикация — бесплатно

Сайт живёт: **https://woody07102003-spec.github.io/**

> Состояние на 22:10 13.12: сайт отдаёт контент коммита `3e8414c` (всё, кроме `canonical`/`og:url`).
> Последний коммит `f5d1fea` запушен, но сборка стоит в очереди GitHub Pages —
> легаси-билд висит в `building` и блокирует workflow-деплой
> (`deployment request failed ... due to in progress deployment`). Это на стороне GitHub,
> не в коде: ждать или отменять зависшую сборку. Проверять наличие `canonical` на странице.

## Как устроено

| Что | Где |
|---|---|
| Репозиторий | `woody07102003-spec/woody07102003-spec.github.io` (публичный) |
| Хостинг | GitHub Pages, HTTPS принудительно |
| Сборка | GitHub Actions: `.github/workflows/pages.yml` |
| Обновление | `git push` в `main` → Actions пересобирает и выкладывает |

Кода сборки нет: workflow пакует содержимое репозитория и отдаёт его Pages.

## Почему через Actions, а не «Deploy from a branch»

Встроенный (легаси) сборщик Pages на этом репозитории падал: `Page build failed`,
длительность 0 с. Переключение на `build_type: workflow` (Actions + `actions/deploy-pages`)
решило вопрос. Возвращаться к ветке стоит только если легаси-сборка перестала падать —
иначе сайт замрёт на прошлой версии.

## Грабли, на которые уже наступили

1. **Висит `in_progress` / «errored».** Пока деплой не завершён, следующий падает с
   `deployment request failed ... due to in progress deployment`. Ждать или отменять
   старый запуск: `gh run cancel <id>`.
2. **404 после зелёной галочки.** GitHub пишет «Your site is live», а по URL ещё 404 —
   распространение по CDN, у нас заняло ~10 минут. Проверять с `Cache-Control: no-cache`
   и не пересобирать раньше времени.
3. **Пустой репозиторий.** Галочка «Add a README» ломает первый push (несвязанные истории).
4. **Опечатка в имени репозитория.** Было создано `woody07102003-spac.github.io` вместо
   `...-spec...` — как главный сайт аккаунта такой репозиторий не работает. Имя сверять
   по буквам; переименование — Settings → General или `gh api -X PATCH`.
5. **Private по ошибке.** `gh api -X POST ... -f private=false` создаёт приватный репозиторий
   (значение уходит строкой). Нужен `-F private=false`; на приватном Pages бесплатного
   плана не включается.

## Доступ с этой машины

GitHub CLI: `~/.local/bin/gh`, авторизован под `woody07102003-spec` (device flow,
права `repo` + `workflow`). `gh auth setup-git` прописал credential helper, поэтому
`git push` по HTTPS ходит без пароля — через прокси `127.0.0.1:8118`.

```bash
export HTTPS_PROXY=http://127.0.0.1:8118
export PATH=$HOME/.local/bin:$PATH
gh run list --repo woody07102003-spec/woody07102003-spec.github.io --limit 3
```

Deploy key `home-pc` этому репозиторию не нужен — доступ по токену CLI.

## Что осталось — бесплатный домен

`sallyface.is-a.dev` через is-a.dev (карта не нужна). Заявку подаёт человек, не генератор
текста — так просит сам сервис:

1. Гайд: https://docs.is-a.dev/guides/github-pages/
2. Формат: https://docs.is-a.dev/domain-structure/
3. Форк `is-a-dev/register` → `domains/sallyface.json` с `CNAME` на
   `woody07102003-spec.github.io` → pull request.
4. После merge: Settings → Pages → Custom domain = `sallyface.is-a.dev` + Enforce HTTPS.

Тогда я добавлю в репозиторий `CNAME` и обновлю `canonical`/`og:url` на новый адрес.

Запасной вариант без ревью — DigitalPlat (`sallyface.dpdns.org`, `sallyface.us.kg`),
имя свободно, но выглядит скромнее.

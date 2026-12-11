# ПЗ. Git: аккаунт и репозиторий

## 1. Создать аккаунт GitHub (5 минут, только вручную)

Аккаунт нельзя создать автоматически: GitHub требует подтверждённый email и проверку «не робот».

1. Открой https://github.com/signup
2. Укажи email, пароль и username (например, `larisa-stepanova`).
3. Подтверди письмо из GitHub.
4. Включи двухфакторную аутентификацию: **Settings → Password and authentication → Two-factor authentication**.
5. Заполни профиль: имя, фото, город.

Тариф **Free**: публичные и приватные репозитории, неограниченное число соавторов, Projects и Issues — **0 ₽**.

## 2. Создать репозиторий

1. GitHub → **New repository**.
2. Название: `study-partner-bot`.
3. Видимость: **Private** (если преподаватель не должен видеть публично) или **Public**.
4. **Не** добавляй README, .gitignore и license — они уже есть в локальном репозитории.
5. Создай репозиторий.

## 3. Загрузить готовый локальный репозиторий

В папке `repo` уже есть git-история (2 коммита). Открой PowerShell:

```powershell
cd "путь\к\repo"
git remote add origin https://github.com/<username>/study-partner-bot.git
git branch -M main
git push -u origin main
```

Если Git попросит пароль — используй **Personal Access Token** (Settings → Developer settings → Personal access tokens → Fine-grained tokens, права Contents: Read and write), а не пароль аккаунта.

## 4. Подключить команду

1. Репозиторий → **Settings → Collaborators → Add people**.
2. Добавь Степанову и Копылова по GitHub-username (роль **Write** для разработки).
3. Преподавателю достаточно роли **Read** (или публичного репозитория — тогда ссылка открывается без входа).

## 5. Ссылка преподавателю

Отправь в Google Класс ссылку на репозиторий:

```
https://github.com/<username>/study-partner-bot
```

Готовый текст:

> Здравствуйте! Репозиторий проекта «Бот для поиска партнёров по учёбе в Telegram»: https://github.com/<username>/study-partner-bot. Команда: Степанова Лариса, Копылов Степан, группа 9РВП-1.25. В репозитории — паспорт проекта, презентация, данные опроса и README.

## 6. Что уже лежит в репозитории

- `README.md` — описание проекта, проблема, KPI, структура;
- `docs/Паспорт_проекта_ПЗ5.docx` — паспорт с проблемой, KPI, задачами, календарным планом и ресурсами;
- `docs/ПЗ3_Презентация_результаты_опроса_ИТОГ.pptx` — презентация ПЗ3;
- `docs/YouGile_ссылка.md` — ссылка на доску задач;
- `data/svodka_rezultatov_oprosa.csv` — сводка опроса ЦА.

## 7. Если нужен российский Git-хостинг

Вместо GitHub можно использовать **GitVerse** (gitverse.ru) или **GitFlic** (gitflic.ru): регистрация также по email, репозиторий создаётся так же, команды `git remote add origin <url>` и `git push` те же. Для сдачи уточни у преподавателя, какая платформа требуется.

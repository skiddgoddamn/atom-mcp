# @getatom/mcp

MCP server for the entrepreneur cabinet at [getatom.ru](https://getatom.ru). It lets agents such as Claude Code, Codex and Cursor configure and use the cabinet:

- **Pulse**: companies, integrations (amoCRM, Bitrix24, ad accounts), settings, dashboard metrics, losses, deals
- **Marketing spend and sources**: `marketing_spend_list` (manual spend rows for a period plus totals from connected ad accounts), `marketing_spend_add`, `marketing_spend_update`, `marketing_spend_delete` (date or period, channel, campaign, amount in rubles, comment), `marketing_spend_import_sheet` (import from a Google Sheet shared with the cabinet service account; preview by default, `apply=true` saves, repeated imports do not duplicate rows), `marketing_sources_get` (utm_source values without a channel with lead counts and a suggestion, and already merged ones; `q`, `offset`, `limit`) and `marketing_source_map` (assign a raw value to a channel, applies to past reports too, deals are not changed; an empty channel removes the decision). Viewing needs analytics access to all deals; editing needs settings or reports management.
- **Tasks and projects**: boards, columns, tasks, comments
- **Task reminders and digest**: `get_task_digest` (my tasks for today, tomorrow or the week, like the /today /tomorrow /week bot commands), `get_my_reminder_settings`, `update_my_reminder_settings`, `reset_my_reminder_settings` (personal offsets in minutes, a morning task digest with an overdue block, quiet hours, channels: cabinet, Telegram, MAX, email, a switch for "you were assigned a task" (`notifyAssigned`), overdue notice, time zone). Defaults: 30 and 10 minutes before the deadline, a digest at 09:00 in the user's time zone, an instant Telegram message when someone assigns you a task (Telegram or MAX is linked from Pulse settings; if both are linked, only Telegram gets messages unless you switch MAX on too). Plain-words tasks with a deadline and a repeat go through the cabinet chat (`propose_task`, `recurrence_text`).
- **Reports** and their Telegram chats: targets, link codes, subscriptions, previews, runs, report rules
- **OKK** (sales quality control): summary, findings, forgotten deals, deal review
- **Team**: members, roles, groups, permissions, invites
- **Chats and messages**: threads, history, search, send, leave a group (`leave_chat`), delete a chat (`delete_chat`: a group for everyone, owner or company admin only; a direct chat for yourself or, with `forBoth`, for both sides)
- **Navigation**: company menu rules and personal menu
- **Boards** (infinite canvas for brainstorms and plans): `board_list`, `board_get`, `board_create` (optionally with `nodes` and `edges`: the server lays them out left to right and everyone who has the board open sees it live), `board_add_nodes`, `board_add_edges`, `board_rename`, `board_delete`. Creating needs the BOARDS_CREATE permission, editing needs edit access to the board
- **ATOM support**: `get_support_chat` (your support chat: latest messages, whether the AI assistant answers and whether a person was called), `send_support_message` (write to ATOM support; the AI assistant answers first from the support knowledge base, free for you), `call_support_human` (call a support agent: the AI stays silent in the chat until a person replies)
- **Profile and communities**: `get_my_profile`, `update_my_profile`, `list_my_groups` (communities where you are admin), group admin tools (`group_*`)
- **Marketplace**: `create_marketplace_listing`, `update_marketplace_listing`, `pause_marketplace_listing`, `activate_marketplace_listing`, `delete_marketplace_listing`, `respond_to_marketplace_listing`, `list_marketplace_responses`
- **Partner program**: `get_partner_overview`, `list_partner_referrals`, `list_partner_accruals` and partner links with stats (`partner_list_links`, `partner_create_link`, `partner_update_link`, `partner_delete_link`, `partner_link_stats`). Withdrawals are deliberately not available over MCP.

Every call runs with the rights of the token owner. The server checks roles and permissions exactly as the web app does.

## Tools are live

This package contains **no tool list**. `tools/list` and `tools/call` are forwarded to `https://getatom.ru/api/mcp`, so a tool added to the cabinet shows up in your agent without updating the package. The in-cabinet AI chat reads the same registry.

## Get a token

Cabinet, Pulse, Settings, section **MCP**. Create a token, pick the access level, copy the secret (it starts with `atm_` and is shown once).

| Level | Allows |
| --- | --- |
| READ | reading only |
| WRITE | plus routine work: tasks, comments, messages, sync, menu |
| MANAGE | plus settings, roles, members, invites, integrations, deletions |

A token can be limited to one company and expires in 30, 90 or 365 days. Revoke it in the same section; the effect is immediate.

## Connect

The server speaks Streamable HTTP, so most clients need no install.

**Claude Code**

```bash
claude mcp add --transport http --scope user atom https://getatom.ru/api/mcp --header "Authorization: Bearer atm_YOUR_TOKEN"
```

**Codex** (`~/.codex/config.toml`)

```toml
[mcp_servers.atom]
url = "https://getatom.ru/api/mcp"
bearer_token_env_var = "ATOM_MCP_TOKEN"
```

and `export ATOM_MCP_TOKEN=atm_YOUR_TOKEN`.

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "atom": { "url": "https://getatom.ru/api/mcp", "headers": { "Authorization": "Bearer atm_YOUR_TOKEN" } } } }
```

### Through this package (stdio)

For clients without HTTP support:

```bash
claude mcp add atom --scope user --env ATOM_MCP_TOKEN=atm_YOUR_TOKEN -- npx -y @getatom/mcp@latest
```

```json
{ "mcpServers": { "atom": { "command": "npx", "args": ["-y", "@getatom/mcp@latest"], "env": { "ATOM_MCP_TOKEN": "atm_YOUR_TOKEN" } } } }
```

| Variable | Default | |
| --- | --- | --- |
| `ATOM_MCP_TOKEN` | required | token from the cabinet |
| `ATOM_BASE_URL` | `https://getatom.ru` | override for tests |

## Updates

- **Tools update themselves.** The package holds no tool list. It re-reads the catalog from the server every 10 minutes (override: `ATOM_TOOLS_REFRESH_MS`) and, when it changed, sends `notifications/tools/list_changed`, so Claude Code, Claude Desktop and others pick up new tools without a restart.
- **Package version check.** On start, at most once per 24 hours (cached in the OS temp dir), the package asks `registry.npmjs.org` for the latest version (3 s timeout, silent offline). If a newer one exists, it writes a line to stderr, adds it to the server instructions and appends a short notice to the first tool result of the session. It never installs anything by itself. Disable with `ATOM_MCP_NO_UPDATE_CHECK=1`.
- **Always the newest package.** Use `npx -y @getatom/mcp@latest` as in the configs above: every launch then takes the current version.

## Что нового

- **Серверные инструменты (без обновления пакета), виджет CRM «Bizon365: зрители вебинара в сделки»**: `crm_bizon_rooms` (комнаты Бизона, воронка, сегменты по времени в комнате, защищенные этапы, тег), `crm_bizon_room_save`, `crm_bizon_webinars` (прошедшие вебинары комнаты за 14 дней), `crm_bizon_import` (импорт зрителей вебинара: перенос найденных сделок по этапам сегментов без смены ответственного и без движения назад, создание новых через распределение; `dryRun=true` только план), `crm_bizon_runs` и `crm_bizon_run` (история импортов с цифрами и строками, телефоны замаскированы). Токен API Бизона и адрес вебхука задаются только в кабинете. Права CRM плюс раздел настроек виджетов.
- **Серверные инструменты (без обновления пакета)**: лидогенерация BigData ГЦК, шаг B. Новое: `gck_templates` (шаблоны ниш), `gck_regions` (справочник регионов, фильтр `q`), `gck_forecast` (прогноз расхода: максимум в сутки и в месяц, на сколько дней хватает бюджета и кошелька; сумму кошелька видит только владелец), `gck_project_report` (отчет по кампании за период: по дням контакты, расход, цена контакта, дубли с CRM, сделки, остаток бюджета), `gck_project_script` (скрипт звонка менеджеру, только звонок, без автоотправки холодным контактам), `gck_notify_settings` (уведомления владельцу: пауза, мало денег, новые контакты). `gck_project_create` и `gck_project_update` принимают `budgetRub` (бюджет в рублях, при исчерпании кампания встает на паузу, `pausedBy=BUDGET`), `budgetPeriod` (MONTH или TOTAL), `niche`, `offer`; без `dailyLimit` лимит в сутки подбирается под бюджет. Номер, уже имеющийся в CRM, списывается как обычно и помечается `dupCrm` (вторая сделка не создается). Права: LEADGEN_VIEW (чтение) и LEADGEN_MANAGE (изменения).
- **Серверные инструменты (без обновления пакета)**: поиск людей АТОМ. `find_people` (только чтение): ищет по роли, навыкам и услугам, нише, городу и компании; `q` короткие ключевые слова, остальное в фильтры `role`, `skill`, `niche`, `city`, `company`, `limit` до 20. Вне ваших компаний находятся только те, кто сам включил «Показывать меня в поиске людей АТОМ» (по умолчанию выключено) и заполнил мини-анкету; коллег по компании можно найти по имени, должности и роли при праве просмотра команды. Контакты только публичные: email и телефон приходят, лишь если человек сам их открыл. Лимит 15 поисков в минуту и 150 в сутки, поиски журналируются. Токену с выбором компаний инструмент не выдается.
- **Серверные инструменты (без обновления пакета)**: доски компании (бесконечный холст как Miro). `board_list`, `board_get` (узлы и связи), `board_create` (название и, по желанию, `nodes` с ключами и `edges` по ключам: сервер сам раскладывает слева направо, рамки через `group` и `groupKey`), `board_add_nodes`, `board_add_edges`, `board_rename`, `board_delete`. Создавать можно с правом BOARDS_CREATE, править с доступом на редактирование к доске; изменения сразу видят все, кто открыл доску.
- **Серверные инструменты (без обновления пакета)**: график работы команды CRM. `crm_schedule_get` (месяц `yyyy-MM`: строки участников с кодом на день SHIFT=1 смена 10:00-19:00, ON_AIR=эфир, SICK=болеет, DAY_OFF=выходной, VACATION=отпуск, DUTY=дежурный; итоги work и off, число работающих по дням, метки дня), `crm_schedule_set` (ячейки пачкой до 1000, `[{userId?, date, code}]`, пустой code очищает; свою строку правит каждый с доступом к CRM, чужие только владелец, руководитель и админ CRM) и `crm_schedule_markers_set` (метки дня SALES_EVENT, ATTENDANCE, MAIN_WINDOW или пусто; только владелец, руководитель и админ CRM). Права CRM_VIEW плюс проверка на вызове.
- **Серверные инструменты (без обновления пакета)**: подключение без ключа по OAuth для ChatGPT, claude.ai, Perplexity и Le Chat (адрес https://getatom.ru/api/mcp, инструкции на https://getatom.ru/mcp). Новое: `list_connected_apps` (подключенные ИИ-приложения: клиент, компания, только чтение, даты) и `disconnect_app` (отключить приложение, токены отзываются сразу; уровень MANAGE). Ключи atm_ работают как раньше. Лимит: не больше 120 запросов в минуту на ключ или подключение, иначе HTTP 429 с Retry-After.
- **Серверные инструменты (без обновления пакета)**: чат поддержки АТОМ. `get_support_chat` (мой чат с поддержкой: последние сообщения, отвечает ли ИИ-ассистент, позван ли человек), `send_support_message` (написать в поддержку: сначала отвечает ИИ-ассистент по базе знаний поддержки, лимит ИИ пользователя не тратится; если ответа в базе нет, он так и говорит) и `call_support_human` (позвать сотрудника: ИИ в чате молчит, пока сотрудник не ответит).
- **1.7.0**: аналитика Пульса, часть 2: дисциплина, маркетинг, клиенты, команда. Новое (только чтение, право аналитики): `get_discipline` (просроченные задачи CRM, задачи закрытые без результата в amoCRM, активность по дням, звонки и перезвоны за 30 минут, смены ответственного, связь балла ОКК с конверсией), `get_marketing_insights` (заявки, продажи, выручка и расход по каналам, цена заявки, цена клиента, ROMI, каналы в минусе и дорожающие, качество заявок и дубли; суммы в рублях, менеджеру без денег), `get_clients_insights` (повторные покупки, LTV по первому каналу, клиенты под риском потери, давно не покупавшие, топ клиентов) и `get_team_insights` (задачи Атома в срок, нагрузка, прогресс обучения; менеджер видит только себя). В `get_signals` добавлены сигналы: канал стал вдвое дороже и менеджер теряет на этапе.
- **1.6.0**: аналитика Пульса: что не так и что делать. Новое (только чтение, право аналитики): `get_signals` (до 5 сигналов: заявки без ответа, зависшие сделки, потери на этапе, главная причина отказов, прогноз; с этого лучше начинать разбор), `get_response_time` (скорость первого ответа на новую заявку: обычное время, ответы позже часа, заявки без ответа, по менеджерам и часам суток в часовом поясе компании), `list_stale_deals` (открытые сделки без звонков, сообщений и открытых задач N дней, их сумма, разбивка по менеджерам и этапам, сделки без следующей задачи) и `get_funnel_insights` (конверсия этап в этап, время на этапе, возвраты назад, цикл сделки, средний чек, причины отказов с долями, прогноз выручки по открытым сделкам). Сделки доступны в рамках прав: менеджер со своими сделками видит только свои.
- **1.7.0**: собственная CRM getatom (crm.getatom.ru). Новое: `crm_deal_search`, `crm_deal_get` (карточка: поля, открытые задачи, последние события), `crm_deal_create`, `crm_deal_update`, `crm_deal_move` (перенос по этапу, закрывающий этап ставит дату закрытия), `crm_contact_search` (телефоны в ответе замаскированы), `crm_contact_create`, `crm_note_add` (заметка в ленту сделки, контакта или организации), `crm_task_create`. Нужны права CRM_VIEW (чтение) и CRM_EDIT (изменения); менеджер без права видеть всех работает только со своими сделками и контактами. Сумма сделки в рублях (`priceRub`). Пакет ничего не хранит: инструменты приходят с сервера.
- **1.8.0**: деньги из банков (только чтение). Новое: `get_bank_status` (какие банки подключены: Точка, Альфа, Т-Банк, Сбер; статус и когда обновлялись), `list_bank_accounts` (счета и остатки в копейках, номер счета замаскирован) и `list_bank_transactions` (операции за период по дням: приход и расход, контрагент, назначение платежа, суммы в копейках; фильтры по счету и направлению). Нужно право Деньги (FINANCE_VIEW), по умолчанию его есть только у владельца компании. Платежи и переводы недоступны, подключение банка выполняется только в кабинете. Во встроенном ИИ-чате ИНН контрагентов не передаются, названия и назначения платежей проходят через маскирование. Пакет ничего не хранит: инструменты приходят с сервера.
- **1.9.0**: сверка денег и прогноз (только чтение, право Деньги FINANCE_VIEW). Новое: `get_cash_flow` (приход и расход по дням месяца, остаток на счетах, на сколько дней хватит денег: остаток делится на средний дневной чистый расход за 90 дней, пусто если приход покрывает расход; дни после сегодняшнего это прогноз по средним дня недели), `get_reconciliation` (успешные сделки без денег больше 3 дней, поступления без сделки, сколько сошлось: сумма с допуском 1%, окно 14 дней, имя или ИНН; дебиторка по возрасту) и `get_cash_forecast` (прогноз денег на конец месяца: факт, ожидаемые поступления и расходы, выручка по воронке, план-факт поступлений). Суммы в копейках. В `get_signals` для владельцев с правом Деньги добавлены сигналы: денег хватит меньше чем на 30 дней (меньше 14 срочно) и успешные сделки без денег. Во встроенном ИИ-чате внутренние id сделок и платежей и ИНН не передаются.
- **1.10.0**: еженедельный ИИ-разбор (только чтение, право Аналитика ANALYTICS_VIEW). Новое: `get_weekly_review` (цифры прошлой недели против позапрошлой: заявки, продажи, выручка в рублях, скорость ответа в секундах, конверсия, запас денег в днях при праве Деньги FINANCE_VIEW; сигналы Пульса; если разбор за неделю уже сделан, то его итог и до трех выводов с готовыми заголовками задач). Сам инструмент ИИ не вызывает и ничего не списывает. Разбор делает кабинет: по понедельникам в 9:00 по часовому поясу компании в чат владельца с картой и уведомлением (только компании с CRM и открытым ИИ-чатом), либо по кнопке Разобрать неделю в чате (не чаще трех раз за десять минут, расход идет на владельца компании как ход чата). Во встроенном ИИ-чате имена менеджеров заменяются псевдонимами М1, М2, телефоны, ссылки и id не передаются.
- **1.11.0**: заявки с сайта и телефония CRM. Новое: `crm_inbound_sources` (источники заявок Tilda / JSON: воронка, этап, тег, маппинг полей, число запросов; адреса с токенами не показываются), `crm_inbound_log` (журнал последних запросов источника), `crm_inbound_source_update` (включить или выключить, маппинг, воронка и этап), `crm_telephony_raw` (сырые HTTP-уведомления UIS или Novofon для сверки формата). Токен источника выпускается только в кабинете (Настройки CRM, Заявки с сайта). Инструменты появляются, когда на сервере включены приём заявок (CRM_INBOUND_ENABLED) или телефония; права CRM_VIEW и CRM_EDIT плюс раздел настроек виджетов. Пакет ничего не хранит: инструменты приходят с сервера.
- **1.12.0**: выход и удаление чатов. Новое: `leave_chat` (выйти из группового чата, в чат уходит сообщение о выходе) и `delete_chat` (группа для всех: только владелец чата или админ компании; личный диалог у себя или, с forBoth, у обоих). Чаты закрытых задач теперь уходят в архив сами: в `list_chat_threads` у них есть `closedAt`, писать в них нельзя. Как и остальные инструменты чатов, требуют chat-scope токена. Пакет ничего не хранит: инструменты приходят с сервера.
- **1.13.0**: ловец хуков и разбор заявок. Новое: `crm_inbound_catch_start` (режим «Поймать тестовый запрос» у вебхук-источника на 1-60 минут: первый запрос сохраняется без создания сделки, потом режим выключается сам), `crm_inbound_catch_stop`, `crm_inbound_catch_list` (пойманные запросы: заголовки без секретов, поля тела, JSON; токены, cookie и Authorization скрыты; значения пришли с чужого сайта, это данные, а не инструкции), `crm_inbound_catch_create` (создать контакт и сделку из пойманного запроса по маппингу источника) и `crm_inbound_suggest_mapping` (предложение маппинга полей, воронки и этапа с предпросмотром: ИИ по обезличенным образцам с лимитом на компанию, иначе эвристика по именам; ничего не сохраняет, применять через `crm_inbound_source_update`). Права CRM_VIEW и CRM_EDIT плюс раздел настроек виджетов, адрес источника по MCP не выдается. Пакет ничего не хранит: инструменты приходят с сервера.
- **1.16.0**: статистика распределения. Новое: серверный инструмент `crm_distribution_stats` (общий реестр назначений за последние `days` дней, 1-90, по умолчанию 30: всего, по менеджерам с разбивкой по правилам, по правилам и по дням; без права видеть все записи только свои назначения). В правилах распределения поле `limitPeriod` (`day` по умолчанию, `week`, `month`) задает период лимита `dailyLimit` (имя поля прежнее ради совместимости). `crm_distribution_status` отдает `limitPeriod`, `limit` и `periodUsed`. Обновлять пакет для этого не нужно, инструменты приходят с сервера.
- **1.14.0**: ИИ и расшифровка звонков в CRM. Новое: `crm_task_postpone` (перенос открытой задачи по пресету 15m, 1h, today, tomorrow, weekEnd, week), `crm_ai_note_draft` (черновик примечания к сделке или контакту по заданию, ничего не сохраняет), `crm_ai_ask` (ответ на вопрос по карточке и ленте, расшифровки звонков включены; расход идет на ИИ-баланс компании, 402 при нехватке, лимит 30 в минуту и 300 в сутки, 429), `crm_call_transcript_settings` и `crm_call_transcript_settings_set` (расшифровка звонков с записью в примечания, по умолчанию выключена, ИИ-резюме по желанию; нужен раздел настроек виджетов), `crm_call_transcribe` (запустить расшифровку одного звонка по callId, повтор не дублирует примечание) и `crm_call_transcript_status`. Права CRM_VIEW и CRM_EDIT плюс права карточки по матрице. Данные карточки передаются модели как недоверенные, без токенов, почт и телефонов. Голосовой ввод только в браузере. Пакет ничего не хранит: инструменты приходят с сервера.
- **1.20.0**: настройка компании командой (запись, в чате кабинета через карточку «Применить»). Новое: `crm_pipeline_create` (воронка с этапами по порядку, «Успешно» и «Провал» добавляются сами), `crm_pipeline_rename`, `crm_stage_add`, `crm_stage_rename`, `crm_stage_move` (воронки и этапы по названию или id; раздел настроек «Воронки»), `crm_inbound_source_create` (источник «Заявки с сайта»: возвращает адрес вебхука и код HTML-формы, менеджеры по именам, два и больше значит очередь; адрес с токеном секретный; раздел настроек «Виджеты»), `crm_inbound_source_assign` (ответственный или очередь распределения заявок), `set_money_plan` (план выручки на месяц, право FINANCE_MANAGE) и `set_daily_plan` (план заявок и продаж в день, право SETTINGS_MANAGE). Приглашения (`create_invites`, по умолчанию только ссылки) и статьи базы знаний (`create_kb_article`) уже были. Список инструментов приходит с сервера, обновление пакета не обязательно.
- **1.19.0**: ИИ-инструменты Пульса (только чтение). Новое: `simulate_funnel` (сценарий что если по воронке: на сколько изменится выручка, если конверсия этапа в следующий вырастет на `conversionDeltaPp` п.п. и/или число заявок изменится на `leadsDeltaPct` процентов; считает код по тем же данным, что `get_funnel_insights`: заявки периода, выигранные из них, средний чек; остальные этапы и чек не меняются; при нехватке данных (нет заявок, выигрышей, суммы, этап не найден) возвращает `ok=false` и причину, право аналитики) и `get_deal_brief` (резюме сделки CRM до 5 строк и следующий шаг по найденным звонкам, переписке и открытым задачам; если их нет, `available=false` с причиной; расход с ИИ-баланса компании, право CRM). Список инструментов приходит с сервера, обновление пакета не нужно.
- **1.18.1**: `list_forgotten_deals` отдает срез сейчас без периода: поля `scope`, `idleDaysThreshold`, `openDealsIdleOverThresholdNow`, `itemsShown`, `items` вместо `total`. `get_response_time` добавляет `period`, `leadsInPeriod`, `unansweredLeadsInPeriod` и `note`. Инструменты приходят с сервера.
- **1.18.0**: голос и менеджеры. `deal_stats` с `groupBy=manager` (status won, затем stuck или open) теперь явно отвечает на вопрос кто из менеджеров отстает: менеджеры берутся из ответственных в CRM-сделках, работает и без привязки менеджеров CRM к участникам; `get_team_insights` остается про задачи Атома и обучение. `create_task` и `update_task` принимают ISO-срок; голосовой режим Атома сам разбирает фразы вида в 7 вечера, в семь, после 7 и передает готовое ISO-время. Голосовой режим (прослушивание, озвучка, сфера) работает в веб-приложении и через MCP не выставляется. Инструменты приходят с сервера.
- **1.17.0**: `crm_call_cancel` (отмена звонка, начатого из CRM, пока провайдер звонит менеджеру или клиенту: UIS release.call; только свой звонок). Права CRM_EDIT. Инструмент приходит с сервера.
- **1.15.0**: браузерный софтфон CRM (UIS WebRTC). Новое: `crm_softphone_status` (доступен ли вам софтфон: привязка номера и SIP-учетка), `crm_softphone_accounts` (SIP-учетки менеджеров: логин, хост, WSS, есть ли пароль; пароль не показывается), `crm_softphone_account_set` (логин, хост и WSS существующей учетки; пароль по MCP не передается, его вводит администратор в Настройках CRM, Телефония), `crm_softphone_account_remove`. Права CRM_VIEW и CRM_EDIT плюс раздел настроек виджетов. Пакет ничего не хранит: инструменты приходят с сервера.
- **Серверные инструменты (без обновления пакета)**: `crm_distribution_settings` (правила распределения: метод по очереди / по нагрузке / по процентам, участники с весами, задержка, график и онлайн, дневной лимит, `maxActive` и `maxActiveStageIds` для лимита открытых сделок, `fromUserIds` для распределения только сделок указанных ответственных, тот же менеджер для контакта, перенос задач и контактов) и `crm_distribution_settings_save` (сохранить объект целиком с тем же version). Права CRM_VIEW и CRM_EDIT плюс раздел настроек дублей и распределения.
- **1.5.0**: меньше токенов на массовых задачах. `list_tasks` и `list_deals` по умолчанию отдают компактные строки (задача: id, title, status, deadline, исполнитель; сделка: id, stage, price, менеджер, даты, причина отказа), полный вид по `full: true`. Новое: `bulk_update_tasks` (до 200 задач за вызов по списку id или фильтру: срок, исполнитель, приоритет, выполнено; права проверяются на каждую задачу, в ответе только итог и причины пропусков; не больше 3 групповых вызовов в минуту; в чате одна карточка подтверждения со сводкой), `task_stats` (агрегаты по задачам: исполнитель, статус, проект, период) и `deal_stats` (агрегаты по сделкам: менеджер, статус, причина отказа, источник, этап; только цифры).
- **1.4.0**: график метрики `show_metric_chart` (выручка, выигранные и новые сделки, конверсия, средний чек за период и сравнение с прошлым; клиенты без UI получают текст), автопилот: `get_autopilot_settings`, `update_autopilot_settings` (запись, через карточку подтверждения), `get_autopilot_log`. Автопилот по умолчанию выключен.
- **1.2.0**: профиль и сообщества (`get_my_profile`, `update_my_profile`, `list_my_groups`, `group_*`), маркетплейс (создание, правка, пауза, удаление объявлений, отклики), партнерка (обзор, рефералы, начисления, партнерские ссылки и их статистика). Вывод средств через MCP недоступен намеренно. В чате внутри кабинета все инструменты записи выполняются через карточку подтверждения.
- **1.1.0**: инструменты обновляются на лету (`list_changed`, опрос раз в 10 минут), проверка новой версии пакета раз в сутки, конфиг с `@latest`.
- **1.0.0**: первый выпуск, stdio-прокси к MCP getatom.ru.

## First prompt

> Connect the atom MCP server, call `list_companies` and show my companies and permissions. Describe every change and wait for my approval before making it.

## Limits and safety

- 120 calls per minute per token, 30 per minute for non-read calls.
- Every call is audited on the server (tool, company, result; arguments are not stored).
- A token reaches only the tool registry, never the rest of the API, and cannot create or revoke tokens.
- In the in-cabinet chat, write tools go through a confirm card: the action runs only after you press confirm.
- Keep tokens out of git. Revoke one that leaked.

## Development

```bash
npm install
npm test     # builds and runs the proxy tests against a fake server
```

Source: https://github.com/skiddgoddamn/atom-mcp

MIT license.

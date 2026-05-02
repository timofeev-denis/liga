# ТЗ: Онлайн-сервис управления спортивными соревнованиями
> Статус: в разработке | Последнее обновление: 2026-05-02

---

## Общее описание

Онлайн-сервис для автоматизации проведения спортивных соревнований: лиги, серии, федерации. Календарь соревнований, расписание, участники, счёт, история участия. Поддержка разных видов спорта.

---

## 1. Целевая аудитория

| Роль | Доступ | Регистрация |
|---|---|---|
| Организатор (федерация, клуб) | Полный, управление соревнованиями | Обязательна |
| Спортсмен | Личный кабинет, история участия | Обязательна |
| Зритель | Только публичная информация | Не требуется |

**Регистрация спортсменов:**
- Организатор вносит вручную
- Спортсмен регистрируется самостоятельно
- Спортсмен может "клеймить" результаты, добавленные организатором

---

## 2. Масштаб и платформа

- **География v1:** Россия. Архитектурно предусмотрено расширение (i18n)
- **Масштаб:** сотни федераций, тысячи соревнований
- **Платформа:** Web (responsive) → мобильное приложение в следующих версиях
- **Стек:** Java (backend), React (frontend), PostgreSQL

---

## 3. White-label и монетизация

| Версия | Возможности |
|---|---|
| v1 | White-label: поддомен `federation.yoursport.ru` + брендинг (логотип, цвета) |
| v2 | Кастомные домены. Freemium + подписка |
| v3 | Комиссия с регистрационных взносов |

---

## 4. Организационная иерархия

### 4.1 Structure — административное дерево

```
Structure:
  - id
  - parent_id        → Structure (nullable, recursive tree)
  - type             enum: Federation | League | Region | Division | ...
  - name, slug
  - sport_config     переопределения конфигурации
  - verified_at      nullable  // null = не верифицирована, публикация заблокирована
  - verified_by      → User nullable
```

- Глубина произвольная, уровни опциональны
- Club не входит в дерево Structure
- При регистрации организатора без организации — автоматически создаётся Structure типа `Club`

### 4.2 Club — независимая сущность

```
Club:
  - id
  - name, slug
  - city, region, country
```

- Один клуб может участвовать в соревнованиях разных федераций
- Нет географических ограничений

### 4.3 Athlete

```
AthleteClubMembership:
  - athlete_id
  - club_id
  - valid_from, valid_to
```

- Может участвовать без клуба (индивидуально)
- Может состоять в нескольких клубах одновременно

### 4.4 GeoRegion — справочник

```
GeoRegion:
  - id, name
  - type   enum: Country | FederalDistrict | Region | City
  - parent_id → GeoRegion
```

---

## 5. Виды спорта и конфигурационный движок

### 5.1 Приоритет

| Очередь | Виды спорта |
|---|---|
| v1 | Командные (футбол, хоккей, баскетбол) + интеллектуальные (шахматы) |
| v2+ | Индивидуальные, ракеточные, единоборства |

### 5.2 Каскад конфигурации

```
Platform → Sport → Structure (любая глубина) → Competition
```

- Каждый параметр: `{ "value": <значение>, "locked": false }`
- `locked: true` — нижние уровни не могут переопределить

### 5.3 SportConfig

```
SportConfig:
  - scoring_unit       goal | point | set | time | custom
  - match_structure    halves | periods | sets | rounds | none
  - win_condition      more_goals | less_time | best_of_N_sets | points_sum
  - standings_formula  очки за победу/ничью/поражение + tiebreakers
  - team_size          min/max игроков, кол-во замен
  - event_tracking     boolean
```

### 5.4 Права создания видов спорта

| Роль | Что может |
|---|---|
| Super Admin | Официальные виды спорта |
| Federation Admin | Кастомные виды для своей федерации |

### 5.5 Правила участия (расширяемые)

```
RuleDefinition (справочник, Super Admin):
  - key, label, data_type, allowed_values, applies_to (athlete|team)

ParticipationRule (экземпляр):
  - scope_id, scope_type (Competition|Structure|SportConfig)
  - rule_definition_id
  - operator   eq | gte | lte | between | in
  - value      JSONB: скаляр | {from, to} | массив
```

---

## 6. Структура соревнований и матчей

### 6.1 Иерархия — пайплайн этапов

```
Competition
  └── Category (разряд/категория)
       └── Stage (order, type, config)
            └── Match
```

Группы внутри группового этапа — атрибут Stage (`Match.group_id: integer`), не отдельный уровень.

### 6.2 Category — категории/разряды внутри соревнования

```
Category:
  - id
  - competition_id
  - name              // "Мужской разряд", "U-18", "Открытый"
  - scoring_config_id nullable
```

- Регистрация, standings, SeriesStanding — всё per-category
- ParticipationRule привязаны к Category
- Участник при подаче заявки выбирает категорию; система подсвечивает подходящие

### 6.3 Stage

```
Stage:
  - id
  - category_id
  - order           integer
  - type            string  // ключ StageProcessor; допустимые значения v1:
                            // "group_stage" | "elimination" | "swiss" | "league"
  - config          JSONB
    // group_stage:  { groups_count, advance_per_group, format: round_robin }
    // elimination:  { format: single|double, third_place: boolean, legs: 1|2,
    //                 grand_final: "advantage"|"true"|"none" }  // для double
    // swiss:        { rounds_count, pairing_rule: "standard", bye_points: N }
```

Каждый тип этапа реализуется как отдельный `StageProcessor` (Strategy pattern)
с методами: `generateMatches(stage)`, `isComplete(stage)`, `advanceToNext(stage, nextStage)`.
Новый формат соревнований (v2+) добавляется как новая реализация без изменения
существующих. Ядро выбирает реализацию по ключу `type`.

### 6.4 Генерация и управление этапами

- Матчи генерируются **автоматически** при настройке этапа
- Завершение этапа: **гибридное** — система предлагает когда все матчи `completed`, организатор подтверждает
- Следующий этап генерируется **автоматически** после подтверждения
- **Откат Stage:** разрешён если следующий Stage существует но не имеет результатов. Если результаты есть — только через super_admin. Audit log запись обязательна.
- **Отмена Stage:** при отмене организатор решает вручную как засеять участников в следующий Stage

### 6.5 Посев между этапами

```
SeededSlot:
  - stage_id        (целевой этап)
  - slot_number     integer
  - source_stage_id
  - source_rule     JSONB
    // {"rank": 1, "group": "A"}          — конкретное место в группе
    // {"rank": 1, "group": "any"}        — все победители групп
    // {"rank": 3, "best_of": 4}          — 4 лучших третьих места (wild card)
```

- Стандартные шаблоны посева + ручное переопределение перед генерацией

### 6.6 Wild card в Mixed формате

```
WildcardSelectionConfig:
  - stage_id
  - criteria_order  JSONB  // порядок критериев сравнения участников из разных групп
```

- Отдельный tiebreaker конфиг независим от standings tiebreaker
- При равенстве после всех критериев — организатор выбирает вручную с audit log записью

### 6.7 Swiss — детали

```
SwissPairing:
  - id, stage_id, round
  - participant_1_id, participant_2_id
  - bye_participant_id  nullable
  - generated_by        enum: system | manual
  - overridden_by       → User nullable
```

- Алгоритм: Dutch System
- Ручное переопределение пар доступно до перевода тура в `in_progress`
- `pairing_rule: "accelerated"` — v2

### 6.8 Match

```
Match:
  - id
  - stage_id
  - scheduled_at          nullable
  - status                enum: scheduled | in_progress | completed | postponed | canceled
  - cancelation_outcome   enum: walkover | no_result | draw  (nullable, заполняется при canceled)
  - group_id              integer nullable
  - venue_unit_id         nullable → VenueUnit
```

**Переходы статусов:**
```
scheduled → in_progress → completed
          → postponed   (перенесён, новая дата TBD) → scheduled
          → canceled    + cancelation_outcome
```

### 6.9 Перенос расписания

- Массовый сдвиг всех матчей Stage на N дней (одна операция)
- Точечный перенос отдельных матчей
- При любом переносе — уведомление участникам затронутых матчей
- **Импорт расписания:** система генерирует Excel-шаблон с `match_id`; организатор заполняет date/time/venue_unit и загружает обратно; сопоставление по `match_id`; валидация перед импортом, отчёт об ошибках построчно

### 6.10 Расписание — планировщик

- Drag-and-drop визуальный планировщик в v1
- Автогенерация расписания — v2

```
MatchSlot:  // для отображения занятости площадок
  - venue_unit_id, starts_at, ends_at
```

### 6.11 Участники матча (N участников)

```
MatchParticipant:
  - match_id
  - participant_type  enum: Team | Athlete
  - participant_id
  - seed                   integer nullable
  - result_rank            integer nullable          // позиция в матче (гонки, единоборства)
  - result_did_not_finish  boolean default false
  - result_disqualified    boolean default false
  - measurement            JSONB nullable            // {value: 9.58, unit: "s"} — тайминги и измерения
```

`result_did_not_finish`, `result_disqualified`, `measurement` — не используются в v1 (командные виды спорта); обязательны для видов с измеряемым результатом (v2+). Поля добавлены сейчас чтобы избежать ALTER TABLE на горячей таблице при расширении на индивидуальные виды.

### 6.12 Team

```
TeamIdentity:           // постоянная команда, живёт сквозь сезоны
  - id
  - club_id         nullable
  - sport_id
  - name, slug

Team:                   // заявка команды на конкретное соревнование
  - id
  - team_identity_id → TeamIdentity
  - competition_id
  - name            nullable  // если задано — переопределяет имя per-competition

TeamMember:
  - team_id
  - athlete_id
  - role            enum: player | captain | coach
```

- `TeamIdentity` — сквозная идентичность команды через все соревнования; используется как `participant_id` в сезонных агрегатах (`TeamStats`, `SeriesStanding`)
- `Team` — per-competition запись с составом; ссылается на `TeamIdentity`
- Один клуб может зарегистрировать несколько команд в одном соревновании (несколько `TeamIdentity` с одним `club_id`)
- Переименование команды — обновление `TeamIdentity.name`; история рейтинга и статистики не рвётся

### 6.13 Venue и VenueUnit

```
Venue:
  - id, name, geo_region_id, address, capacity nullable

VenueUnit:
  - id, venue_id
  - name    // "Поле A", "Корт №3", "Доска №7"
  - capacity nullable
```

### 6.14 Счёт и события

```
MatchScore:
  - match_id, participant_id
  - total     numeric
  - periods   JSONB   // [{"period":1,"value":2}, ...]
  - extra     JSONB   // буллиты, овертаймы, тай-брейк
  - version   integer // optimistic lock

MatchEvent:
  - match_id, participant_id, athlete_id nullable
  - event_type_id   → EventTypeDefinition
  - minute nullable, period nullable
  - meta            JSONB
  - voided_at       TIMESTAMPTZ nullable  // null = событие действительно
  - voided_by       → User nullable

EventTypeDefinition:
  - id
  - sport_id      nullable   // null = платформенный
  - key           string     // "goal", "yellow_card", "checkmate"
  - label
  - applies_to    enum: team | athlete | match
  - meta_schema   JSONB nullable
```

### 6.15 Live scoring

- Ввод счёта: `judge` и `competition_admin`
- Optimistic lock по `version` на MatchScore; при конфликте — ошибка "данные изменились, обновите"
- Офлайн-режим — v2; в v1 показывается предупреждение о потере соединения

### 6.16 WebSocket — real-time трансляция

- **События:** изменение счёта, MatchEvent (гол/фол), смена статуса матча, смена статуса соревнования
- **Доступ:** публичная трансляция без авторизации
- **Каналы подписки:** `match:{id}` — события одного матча; `competition:{id}` — все события соревнования
- **Fallback:** polling каждые 5 секунд через `GET /api/v1/matches/{id}/events?after={last_event_id}`

**Архитектура — LiveEventBus**

Весь транспорт real-time событий проходит через интерфейс `LiveEventBus` с методами `publish(channel, event)`, `subscribe(channel, session)`, `unsubscribe(channel, session)`. Доменный код публикует события в шину, не зная о конкретном транспорте.

| Версия | Реализация | Условие применения |
|---|---|---|
| v1 | `InMemoryLiveEventBus` | Один инстанс сервера, нет внешних зависимостей |
| v2 | `RedisLiveEventBus` | Горизонтальное масштабирование; Redis pub/sub |

Переключение v1 → v2: одна строка конфигурации, доменный код не меняется.

### 6.17 Протесты результатов

```
MatchProtest:
  - id, match_id, submitted_by
  - reason        text
  - status        enum: pending | resolved
  - resolution    text nullable
  - resolved_by   → User nullable
  - resolved_at   nullable
```

- Организатор изменяет результат через обычный edit; пересчёт standings автоматический
- Протест — флаг для коммуникации, не блокирует систему
- Отменённые события (VAR, судейская ошибка) помечаются `voided_at`, не удаляются. Scoring pipeline учитывает только события с `voided_at IS NULL`. Каждое аннулирование фиксируется в audit log.

---

## 7. Форматы соревнований

| Формат | Ключевые параметры |
|---|---|
| Round-robin | rounds: 1\|2 (двойной круг в v1), groups_count, advance_per_group |
| Elimination (single) | third_place: boolean, legs: 1\|2 |
| Elimination (double) | grand_final: "advantage"\|"true"\|"none" (настраивается в Stage.config) |
| Swiss | rounds_count, pairing_rule: standard; Dutch System; ручное переопределение пар |
| Mixed | пайплайн Stage + wild card (лучшие N-е места across групп) в SeededSlot |

---

## 8. Standings и система очков

### 8.1 Standings

- Автопересчёт после каждого внесённого результата матча
- Организатор задаёт порядок tiebreakers из платформенного набора
- Стандартный набор: `points → goal_diff → goals_for → head_to_head → away_goals`

```
StandingAdjustment:
  - competition_id, participant_id, points, reason  // штрафные/бонусные очки

StandingOverride:
  - competition_id, stage_id, participant_id, position, reason  // ручная позиция
```

### 8.2 Два режима standings

- **points-based:** очки → позиция (стандартный)
- **position-based:** позиция (ручная через StandingOverride) → очки по таблице

```
PositionPointsTable:
  - competition_id, place, points
```

### 8.3 Трёхуровневая система scoring

```
ScoringConfig:
  - id
  - scope          enum: match | stage | competition
  - formula_type   string  // ключ реализации ScoringFormula; значения v1:
                           // "match_outcome" | "sum" | "linear" | "fixed_table"
                           // значения v2+: "place_to_points" | "sum_of_places"
  - params         JSONB
```

| Уровень | formula_type | Пример params |
|---|---|---|
| Match | `match_outcome` | `{"win": 3, "draw": 1, "loss": 0, "bye_points": 1}` |
| Stage | `sum` | `{"aggregation": "sum"}` |
| Competition | `linear` | `{"scale": 200, "base": 5}` → `(1 - place/total) * scale + base` |
| Competition | `fixed_table` | `{"1": 100, "2": 75, "3": 50}` |

- Свободные выражения в formula — v2

Каждый `formula_type` реализуется как отдельный `ScoringFormula` (Strategy pattern). Новый вид спорта с нестандартной формулой добавляется как новая реализация без изменения существующих. Ядро выбирает реализацию по ключу `formula_type`.

Зарезервированные типы для v2+:
- `place_to_points` — позиция участника → очки по `PositionPointsTable` (гонки, единоборства, гимнастика)
- `sum_of_places` — сумма позиций за несколько этапов серии (многоэтапные индивидуальные соревнования)

---

## 9. История участия и серии

### 9.1 Season

```
Season:
  - id
  - structure_id  → Structure
  - name          // "Сезон 2025/2026"
  - starts_at     nullable
  - ends_at       nullable
```

- Лиги/федерации без понятия сезона просто не создают Season

### 9.2 Материализованные агрегаты

```
AthleteStats:
  - athlete_id, sport_id, season_id nullable, category_id nullable
  - competitions_count, wins, draws, losses, goals/points

TeamStats:
  - team_identity_id, sport_id, season_id nullable
  - competitions_count, wins, draws, losses, goals_for, goals_against
```

- `season_id = null` → all-time статистика
- `category_id = null` — агрегат по всем категориям вида спорта; `category_id != null` — статистика в конкретной категории (U-18, Open, Heavyweight). Спортсмен в нескольких категориях имеет отдельную запись по каждой. Ключ уникальности: `(athlete_id, sport_id, season_id, category_id)`.
- All-time и сезонная — две отдельные записи; оба пересчитываются при изменении результата
- Рейтинг (ELO/ATP) — v2

### 9.3 Series — многоэтапные соревнования

```
Series:
  - id
  - structure_id
  - season_id       nullable
  - name
  - scoring_config_id
  - count_best_n    nullable  // зачёт лучших N результатов; null = все

SeriesEntry:
  - series_id, competition_id
  - category_id     nullable  // если задан — в зачёт серии идут только результаты этой категории (дивизиона)
  - weight          nullable  // коэффициент соревнования в зачёт серии

SeriesStanding:
  - series_id, participant_id
  - category_id     nullable  // разрез по категории/дивизиону; null — серия без категорийного разделения
  - total_points, competitions_counted
```

- При завершении соревнования: пересчитываются AthleteStats/TeamStats (всегда) + SeriesStanding (если есть SeriesEntry)

### 9.4 Claim механизм

```
UnclaimedParticipant:
  - id, name, club_id nullable, created_by → User

ClaimRequest:
  - id
  - athlete_id → User
  - unclaimed_participant_id
  - status      enum: pending | approved | rejected
  - reviewed_by → User, reviewed_at
```

- Подтверждение: организатор вручную (v1). Автоматика — v2.

### 9.5 TeamDivisionHistory — принадлежность к дивизиону

```
TeamDivisionHistory:
  - id
  - team_identity_id   → TeamIdentity
  - sport_id
  - season_id          nullable
  - division_key       string   // ключ категории-дивизиона ("PRO", "Semi-PRO", ...)
  - valid_from, valid_to
  - reason             text nullable   // причина изменения (вылет, повышение, wild card)
```

- Источник правды о текущем дивизионе команды для `ParticipationRule` при подаче заявки
- Изменение записи (повышение/понижение, wild card) — запись в audit log обязательна
- Виды спорта без дивизионного деления просто не создают записи

---

## 10. Регистрация участников

### 10.1 Кто подаёт заявку

- **Командные соревнования:** club_admin подаёт заявку за команду
- **Индивидуальные:** сам athlete
- Организатор может добавить участника вручную (bypass заявки)
- Участник выбирает Category при подаче; система подсвечивает подходящие категории и предупреждает о нарушении ParticipationRule

### 10.2 Модель Registration

```
Registration:
  - id
  - category_id        → Category
  - participant_type   enum: Team | Athlete
  - participant_id
  - status             enum: (см. 10.3)
  - auto_approve       boolean  // настраивается на Competition
  - payment_status     nullable
  - refund_pending     boolean  // при отмене соревнования
  - submitted_at
```

### 10.3 Жизненный цикл заявки

```
submitted
  → pending_payment      (если взнос > 0)
      → pending_review   (после "оплачено", если auto_approve=false)
      → approved         (после "оплачено", если auto_approve=true + валидаторы прошли)
  → pending_review       (если взнос = 0, auto_approve=false)
  → approved             (если взнос = 0, auto_approve=true + валидаторы прошли)
  → rejected             (организатором с причиной / автоматически)
  → canceled             (инициатором заявки — только до Competition.status=in_progress)
  → waitlisted           (лимит заполнен, заявка валидна)
```

- `canceled` — только инициатор (club_admin или athlete)
- `rejected` — только организатор или система (с причиной)
- При отмене соревнования: все активные заявки → `rejected` с причиной "Соревнование отменено", `refund_pending = true`

### 10.4 Автоматические валидаторы (chain of responsibility)

Все активны в v1:

| Валидатор | Что проверяет |
|---|---|
| ParticipationRule | возраст, пол, рейтинг, членство в федерации |
| Лимиты | max участников в соревновании, max команд от клуба |
| Дедлайн | заявка после `registration_end_date` отклоняется |
| Оплата | подтверждена ли оплата (при взносе > 0) |
| Уникальность | спортсмен не зарегистрирован в этой категории повторно |
| Состав | команда не меньше `min_team_size` |

### 10.5 Оплата взносов

- v1: ручное подтверждение организатором ("отметить как оплачено")
- `payment_deadline` на Competition: при просрочке заявка автоотклоняется
- Интеграция с платёжным шлюзом — v2

### 10.6 Лист ожидания

```
Competition:
  - waitlist_auto_promote  boolean
```

- `false`: уведомление всем в `waitlisted`, организатор выбирает вручную
- `true`: первый по времени подачи → `pending_payment` или `approved`

### 10.7 Состав команды

- Заявка подаётся **без состава**, состав заполняется отдельно до `roster_lock_date`
- Непрерывный статус "не укомплектована" виден организатору
- Предупреждение при наступлении `roster_lock_date`; жёсткой автоотмены нет

### 10.8 Форма заявки

```
RegistrationFormField:
  - id, competition_id
  - label
  - field_type   enum: text | select | checkbox | file
  - required     boolean
  - options      JSONB nullable
  - order        integer
```

Системные поля: согласие с регламентом, bib number.

### 10.9 Номер участника (Bib)

```
BibConfig:
  - competition_id
  - start_number, step
  - per_group    boolean  // независимая нумерация по группам/категориям
```

- Автоназначение при подтверждении заявки; ручная корректировка доступна всегда

### 10.10 Документы участника

```
DocumentType:
  - id
  - structure_id   nullable  // null = платформенный; иначе — только для федерации и дочерних
  - name, description
  - requires_valid_until  boolean

AthleteDocument:
  - id, athlete_id, document_type_id
  - file_key        // ключ в Yandex Object Storage
  - valid_until     nullable
  - verified_by     → User nullable
  - verified_at     nullable

RegistrationDocument:
  - registration_id, athlete_document_id, required_field_id
```

- Хранилище: Yandex Object Storage; доступ через presigned URL с TTL
- Документы привязаны к профилю спортсмена (переиспользуются между соревнованиями)
- Доступ через ABAC: загрузивший + менеджеры соревнования/лиги/вида спорта
- Проверка: только вручную организатором в v1

---

## 11. Жизненный цикл соревнования

### 11.1 Статусы Competition

```
draft → published → registration_open → registration_closed → in_progress → completed
                                                                           → canceled (из любого)
```

| Переход | Триггер |
|---|---|
| `draft → published` | Вручную организатором (все блокеры сняты) |
| `published → registration_open` | Автоматически по `registration_start_date` |
| `registration_open → registration_closed` | Автоматически по `registration_end_date` |
| `registration_closed → in_progress` | Вручную организатором |
| `in_progress → completed` | Вручную организатором после последнего этапа |
| `* → canceled` | Вручную организатором |

### 11.2 Блокеры публикации (все обязательны)

1. Заполнены основные поля (название, вид спорта, даты)
2. Настроен хотя бы один Stage
3. Указано место проведения (Venue)
4. Заполнены ParticipationRule
5. Указан взнос или явно "бесплатно"

### 11.3 Временные зоны

- `Competition.timezone` — обязательное поле (IANA, например `Asia/Vladivostok`)
- Все даты хранятся в UTC; отображаются в timezone соревнования
- `User.locale` — для locale-aware форматирования на стороне пользователя

---

## 12. Права доступа (ABAC)

### 12.1 Роли

| Роль | Область | Ключевые права |
|---|---|---|
| `super_admin` | Платформа | Всё |
| `structure_admin` | Structure + дочерние | Управление соревнованиями и пользователями в поддереве |
| `competition_admin` | Competition | Полное управление соревнованием |
| `judge` | Competition | Ввод счёта и управление матчами |
| `club_admin` | Club | Управление командами, составами, подача заявок на соревнования |
| `athlete` | Личный кабинет | Просмотр, регистрация, claim результатов |
| `viewer` | Публичное | Только чтение |

### 12.2 Модель

```
UserRole:
  - user_id
  - role
  - resource_type  enum: Platform | Structure | Competition | Club
  - resource_id
```

- Права наследуются вниз по дереву Structure
- `structure_admin` может делегировать права на дочерние узлы
- Прямые разрешения на пользователя (минуя роль) — v2

### 12.3 Разрешения

```
Competition:  create|read|update|delete|publish_schedule|manage_registrations|advance_stage|manage_results
Match:        read|update_score|manage_events
Team:         create|read|update|manage_roster|submit_registration|withdraw_registration
Athlete:      read|claim_result
Structure:    create|read|update|manage_members
```

---

## 13. Уведомления

### 13.1 Каналы

- Email
- Telegram (per-федерация бот, white-label)
- Привязка Telegram: deep link `t.me/federationbot?start=TOKEN`

### 13.2 Доставка

```
NotificationJob:
  - id, event_type, recipient_id, channel
  - payload       JSONB
  - status        enum: pending | sent | failed
  - attempts      integer
  - next_retry_at timestamp
  - created_at
```

- PostgreSQL-based очередь, один воркер
- `SELECT WHERE status=pending AND next_retry_at <= now FOR UPDATE SKIP LOCKED`
- Exponential backoff при неудаче; после N попыток → `failed`

### 13.3 Шаблоны

```
NotificationTemplate:
  - id, structure_id, event_type
  - subject
  - body_override  nullable  // null = платформенный текст
```

- Базовый white-label шаблон (логотип, цвета, название федерации)
- Организатор может переопределить текст per-тип уведомления
- HTML-вёрстка — платформенная, не кастомизируется в v1

### 13.4 События

| Событие | Кому | Канал |
|---|---|---|
| Регистрация команды/участника | Организатор | Email |
| Регистрация подтверждена | Спортсмен/команда | Email |
| Расписание опубликовано | Все участники | Email |
| Матч через N часов | Участники матча | Email + Telegram |
| Результат матча внесён | Участники матча | Telegram |
| Этап завершён | Все участники | Email |
| Перенос матча | Участники матча | Email + Telegram |
| Отмена соревнования | Все участники | Email |
| ClaimRequest подан | Организатор | Email |
| ClaimRequest закрыт | Спортсмен | Email |

```
NotificationPreference:
  - user_id, event_type, channel
  - enabled  boolean
```

---

## 14. Публичные страницы и поиск

### 14.1 Каталог соревнований

- Публичный доступ без авторизации
- Фильтры: вид спорта, гео-регион, дата, статус, тип (командное/индивидуальное)
- Полнотекстовый поиск: PostgreSQL FTS в v1; Elasticsearch — v2
- White-label изоляция: на поддомене федерации виден только её каталог

### 14.2 Публичный профиль спортсмена

- **Публично:** имя, фото, клуб(ы), статистика (wins/losses/голы), история выступлений
- **Скрыто:** email, полная дата рождения (только год — 152-ФЗ), загруженные документы
- `profile_visibility: public | unlisted` — unlisted не появляется в поиске, но доступен по прямой ссылке

---

## 15. Аналитика, экспорт и импорт

### 15.1 Дашборд организатора (v1)

- Registrations by status, capacity_used, revenue_collected, revenue_pending
- Считается на лету из существующих данных; внешняя аналитика — v2

### 15.2 Экспорт

- **PDF:** итоговый протокол соревнования, диплом участника
- **CSV:** список участников с контактами, результаты, standings

### 15.3 Импорт

- **Спортсмены:** CSV → создаёт `UnclaimedParticipant` записи; валидация + отчёт об ошибках построчно
- **Расписание:** система генерирует Excel-шаблон с `match_id`; организатор заполняет date/time/venue_unit и загружает обратно; сопоставление по `match_id`

---

## 16. Audit Log

```
AuditableAction:
  - key          varchar
  - description
  - enabled      boolean

AuditLog:
  - id, actor_id, action  → AuditableAction.key
  - resource_type, resource_id
  - old_value    JSONB nullable
  - new_value    JSONB nullable
  - created_at
```

**Критические действия v1:** `match_score_updated`, `registration_status_changed`, `role_granted`, `role_revoked`, `standing_override_set`, `competition_canceled`, `stage_rolled_back`, `wildcard_manual_selection`

- Расширение перечня: новая запись в `AuditableAction` + вызов `AuditService.record(key, ...)` в коде

---

## 17. Super Admin

- **Верификация организаций:** очередь заявок на верификацию Structure, approve/reject с причиной
- **Справочники:** виды спорта, DocumentType, AuditableAction, ScoringConfig шаблоны
- **Пользователи:** поиск, просмотр, блокировка, назначение ролей, откат Stage (если результаты уже есть)
- **Финансовая отчётность** — v3

---

## 18. Онбординг организатора

1. Самостоятельная регистрация
2. Создание Structure (тип, название, вид спорта)
3. Верификация super_admin (approve/reject с причиной)
4. До верификации: доступен `draft`, публикация заблокирована
5. После верификации: полный доступ к своему поддереву

---

## 19. Нефункциональные требования

| Метрика | Значение |
|---|---|
| Одновременных онлайн-пользователей | 5 000 |
| Запросов в секунду (пик) | 500 rps |
| WebSocket соединений (live scoring) | 2 000 |
| Uptime | 99.5% (~22 ч/год) |
| Время ответа API (p95) | < 100 мс |
| RPO | 1 час |
| RTO | 4 часа |
| Бэкапы БД | Ежедневно full + WAL streaming, хранение 30 дней |
| Развёртывание v1 | Один регион, один датацентр |

**Безопасность:**
- JWT + refresh tokens, bcrypt, HTTPS, rate limiting
- Персональные данные: хранение в РФ (152-ФЗ)
- 2FA: опционально для всех пользователей

**Кэширование:** не добавляем в v1; оптимизируем по данным мониторинга после запуска.

---

## 20. API

- REST, URL-версионирование: `/api/v1/`
- **Пагинация:** offset/limit для большинства эндпоинтов; cursor-based для `MatchEvent` (live данные); максимум 100 записей на страницу
- **Envelope ответа:** `{"data": [...], "meta": {"total": N, "page": N, "per_page": N}}`
- **Формат ошибок:** `{"error": {"code": "VALIDATION_ERROR", "message": "...", "details": [...]}}`
- **CORS:** разрешены `yoursport.ru`, `*.yoursport.ru`, `localhost` для разработки
- **Rate limits:** 100 запросов/мин для авторизованных, 20 — для анонимных; заголовки `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
- **OpenAPI:** спецификация генерируется из кода (Springdoc / OpenAPI 3), доступна на `/api/docs`
- Публичный API с ключами — v2
- GraphQL — v2 при наличии спроса

### 20.1 Идемпотентность

Заголовок `Idempotency-Key: <UUID v4>` обязателен для следующих операций:

| Endpoint | Риск без ключа |
|---|---|
| `POST /registrations` | Дубль заявки |
| `POST /registrations/{id}/confirm-payment` | Двойное подтверждение оплаты |
| `POST /matches/{id}/score` | Двойной счёт |
| `POST /matches/{id}/events` | Двойное событие (гол, фол) |
| `POST /registrations/{id}/status` | Двойная смена статуса |

- Ключ генерируется на стороне клиента (фронтенд), хранится на сервере 24 часа
- Повторный запрос с тем же ключом: кешированный ответ + заголовок `Idempotency-Replayed: true`
- Ошибки сервера (5xx) не кешируются — ключ остаётся свободным для повтора
- Использование ключа на другом endpoint: 422 Unprocessable Entity

---

## 21. i18n

- `User.locale` — локаль пользователя (хранится в профиле)
- Все строки в коде через i18n-ключи (не хардкод в UI и backend сообщениях)
- Форматы дат, чисел, валюты — locale-aware
- Мультиязычный контент (названия соревнований на нескольких языках) — v2

---

## Открытые темы

_(все основные темы закрыты в сессии 2026-04-19)_

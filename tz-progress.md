# ТЗ: Онлайн-сервис управления спортивными соревнованиями
> Статус: в разработке | Последнее обновление: 2026-04-12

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
  └── Stage (order, type, config)
       └── Match
```

Группы внутри группового этапа — атрибут Stage (`Match.group_id: integer`), не отдельный уровень.

### 6.2 Stage

```
Stage:
  - id
  - competition_id
  - order           integer
  - type            enum: group_stage | elimination | swiss | league
  - config          JSONB
    // group_stage: { groups_count, advance_per_group, format: round_robin }
    // elimination: { format: single|double, third_place: boolean, legs: 1|2 }
    // swiss:       { rounds_count, pairing_rule: standard|accelerated }
```

### 6.3 Генерация и управление этапами

- Матчи генерируются **автоматически** при настройке этапа
- Завершение этапа: **гибридное** — система предлагает когда все матчи `finished`, организатор подтверждает
- Следующий этап генерируется **автоматически** после подтверждения

### 6.4 Посев между этапами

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

### 6.5 Match

```
Match:
  - id
  - stage_id
  - scheduled_at    nullable
  - status          enum: scheduled | in_progress | finished | cancelled | walkover
  - group_id        integer nullable
  - venue_unit_id   nullable → VenueUnit
```

### 6.6 Участники матча (N участников)

```
MatchParticipant:
  - match_id
  - participant_type  enum: Team | Athlete
  - participant_id
  - seed              integer nullable
  - result_rank       integer nullable
```

### 6.7 Team (создаётся под соревнование)

```
Team:
  - id
  - club_id         nullable
  - name
  - competition_id

TeamMember:
  - team_id
  - athlete_id
  - role            enum: player | captain | coach
```

- Один клуб может зарегистрировать несколько команд в одном соревновании

### 6.8 Venue и VenueUnit

```
Venue:
  - id, name, geo_region_id, address, capacity nullable

VenueUnit:
  - id, venue_id
  - name    // "Поле A", "Корт №3", "Доска №7"
  - capacity nullable
```

### 6.9 Счёт

```
MatchScore:
  - match_id, participant_id
  - total     numeric
  - periods   JSONB   // [{"period":1,"value":2}, ...]
  - extra     JSONB   // буллиты, овертаймы, тай-брейк

MatchEvent:
  - match_id, participant_id, athlete_id nullable
  - event_type_id   → EventTypeDefinition
  - minute nullable, period nullable
  - meta JSONB
```

### 6.10 EventTypeDefinition (расширяемый справочник)

```
EventTypeDefinition:
  - id
  - sport_id      nullable   // null = платформенный
  - key           string     // "goal", "yellow_card", "checkmate"
  - label
  - applies_to    enum: team | athlete | match
  - meta_schema   JSONB nullable
```

---

## 7. Форматы соревнований

| Формат | Параметры |
|---|---|
| Round-robin | rounds: 1\|2 (двойной круг в v1), groups_count, advance_per_group |
| Elimination | format: single\|double, third_place: boolean, legs: 1\|2 |
| Swiss | rounds_count, pairing_rule: standard\|accelerated; для Team и Athlete |
| Mixed | пайплайн Stage + wild card (лучшие N-е места across групп) в SeededSlot |

---

## 8. История участия

### 8.1 Season

```
Season:
  - id
  - structure_id  → Structure
  - name          // "Сезон 2025/2026"
  - starts_at, ends_at
```

### 8.2 Материализованные агрегаты

```
AthleteStats:
  - athlete_id, sport_id, season_id
  - competitions_count, wins, draws, losses, goals/points

TeamStats:
  - club_id, sport_id, season_id
  - competitions_count, wins, draws, losses, goals_for, goals_against
```

- Пересчёт при изменении результата матча
- Рейтинг (ELO/ATP) — v2

### 8.3 Claim механизм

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

---

## 9. Права доступа (ABAC)

### 9.1 Роли

| Роль | Область | Ключевые права |
|---|---|---|
| `super_admin` | Платформа | Всё |
| `structure_admin` | Structure + дочерние | Управление соревнованиями и пользователями в поддереве |
| `competition_admin` | Competition | Полное управление соревнованием |
| `judge` | Competition | Ввод счёта и управление матчами |
| `club_admin` | Club | Управление командами, составами, подача заявок на соревнования |
| `athlete` | Личный кабинет | Просмотр, регистрация, claim результатов |
| `viewer` | Публичное | Только чтение |

### 9.2 Модель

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

### 9.3 Разрешения

```
Competition:  create|read|update|delete|publish_schedule|manage_registrations|advance_stage|manage_results
Match:        read|update_score|manage_events
Team:         create|read|update|manage_roster|submit_registration|withdraw_registration
Athlete:      read|claim_result
Structure:    create|read|update|manage_members
```

---

## 10. Регистрация участников

- Ручное внесение организатором
- Самостоятельная регистрация через форму
- Импорт из CSV/Excel
- `club_admin` подаёт заявку на участие команды от имени клуба
- Организатор задаёт требования через `ParticipationRule`

> Детали формы регистрации и валидация — в разработке

---

## 11. Уведомления

### 11.1 Каналы

- Email
- Telegram (per-федерация бот, white-label)
- Привязка Telegram: deep link `t.me/federationbot?start=TOKEN`

### 11.2 События

| Событие | Кому | Канал |
|---|---|---|
| Регистрация команды/участника на соревнование | Организатор | Email |
| Регистрация подтверждена | Спортсмен / команда | Email |
| Расписание опубликовано | Все участники | Email |
| Матч начинается через N часов | Участники матча | Email + Telegram |
| Результат матча внесён | Участники матча | Telegram |
| Этап завершён, следующий сгенерирован | Все участники | Email |
| ClaimRequest подан | Организатор | Email |
| ClaimRequest подтверждён/отклонён | Спортсмен | Email |

### 11.3 Настройки

```
NotificationPreference:
  - user_id
  - event_type  enum: registration_confirmed | schedule_published | ...
  - channel     enum: email | telegram
  - enabled     boolean
```

- Гранулярные настройки в v1

---

## 12. Нефункциональные требования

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

---

## 13. API

- REST, URL-версионирование: `/api/v1/`
- Публичный API с ключами — v2
- GraphQL — v2 при наличии спроса

---

## Открытые темы

- [ ] Регистрация участников — детали формы, валидация через ParticipationRule

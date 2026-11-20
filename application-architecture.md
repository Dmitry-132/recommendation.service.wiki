## 1. Компоненты приложения

```mermaid
flowchart TD
    TGUser["Пользователь (Telegram)"]
    Manager["Менеджер"]
    ExtAPI["Внешняя система (API)"]

    TelegramApi("Telegram API")
 
    PG[("PostgreSQL (Rules)")]

    subgraph Service["Recommendation Service"]
        H2[("H2 (Users and Transactions)")]
        TGListener["TelegramBotUpdatesListener"]
        TGService["TelegramBotService"]
        RecController["RecommendationController"]
        RuleController["RuleController"]
        
        RecService["RecommendationService"]
        RuleEngine["RuleEngineService"]
        RuleService["DynamicRuleService"]
        CacheService

        RecRepo["RecommendationsRepository && CompositeRecommendationsRepository"]
        RuleRepo["DynamicRuleRepository"]

        RuleSet[("RecommendationRuleSet (Захардкоженые правила)")]

        Cache["Caffeine Cache"]
    end

    %% Внешние вызовы 
    TGUser -->|/recommend| TelegramApi
    TelegramApi -->|Long Polling| TGListener
    TGListener --> TGService

    ExtAPI -->|"GET /recommendation {user_id}"| RecController
    RecController --> RecService

    Manager -->|CRUD /rule| RuleController
    RuleController --> RuleService
    RuleController --> CacheService


    %% Работа сервисов
    TGService --> |.getRecommendationsForUser| RecService
    TGService --> |.findUserByUsername| RecRepo

    RecService --> |Проверяет статические правила| RuleSet
    RecService -->|"findAll(); incrementHitCount()"| RuleRepo
    RecService -->|Проверяет правила| RuleEngine

    RuleService -->|Работает с правилами| RuleRepo

    CacheService -->|"clearAllCaches()"| Cache

    RuleEngine -->|Читает данные| RecRepo

    RecRepo -.->|Кеширование| Cache

    %% Работа с БД
    RecRepo -->|JDBC| H2
    RuleRepo -->|JPA| PG
```

## 2. Работа алгоритма выдачи рекомендаций

```mermaid
flowchart TD

    StartAPI([Внешний запрос GET /recommendation]) --> GetUser

    GetUser[Получить данные пользователя] --> CheckStatic{staticRulesEnabled?}

    %% Ветка статических правил
    CheckStatic -->|Да| RunStatic[Проверить статические правила]
    RunStatic --> AddStatic[Добавить подходящие]
    CheckStatic -->|Нет| LoadDynamic

    AddStatic --> LoadDynamic[Загрузить DynamicRule из PostgreSQL]

    %% Цикл
    LoadDynamic --> LoopStart{Есть не просмотренные правила?}

    LoopStart -->|Да| CheckRule{Правило подходит под текущего пользователя?}
    CheckRule -->|Нет| LoopStart
    CheckRule -->|Да| IncHit[Увеличить hit_count]
    IncHit --> AddDynamic[Добавить рекомендацию]
    AddDynamic --> LoopStart

    %% Завершение
    LoopStart -->|Нет| ReturnResult[Вернуть общий список]
    ReturnResult --> Stop([Конец])
```
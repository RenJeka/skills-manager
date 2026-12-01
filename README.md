# skills-manager

Бібліотека скілів для AI-агентів (Claude Code, Codex, Gemini CLI, Antigravity). Це бекап програми [Skills Manager](https://github.com/xingkongliang/skills-manager), а не її код.

Плагіни й моди для Claude Code живуть окремо: [RenJeka/claude](https://github.com/RenJeka/claude).

## Як це працює

На комп'ютері скіли лежать в одному місці, `~/.skills-manager/skills`. Програма створює в папках агентів ярлики на них, тому скіл редагується один раз, а зміна доступна всім агентам, де його ввімкнено.

```
~/.skills-manager/skills/handoff            <- сам скіл (цей репозиторій)
~/.claude/skills/handoff                    -> ярлик
~/.gemini/config/skills/handoff             -> ярлик
```

| Що тут є | Для чого |
|---|---|
| `<назва-скіла>/` | Скіл: `SKILL.md` і, за потреби, додаткові файли |
| `.skills-manager/` | Службові дані програми: теги, пресети, перемикачі. Руками не редагувати |

## Скіли

### Код і проєктування

| Скіл | Що робить | Джерело |
|---|---|---|
| [code-naming-audit](code-naming-audit) | Аудит однотипності назв у репозиторії | локальний |
| [code-review-2](code-review-2) | Перевірка змін за двома осями: стандарти коду й відповідність задачі. Ім'я скіла: `code-review` | [mattpocock/skills][mp] |
| [codebase-design](codebase-design) | Словник для проєктування глибоких модулів | [mattpocock/skills][mp] |
| [improve-codebase-architecture](improve-codebase-architecture) | Пошук місць для покращення архітектури, HTML-звіт | [mattpocock/skills][mp] |
| [request-refactor-plan](request-refactor-plan) | План рефакторингу дрібними комітами через інтерв'ю | [mattpocock/skills][mp] |
| [spec-driven-development](spec-driven-development) | Специфікація перед кодом | [addyosmani/agent-skills][ao], відрізняється від поточної версії |

### Опитування про план

| Скіл | Що робить | Джерело |
|---|---|---|
| [grill-me](grill-me) | Прискіпливе інтерв'ю про план чи рішення | [mattpocock/skills][mp] |
| [batch-grill-me](batch-grill-me) | Те саме, але питання раундами, по кілька одразу | [mattpocock/skills][mp] |
| [grill-with-docs](grill-with-docs) | Те саме, і паралельно створює документи (ADR, глосарій) | [mattpocock/skills][mp] |

### Сесії та розмови

| Скіл | Що робить | Джерело |
|---|---|---|
| [handoff](handoff) | Стискає розмову в документ для продовження роботи | локальний |
| [claude-handoff](claude-handoff) | Передає розмову новому фоновому агенту | [mattpocock/skills][mp] |
| [conversation-search](conversation-search) | Пошук і відновлення розмов Claude Code | [akatz-ai/cc-conversation-search][cs] |
| [day-review](day-review) | Огляд роботи за день чи період | локальний |

### Керування скілами

| Скіл | Що робить | Джерело |
|---|---|---|
| [find-skills](find-skills) | Пошук і встановлення скілів | [vercel-labs/skills][vl] |
| [manage-skills](manage-skills) | Керування бібліотекою через `skills-manager-cli` | [xingkongliang/skills-manager][sm] |

## Відновлення на іншому комп'ютері

1. Встановіть [Skills Manager](https://github.com/xingkongliang/skills-manager/releases).
2. На сторінці **Backup** вкажіть `git@github.com:RenJeka/skills-manager.git`.
3. Відновіть бібліотеку й увімкніть потрібні скіли для агентів.

API-ключі, токени й налаштування комп'ютера в бекап не входять.

## Правила

- Скіли додаються й змінюються через програму. Pull request тут не потрібні.
- Якщо PR усе ж є, зливайте його через **Squash and merge**. Звичайний merge-коміт зупиняє бекап з помилкою `sync blocked: an old skills-manager version…`.
- Репозиторій публічний: жодних паролів, ключів чи внутрішніх даних у скілах.
- Плагіни сюди не додаємо, їхнє місце в [RenJeka/claude](https://github.com/RenJeka/claude).

## Ліцензії

Скіли з указаним джерелом належать їхнім авторам. Репозиторії-джерела поширюються за ліцензією MIT, її текст є в кожному з них.

[mp]: https://github.com/mattpocock/skills
[ao]: https://github.com/addyosmani/agent-skills
[cs]: https://github.com/akatz-ai/cc-conversation-search
[vl]: https://github.com/vercel-labs/skills
[sm]: https://github.com/xingkongliang/skills-manager

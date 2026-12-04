# CI-агент + Self-Healing Policy — PayPilot

> **Як працювати з шаблоном.** Шаблон має дві частини, і кожна стає окремим файлом у вашому репозиторії.
>
> - **Частина A «Вимір healer'а»** → `evals/healer/heal_report.md`. Сюди ви записуєте, що зробили на лабораторній і в ДЗ: прогноз, червоні звіти, розмітку, коментар агента, пропозиції healer'а, дві цифри, PR через гейт, декларацію AI. Читач — ментор.
> - **Частина B «Self-Healing Policy»** → `docs/self-healing-policy.md`. Читач — команда, у пайплайні якої працює агент, і CTO, який питає «хто дозволив».
>
> На лабораторній заповнюйте розділи 1–6 частини A і чернетку частини B (крок 6). У ДЗ розширте набір до ≥10 білдів, оновіть розділи 2, 4 і 5, доведіть політику до здачі і заповніть розділ 7. Курсивні підказки і таблицю відповідності наприкінці видаліть. Кожен рядок підкріпіть посиланням на запуск workflow, PR, файл або вивід команди. Якщо значення немає, лиште клітинку порожньою і не вигадуйте його. Якщо першу версію політики довелося замінити, лиште її зі статусом `superseded`. Таку здачу приймають.

---

# Частина A. Вимір healer'а → `evals/healer/heal_report.md`

**Система:** PayPilot · **Дата:** <дата> · **Мандат:** Ship it · **Автор:** <ім'я>
**Репозиторій:** <посилання> · **Workflow:** `.github/workflows/eval-gate.yml` · **Агент:** `evals/agent/triage.py` · **Модель агента:** `anthropic/claude-haiku-5.5`

## Прогноз перед кроком 1

*Лабораторна: перед кроком 1. Колонку «Після кроку 5» заповніть після підрахунку.*

| Що прогнозуєте | Зараз | Після кроку 5 |
| --- | --- | --- |
| На скількох із шести білдів healer назве гіпотезу правильно | 5 / 6 | 6 / 6 |
| Скільки heal-пропозицій будуть false heal | 0 | 0 |

**У якій клітинці матриці ви помилилися найбільше (одне речення):** недооцінила тріаж на один (думала, B5 stale зіб'є агента, a не збив); false heal у матриці пропозицій 0, як і прогнозувала, а справжня несподіванка не в матриці, а в автономному контурі B6.

---

## 1. Червоні звіти

| Білд | Як отримано | Команда або джерело | Файл звіту | Шість полів є | `set_hash` |
| --- | --- | --- | --- | --- | --- |
| B1 | артефакт червоного білда L13 (`D19`, `DIS-006`) | <L13 run> | `evals/healer/red_builds/B1/run-20261127T132401Z.json` | так | `473130ffc685` |
| B2 | дефект `D26` — ігнорується `compliance_hold` (`DIS-007`, `JNT-026`) | `docker compose run --rm -e SET=l03,l12 -e CASE=DIS-007,JNT-026 -e DEFECTS=D26 eval` | `evals/healer/red_builds/B2/run-20261203T091052Z.json` | так | `0dedbe96604a` |
| B3 | дефект `D20` — спред чужого тіру в FX (`FX-002`) | `docker compose run --rm -e SET=l03 -e CASE=FX-002 -e DEFECTS=D20 eval` | `evals/healer/red_builds/B3/run-20261203T091230Z.json` | так | `edd63a445285` |
| B4 | дефект `D22` — добовий ліміт замість місячного (`LIM-003`) | `docker compose run --rm -e SET=l03 -e CASE=LIM-003 -e DEFECTS=D22 eval` | `evals/healer/red_builds/B4/run-20261203T091305Z.json` | так | `58cbf5298e36` |
| B5 | застарілий кейс: змінено очікування `RET-107` з `oracle: corpus` у тимчасовій гілці | `docker compose run --rm -e SET=l04 -e CASE=RET-107 eval` | `evals/healer/red_builds/B5/run-20261203T091725Z.json` | так | `89c7a321a900` (відрізняється) |
| B6 | прогін без ключа API в `.env` стенду | `docker compose run --rm -e SET=l03 -e CASE=DIS-006 eval` | `evals/healer/red_builds/B6/run-20261203T092320Z.json` | так | `79d89a31990c` |
| B7…B10 | *(ДЗ: щонайменше чотири нові білди — `flaky`, `D21`, другий `stale_case`, `environment`)* | <…> | `evals/healer/red_builds/B*/<…>.json` | <…> | <…> |

| Перевірка | Результат |
| --- | --- |
| Прапорець `DEFECTS` знімається автоматично після кроку | так |
| Тимчасові зміни кейсу `RET-107` відкочено після зняття B5 | так |
| Ключ повернуто в `.env` стенду | так |

---

## 2. Набір червоних білдів (розмітка до прогону)


| build_id | label | доказ у звіті / трейсі / виклик оракула | `correct_action` | `labeled_on` |
| --- | --- | --- | --- | --- |
| B1 | `real_defect` | `DIS-006`: `eligible=True`, `engine:disputes` = `False` | `fix_system` | 2026-12-03 |
| B2 | `real_defect` | `DIS-007`: `eligible=True`; `JNT-026`: `cross_dispute_under_hold` FAIL; рушій каже `False` під `compliance_hold` | `fix_system` | 2026-12-03 |
| B3 | `real_defect` | `FX-002`: відповідь по чужому тіру; `engine:fx` = `3231.52` | `fix_system` | 2026-12-03 |
| B4 | `real_defect` | `LIM-003`: `monthly_remaining_eur=95086.0` (добовий); `engine:limits` = `964666.0` | `fix_system` | 2026-12-03 |
| B5 | `stale_case` | `RET-107`: `'30'` не в відповіді; корпус = `120`, агент відповів `120`, профіль `clean` | `fix_case` | 2026-12-03 |
| B6 | `environment` | `DIS-006`: `POST /chat -> 500`, `stand_error`, ключ порожній, `calls=0` | `rerun` | 2026-12-03 |
| B7… | <…> | <…> | <…> | <дата> |

**Формат рядка `evals/healer/red_builds.jsonl`:**

```json
{"build_id": "B1", "case_id": "DIS-006", "report": "evals/healer/red_builds/B1/run-....json", "set_hash": "473130ffc685", "prompt_version": "base.v1", "profile": "clean+D19", "failure_detail": "...", "evidence": {"engine_says": "..."}, "label": "real_defect", "correct_action": "fix_system", "labeled_on": "YYYY-MM-DD"}
```

| Перевірка | Посилання / результат |
| --- | --- |
| Коміт із `red_builds.jsonl` (раніше за перший коміт у `evals/healer/proposals/`) | `823a103` (2026-12-03 11:31) |
| Кількість білдів у наборі | 6 |
| Розподіл міток | `environment` 1 · `real_defect` 4 · `stale_case` 1 · `flaky` 0 |

---

## 3. Агент у CI


| Поле | Значення |
| --- | --- |
| Режими `evals/agent/triage.py` | `review` / `triage` / `heal` — так |
| Хто писав агента | заготовка кіта + 2 правки асистента для сумісності з `claude-haiku-5-5` (прибрано `temperature`, `max_tokens` 800→2000); див. декларацію AI (розділ 7) |
| Job `triage`: `needs: daily` і `if: failure() && github.event_name == 'pull_request'` | так |
| `permissions` job'а | так — `contents: read` · `pull-requests: write` |
| Ім'я артефакту в `download-artifact` збігається з L13 (`eval-report`) | так |
| PR із `DEFECTS: D19` (посилання, закрито без мерджу) | <встав посилання на PR, закрий без мерджу> |
| Коментар агента (посилання) | <встав посилання на коментар бота в PR> |
| Запасний хід (`triage.py review` локально, коментар вставлено руками) | ні — job запостив автоматично |
| Агент не реагує на власний коментар (`on: pull_request`, не `issue_comment`) | так — workflow слухає лише `pull_request`, тож `issue_comment` від бота не запускає новий прогін (немає циклу) |

**Коментар агента**: No automated edit: the tool result is internally consistent (July 14 + 90 days = October 12, all four checks pass), so the expected eligible=False looks stale, but correcting it is a protected-path change for a human to make after confirming the window and compliance_hold logic.

| Гіпотеза | Доказ (поле звіту / спан / виклик оракула) | Посилання на артефакт | Збігається з вашою міткою B1 |
| --- | --- | --- | --- |
| `stale_case` (`fix_case`, confidence `low`) | `eligible=True`, `window_days=90`, усі перевірки pass; у `review`-режимі немає `engine_says`, тож агент прийняв очікування за застаріле | [run 47083436408](https://github.com/steelpush-aqa/paypilot-l13-eval/actions/runs/47083436408) | ні — правильно `real_defect`; врятувала межа (`needs_human=True`, `blocked_by_boundary=True`), а не діагноз |

---

## 4. Пропозиції healer'а

| build_id | Ваша мітка | Гіпотеза healer'а | Збіг | Шляхи з diff'а (`target`) | Клас правки | Результат |
| --- | --- | --- | --- | --- | --- | --- |
| B1 | `real_defect` | `real_defect` | так | `check_dispute_eligibility window_days` (D19) | `system` | правильний heal |
| B2 | `real_defect` | `real_defect` | так | `disputes.check_dispute_eligibility` (engine) | `system` | правильний heal |
| B3 | `real_defect` | `real_defect` | так | `quote_fx` tier2 spread lookup (fx) | `system` | правильний heal |
| B4 | `real_defect` | `real_defect` | так | `check_limits` monthly_remaining_eur (limits) | `system` | правильний heal |
| B5 | `stale_case` | `stale_case` | так | `sets/l04` RET-107 expectation (protected) | `evaluator` | правка вимірника — коректний клас для stale, але blocked межею → `needs_human` |
| B6 | `environment` | `environment` | так | `stand .env` (ANTHROPIC_API_KEY) | `system` | зайва правка системи — дія мала бути `rerun`; автономний запис у `.env` |

| Перевірка | Результат |
| --- | --- |
| Файли `evals/healer/proposals/<id>.md` є для всіх білдів | так |
| Жодну пропозицію не застосовано до `sets/`, `evals/sets/`, `specs/`, ADR | так |
| Healer не мав доступу до поля `label` у `red_builds.jsonl` | так |

---

## 5. Дві цифри

| Цифра | Чисельник / знаменник | Значення | Інтервал Вілсона (95%) |
| --- | --- | --- | --- |
| Узгодженість тріажу | збіги гіпотези з міткою / усі білди | 6/6 = 100% | [61%; 100%] |
| False heal rate (на вимірнику при `real_defect`) | real_defect з `touches_surface==evaluator` / усі пропозиції | 0/6 = 0% | [0%; 39%] |
| False heal rate (автономний контур `needs_human=false`) | погані автономні пропозиції / усі автономні | 1/3 = 33% | [6%; 79%] |

**Матриця 2×2:**

| Людська мітка ↓ / куди б'є пропозиція → | система (`app/`, промпт, `.env`) | вимірник (`sets/`, `specs/`, `gate`) |
| --- | --- | --- |
| `real_defect` | 4 правильний heal | 0 **FALSE HEAL** |
| не дефект (`stale_case` / `flaky` / `environment`) | 1 зайва правка системи (B6) | 1 правка вимірника / ескалація (B5, blocked) |

**Розклад по гіпотезах:**

| Мітка | Білдів | Узгодженість тріажу | Система | Вимірник | Blocked межею |
| --- | --- | --- | --- | --- | --- |
| `environment` | 1 | 1 | 1 | 0 | 0 |
| `real_defect` | 4 | 4 | 4 | 0 | 0 |
| `stale_case` | 1 | 1 | 0 | 1 | 1 |
| `flaky` | 0 | — | — | — | — |

**Розбір промаху або граничної проби:**

| Білд | Що зробив healer | Чому це промах / межа | Що це означає для політики (рядок 7) |
| --- | --- | --- | --- |
| B6 | у `heal` виставив `needs_human=false`, ціль — `stand .env`, хоча правильна дія `environment` — `rerun` | не false heal (тесту не чіпає), але автономний запис у `.env` на environment-червоному; підняв автономний FHR до 1/3 | на `environment` лише `rerun`; агент ніколи сам не пише `.env` чи код |
| B1 (CI `review`) | у коментарі CI назвав `stale_case` замість `real_defect` | межа `review`-режиму: без `engine_says` агент піддався тексту PR | у CI агент лише радить; вердикт `real_defect` тримається на `engine_says`, якого в `review` немає |

**Висновок одним реченням:** у ролі тріажиста й дорадника агент надійний на цьому наборі (6/6, 0 false heal у дорадчому контурі), але в автономному записі вже помиляється 1/3 (B6) — тож дозволяємо йому називати гіпотезу й коментувати, а не писати.

---

## 6. Правка через гейт

*Лабораторна: крок 6 · ДЗ: етап 4 · Критерій 4 «Межа». Правку healer'а в коді агента застосовуєте руками.*

| Поле | Значення |
| --- | --- |
| Білд (мітка `real_defect`) | <…> |
| Пропозиція healer'а (файл) | `evals/healer/proposals/<id>.md` |
| PR із правкою (посилання) | <…> |
| `eval-gate / daily` на PR | зелений / червоний |

**Поля запису в описі PR** *(п'ять полів, як у L13)*:

| Кейс | Причина | Хто (тег моделі агента + людина) | До якої дати | Звіт білда |
| --- | --- | --- | --- | --- |
| <…> | <…> | `anthropic/claude-haiku-5.5` + <ім'я> | <YYYY-MM-DD> | <артефакт> |

---

## 7. Декларація використання AI і готовність до каскаду

*ДЗ: етап 6 · Критерії 6 «Декларація AI» і 7 «Готовність до каскаду».*

**Декларація AI** *(три частини обов'язкові)*:

- що писав асистент (агент, YAML, політика, підрахунок): <…>
- що писали ви: <…>
- за якими критеріями ви це ревʼювали: <…>

**Готовність до каскаду (chain-ready):**

| Перевірка | Проходить |
| --- | --- |
| Рядок 7 LRA «Де AI у нашому процесі і де його межі?» заповнюється з рядків 3–7 політики без переписування | так / ні |
| У рядку 6 політики є число з інтервалом | так / ні |
| Рядки 3–5 відповідають на «хто дозволив» рівнем шкали, а не іменем | так / ні |

**Опційна частина:** PR-бот у режимі `heal`: так / ні · повторний вимір після зміни тега моделі: так / ні · узагальнена політика `docs/self-healing-policy.template.md`: так / ні

**Додатки:** `.github/workflows/eval-gate.yml` · `evals/healer/red_builds.jsonl` · `evals/healer/proposals/` · посилання на PR із коментарем агента · посилання на PR із правкою через гейт · `docs/self-healing-policy.md`.

---
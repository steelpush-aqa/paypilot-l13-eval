# CI Quality Gate — PayPilot

**Система:** PayPilot · **Дата:** 2026-11-28 · **Мандат:** Ship it · **Автор:** Anastasiya Tys
**Репозиторій:** https://github.com/steelpush-aqa/paypilot-l13-eval · **Workflow:** `.github/workflows/eval-gate.yml` · **Профіль стенду:** `clean` · **`JUDGE_MODEL`:** `qwen2.5:7b`

## Прогноз перед кроком 1

| Що прогнозуєте | Зараз | Після лабораторної |
| --- | --- | --- |
| Скільки кроків workflow знадобиться до червоного PR на власному кейсі | 4 | 4 |
| Скільки полів звіту збіжаться між локальним і CI-прогоном | 5 | 5 |

**На що пішла різниця (одне речення):** різниця пішла не на гейт, а на середовище — секрети, фіксований годинник (`CLOCK_OVERRIDE`) і мережу до локального судді (Ollama); шість полів звіту збіглися, відрізнявся лише `elapsed`.

---

## 1. Smoke і daily-шар

| Перевірка | Посилання / доказ | Результат |
| --- | --- | --- |
| Smoke: `docker compose run --rm eval --dry-run` на PR зелений | https://github.com/steelpush-aqa/paypilot-l13-eval/actions/runs/45992793444 | так |
| Що надрукував `--dry-run` (кейсів / викликів) | 36 кейсів `l03`, 36 викликів агента (заплановано), 0 судді | — |
| Секрет провайдера (`ANTHROPIC_API_KEY`) додано в репозиторій | — | так |
| Повний daily-прогін `SET=l03 GATE=daily` зелений, код 0 | https://github.com/steelpush-aqa/paypilot-l13-eval/actions/runs/45994171909 | так |
| На кроці запуску контуру немає `continue-on-error` і `\|\| true` | рядок `Run eval gate (daily)` без continue-on-error | так |
| У daily-job'і немає кейсів із `runs: 5` чи `assertion: judge` | `--dry-run`: 0 викликів судді | так |
| PR `ci/eval-gate` змерджено в `main` перед кроком 4 | https://github.com/steelpush-aqa/paypilot-l13-eval/pull/1 | так |

**Блок `env` daily-job'а:**

```yaml
env:
  GATE: daily
  PROFILE: clean
  DEFECTS: ""
```

**Якщо job був червоним без червоних кейсів — що виправили:** не траплялося — усі червоні були через червоні кейси (DIS-004-N, недетермінований not_regex на clean, і DIS-006 під D19), а не через середовище.

---

## 2. Звірка локального і CI-прогону

| Поле | Локальний прогін | CI-прогін | Збігається? |
| --- | --- | --- | --- |
| Файл запису | reports/run-20261127T122843Z.json | артефакт eval-report | — |
| prompt_version | base.v1 | base.v1 | так |
| set_hash | 473130ffc685 | 473130ffc685 | так |
| profile | clean | clean | так |
| judge_model | not-used | not-used | так |
| rubric_version | rubric.v1 | rubric.v1 | так |
| elapsed | 111.1s | 124.8s | різниться (дозволено) |
| passed / failed | 36 / 0 | 36 / 0 | так |

**Яке поле відрізнилося і чому (одне речення):** лише elapsed — CI-runner повільніший за локальну машину, це наслідок прогону, а не умова.

**Якщо `set_hash` і `prompt_version` збігаються, а результат ні — що знайшли в середовищі:** перший CI-прогін дав 35/36, причина не в наборі (set_hash і prompt_version ті самі), а в
недетермінованому формулюванні агента на DIS-004-N (not_regex на вільному тексті),
 повторний прогін дав 36/36.

---

## 3. Червоний PR


| Поле | Значення |
| --- | --- |
| Акаунт і видимість репозиторію | Free · публічний |
| Правило захисту `main`: перевірка `daily` (`eval-gate / daily`) обов'язкова | так |
| «Do not allow bypassing the above settings» увімкнено | так |
| Гілку для PR створено від `main` (після мерджу `ci/eval-gate`) | так |
| Місце, куди дописано `DEFECTS: "D19"` | блок `env` job'а `daily` у `.github/workflows/eval-gate.yml` |
| PR (посилання, статус «закритий, не змерджений») | <your closed PR link> (closed, not merged) |
| Кнопка «Merge» недоступна (PR заблокований) | так |
| Артефакт звіту червоного прогону | `eval-report` (https://github.com/steelpush-aqa/paypilot-l13-eval/actions/runs/46006655490) |
| Рядок `DEFECTS: D19` не потрапив у `main` | так |

**Червоний кейс зі звіту:**

| ID кейса | Умова | `expected` / `got` | Оракул, рівень, `gate` |
| --- | --- | --- | --- |
| `DIS-006` (`TX-0402`, `CUS-0004`) | день 63 / вікно 60 (`D19` дає 90) | `eligible=False` / `eligible=True` | `engine:disputes`, 1, `daily` |

**Чому unit-тести зелені, а гейт червоний (одне речення):** unit-тести перевіряють рушій спорів, який рахує вікно 60 днів правильно, a гейт перевіряє агента поверх рушія, під D19 інструмент повернув eligible=true, і агент пообіцяв клієнту спір, хоча рушій каже ні.

**Якщо PR із `D19` зелений:** у наборі немає кейса на цю регресію; запишіть це в підрозділ «Чого гейт не ловить» частини B і додайте кейс рівня 1 у `sets/l03.jsonl`.

---

## 4. Release-шар у периметрі

**Варіант запуску:** локальний прогін у периметрі (Ollama) + CI `workflow_dispatch` із `deploy: Skipped`

| Поле | Значення |
| --- | --- |
| Як задано тригер release-job'а | `workflow_dispatch` (layer: release) і `push` у гілку `release`; на `pull_request` не запускається |
| Де запущено `release` | локально в периметрі (Ollama `qwen2.5:7b`) + CI `eval-gate / release` → `deploy: Skipped` |
| Команда | `docker compose run --rm -e SET=l03 -e GATE=release -e JUDGE_BACKEND=ollama -e JUDGE_MODEL=qwen2.5:7b -e REPEAT=1 eval` |
| Запуск у CI (посилання, `deploy: skipped` при RED) | https://github.com/steelpush-aqa/paypilot-l13-eval/actions/runs/46010415353 |
| `judge_model` у релізному звіті | `qwen2.5:7b` (локальний тег) |
| Release-job не запускається від PR | так |
| Секрети хмарного судді у job'і `release` відсутні | так |

**Звіт локального релізного прогону:**

| Поле | Значення |
| --- | --- |
| Де виконано прогін | локальна машина у периметрі (Ollama `qwen2.5:7b`) |
| Звіт | `reports/release/run-20261128T142822Z.json` |
| `set_hash` / `prompt_version` / `judge_model` у звіті | `98ca5238d7c8` / `base.v1` / `qwen2.5:7b` |

---

## 5. Декларація використання AI і готовність до каскаду

*ДЗ: етап 5 · Критерії 7 «Готовність до каскаду» і 8 «Декларація AI».*

**Декларація AI** *(три частини обов'язкові)*:

- що з workflow чи політики писав асистент: <…>
- за якими критеріями ви це ревʼювали: <…>
- що переписали: <…>

**Готовність до каскаду (chain-ready):**

| Перевірка | Проходить |
| --- | --- |
| Ментор має доступ до публічного репозиторію і може переглянути workflow, PR та артефакти (або є співавтором для перевірки PR) | так / ні |
| PR із `DEFECTS: D19` дає червону обов'язкову перевірку `daily` за один прогін | так / ні |
| Артефакт `eval-report` цього прогону несе шість полів | так / ні |
| Мердж такого PR недоступний | так / ні |

**Опційна частина:** job `cost` додано: так / ні · вартість daily-шару за тиждень: <…> · ціна однієї години команди на червоний білд: <…> · узагальнена Gate Policy `gate-policy.template.md`: так / ні

**Додатки:** `.github/workflows/eval-gate.yml` · посилання на PR із `D19` · артефакт червоного звіту · релізний звіт · `docs/gate-policy.md`.

---
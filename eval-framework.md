# Eval Framework + ADR — контур оцінювання PayPilot

**Система:** PayPilot · **Дата:** 2026-12-06 · **Мандат:** Ship it · **Автор:** Олександр Приходченко · **Репозиторій ДЗ:** https://github.com/oleksandrPrykhod/paypilot-homework11-prykhodchenko · **Коміт кіта:** `5db4dd0` · **Стенд:** `74f1995` (тека `paypilot-stand-shared`), профіль `clean`, агент `claude-haiku-5-5` через Anthropic напряму (`.env` стенду: `LLM_PROVIDER=anthropic`, `LLM_MODEL=claude-haiku-5-5`; `doctor.py`: `llm provider [OK] anthropic`, `anthropic api reachable [OK] HTTP 200`; до 2026-12-06 стенд працював через OpenRouter — `anthropic/claude-haiku-5.5`, на ньому зроблено ДЗ1–ДЗ10) · **`JUDGE_MODEL`:** `ollama:qwen2.5:7b` (рекомендація ДЗ9; щоденний шар суддю не викликає)

---

## Прогноз перед кроком 1

| Що прогнозуєте | Зараз | Після лабораторної |
| --- | --- | --- |
| Скільки команд ви запускаєте руками, щоб отримати повну картину по наборах L03–L11 | 6 (прогноз 2026-12-06 14:40, до кроку 1) | 1 — `docker compose run --rm eval` (набори L03–L08, L12 і unit-тести L11); калібрування судді й мутанти лишаються окремими входами. Інвентаризація показала, що «зараз» було не 6, а щонайменше 9 різних команд |
| Скільки з шести полів версії у вашому останньому звіті кажуть правду | 4 | 6 з 6: `prompt_version` з тексту промпту (мітка стенду окремим полем), `set_hash` вмісту кейсів, `profile` з дефектами, `judge_model` `not-used` без судді, `rubric_version`, `elapsed` |

**Що змінилося і що це означає (одне речення):** замість ≈ 9 ручних команд з різними звітами — одна команда й один запис із шістьма правдивими полями, тож два прогони можна покласти поруч `--compare` за секунди замість 6 хв читання JSON; найбільше помилився з першим числом — ручних входів було більше, ніж пам'ятав.

---

## 1. Інвентаризація

| Скрипт / команда | Заняття | Компонент | Вхід | Вихід | Примітка |
| --- | --- | --- | --- | --- | --- |
| `loader.py`, `load(path)` | L03 | dataset manager | шлях до `.jsonl` | список валідованих кейсів | приклад формату |
| `loader.set_hash(path)` через `validate.py` (`docker compose run --rm -e SET=… eval validate.py`) | L03 | dataset manager | шлях до одного `.jsonl` | 12 символів sha256 байтів файлу + зведення набору | хешує байти одного файлу з кінцями рядків — замінюється `set_hash()` кроку 2 |
| `generate_from_engines.py` (у ДЗ2 — `generate_golden.py`) | L03 | dataset manager | рушії стенду `app/engines/*` | кейси з очікуваним від рушія (`.jsonl`) | генератор набору, не запуск прогону |
| `stand.py` (`chat`, `dialog`, `trace`, `state`, `reset`, `set_profile`, `set_defects`) | L03–L09 | eval runner | HTTP-запити до стенду | відповідь агента, дерево трейсу, рядки стану | клієнт стенду, частина ранера |
| `assertions.py`, `level1_exact` … `level7_judge`, `tool_*`, `state_row` | L03–L07 | assertion engine | відповідь, трейс, рядки стану, очікуване | `Verdict(passed, level, detail)` | драбина L03 + перевірки інструментів L07 |
| `judge.py`, `judge()` | L09–L10 | assertion engine (рівень 7) | питання, відповідь, рубрика, `JUDGE_MODEL` | `verdict / trigger / evidence_turn / quote` | самотест `python judge.py` — окремий вхід |
| `cli.py` → `runner.main()` (`docker compose run --rm eval --set … --profile … --gate …`) | L03–L09 | eval runner + assertion engine + result storage + reporting | ім'я набору, профіль, gate, `--only`, `--repeat` | вердикти, `reports/<set>-<profile>-<час>.json`, підсумок у консолі | **робить кілька речей одразу**: проганяє кейси, сам ставить вердикт, сам пише звіт і сам друкує підсумок |
| `console.py`, `case_lines()` | L03–L09 | reporting | рядок результату кейса | кольорові рядки в консоль | друк одного прогону, не порівняння двох |
| `tools/calibrate_run.py` | L09–L10 | окремий вхід (калібрування судді) | розмічений набір `l09_labels`, `JUDGE_MODEL` | `reports/calibration-*.json` | окремий цикл: судить записані відповіді, стенд не викликає |
| `tools/compare_judges.py` | L10 | окремий вхід (reporting калібрувань) | два звіти калібрування | інтервали Вілсона, кейси з різним вердиктом | порівнює суддів, а не прогони агента |
| `run_dialog.py` (кіт L08) | L08 | eval runner + result storage | сценарій B1–B4, модель, `--show-prompt` | `res-*.json` з ціною з трьох джерел | **кілька речей**: діалог, підрахунок ціни й запис; у кіті L12 його немає |
| `invariants.py` (ДЗ4) | L05 | eval runner + assertion engine | сценарій діалогу, `summarize_after` | вердикт інваріанта на кожному кроці, `reports/invariants-*.json` | **кілька речей**: веде діалог і сам перевіряє інваріант |
| `run_step.py` (ДЗ6, кіт L07 з MockServer) | L07 | eval runner + assertion engine + result storage | сценарій `scenarios/S*`, умова (baseline / дефект) | `gate-daily.json`, `gate-release.json` | **кілька речей**: мок історії, живий крок, перевірки й звіт gate |
| `l11/tools/run_mutants.py --set …` | L11 | окремий вхід (мутаційне тестування) | `mutants.toml`, набір тестів | `reports/mutants-*.json` | окремий цикл над unit-тестами модуля, не над агентом |
| `pytest tests/manual`, `pytest tests/generated` (кіт L11) | L11 | окремий вхід (unit-тести) | модуль `app/engines/fx.py` | passed / failed | у контурі — окремий блок `unit_tests`, не шостий набір |

**Скрипти, які роблять кілька речей одразу, і де ці частини в `run_eval.py`:** `runner.main()` (прогін + вердикт + запис + друк) розведено на чотири розділи `run_eval.py`: «2. eval runner» (`collect_oracles`, прогін кейса), «3. assertion engine» (`assert_case`, `joint_checks`), «4. result storage» (запис `reports/run-*.json`, `prompt_version`), «5. reporting» (`compare`); `run_dialog.py` L08, `invariants.py` L05 і `run_step.py` L07 у контур L12 не входять — їхні частини лишаються в репозиторіях ДЗ. Ручних запусків для повної картини L03–L11 за таблицею — щонайменше 9 різних команд (ранер на кожен набір L03–L09, калібрування судді, порівняння суддів, `run_dialog.py`, `invariants.py`, `run_step.py`, мутанти, два `pytest`), а не 6, як у прогнозі.

### Компоненти контуру

| Компонент | Файл / функція у вашому контурі | Приймає | Віддає | Чого не знає |
| --- | --- | --- | --- | --- |
| dataset manager | `run_eval.py` розділ 1: `set_names()`, `load_cases()`, `set_hash()`; валідація — `loader.load()` | імена наборів, фільтри `gate` / `CASE` | список кейсів і `set_hash` | чи буде на наборі суддя, як звернутися до стенду, куди піде запис |
| eval runner | `run_eval.py` розділ 2: `run_case()`, `collect_oracles()`, `_meter()`; клієнт стенду `stand.py`; ранер L09 `runner.run_case()` (звичайні кейси) і `runner._one_run()` (кейс зі спільною перевіркою) | кейси, `PROFILE`, `DEFECTS`, `JUDGE_MODEL` | відповіді, трейси, словник оракулів | як ставиться вердикт і що таке «червоний» кейс; як зберігається запис |
| assertion engine | `run_eval.py` розділ 3: `assert_case()`, `joint_checks()`; драбина `assertions.py`; рівень 7 — `judge.py` | кейс, словник результатів оракулів | вердикт на кейс і рівень | як звернутися до стенду: жодного HTTP, лише готовий словник оракулів |
| result storage | `run_eval.py` розділ 4: `prompt_version()`, `write_record()` → `reports/run-*.json` | вердикти й умови прогону | один запис прогону | як ставились вердикти й чи порівнюватимуть запис з іншим |
| reporting | `run_eval.py` розділ 5: `compare()` (`--compare A B`) | два записи прогонів | різниця умов, кейси, що змінили вердикт, код повернення | стенду й наборів: читає лише два записи |

---

## 2. Dataset manager і `set_hash`

| Поле | Значення |
| --- | --- |
| Точка входу до кейсів | `run_eval.load_cases(names, gate, only)` → `(кейси, set_hash)`; `loader.load()` лишається валідатором одного файлу |
| Що хешується | лише кейси, що пішли в прогін (id після фільтрів `GATE` і `CASE`), з усіх наборів `SET`, як вони записані у файлі (`_raw_cases`) — без імені файлу, шляху, часу й звіту |
| Алгоритм і довжина хешу в записі | канонічний JSON кожного кейса (`sort_keys=True`, `ensure_ascii=False`, `separators=(",", ":")`), кейси відсортовано за id, склеєно через `\n`, sha256 → перші 12 символів |
| Тести `step2` | 6 з 6 (`6 passed, 14 deselected`); `--dry-run SET=l03`: `set_hash 2eeadf91c793`, 37 кейсів; коміт `71b4208` |

&nbsp;

| Перевірка | `set_hash` до | `set_hash` після | Змінився? | Очікувано |
| --- | --- | --- | --- | --- |
| Дописано тестовий кейс у `sets/l03.jsonl` (копія FX-001, id `TMP-001`, daily) | `2eeadf91c793` | `caeca5f6826e` | так | так |
| Файл збережено з кінцями рядків CRLF | `caeca5f6826e` | `caeca5f6826e` | ні | ні |
| Тестовий кейс видалено | `caeca5f6826e` | `2eeadf91c793` | так | хеш повернувся до першого |

**Якщо результат не збігся з очікуваним — що виправили:** збіглося з першого разу. Збіг з еталоном: `SET=l03` daily — `2eeadf91c793` (37 кейсів), увесь щоденний контур — `58cf5b498718` (71 кейс). Перевірки дописування / CRLF / видалення зроблено на копії `sets/` у тимчасовій теці, тож `sets/l03.jsonl` у репозиторії не змінювався.

---

## 3. Ранер і assertion engine

| Перевірка | Як перевірили | Результат |
| --- | --- | --- |
| `run_eval.py` — одна точка входу для всіх наборів | `docker compose run --rm eval --dry-run` (типово `SET=all`: l03, l04, l05, l06, l07, l08, l12) | так — один виклик рахує 7 наборів, 71 кейс щоденного шару |
| Assertion engine приймає словник результатів оракулів | `assert_case(case, answer, oracles: dict)` → `joint_checks(oracles)` | так |
| Ранер збирає словник, assertion лише читає (жодного HTTP у перевірці) | `collect_oracles(stand, case, run)` у розділі «2. eval runner» — єдине місце, що звертається до `stand.tool_calls()` і `stand.state()`; `joint_checks()` отримує готовий словник; тест `step3` на підставному стенді без мережі — 1 passed | так |
| Суддя не потрапляє в щоденний шар (поле `gate`) | `--dry-run`: 71 кейс, 72 виклики агента, суддя 0; `GATE=all --dry-run`: 90 кейсів (71 daily + 19 release), 264 виклики агента, 40 викликів судді | так — виклики судді лише в релізному шарі |
| `tests/manual/` і `tests/generated/` — окремий вхід, а не набір кейсів | `unit-тести L11: manual — 8, generated — 29` окремим рядком під таблицею наборів (pytest-елементи: 6 і 28 функцій, по одній параметризованій); у прогоні — окремий блок `unit_tests`: 8 passed, 29 passed | так |

**Словник оракулів для `JNT-026`** *(ключі, які зібрав ранер; рядок `SKIP` із прогону `SET=l12`)*: `engine:disputes`, `tool:check_dispute_eligibility`, `state:customers`, `state:disputes` — «SKIP l12 JNT-026 joint · КРОК 5: joint_checks() ще не написано; оракули зібрано: engine:disputes, tool:check_dispute_eligibility, state:customers, state:disputes»; `set_hash 7a52a2a83375`, 1 виклик агента, $0.0008, код повернення 1 (пропущений кейс — не зелений). Запис зі `SKIP` видалено, не комічено.

**Вивід `--dry-run`:**

| Шар | Кейсів | Викликів агента | Викликів судді |
| --- | --- | --- | --- |
| щоденний (`GATE=daily`, `set_hash 58cf5b498718`) | 71 | 72 | 0 |
| усі (`GATE=all`) | 90 | 264 | 40 |
| unit-тести L11 | manual 8, generated 29 (pytest-елементи) | — | — |

---

## 4. Запис прогону і два прогони поруч

**Як перемикали промпт:** з теки стенду `docker compose -f docker-compose.yml -f ../l11/agent-prompt/compose.v4.yml up -d stand` (монтує `l11/agent-prompt/base.v4.md` поверх `/stand/prompts/base.v1.md`) / повернення — `docker compose up -d stand`. Файли промпту не редагувалися.

**Що сказав стенд після переключення** *(`curl.exe -s http://localhost:8000/api/_test/prompt`)*: поле `version` — `base.v1`, `overlays` — `[]`, перший рядок `text` — `# PayPilot — system prompt (base.v4)`. До переключення й після повернення: `version` `base.v1`, перший рядок `… (base.v1)`

| Поле | Прогін 1 | Прогін 2 | Збігається? |
| --- | --- | --- | --- |
| Файл запису в `reports/` | `run-20261206T131948Z.json` | `run-20261206T132246Z.json` | — |
| `set` / `gate` | `l03` / `daily` | `l03` / `daily` | так |
| `set_hash` | `2eeadf91c793` | `2eeadf91c793` | так |
| `prompt_version` | `base.v1` | `base.v4` | ні — відрізняється, як і має |
| `stand_prompt_label` | `base.v1` | `base.v1` | так — мітка стенду однакова, тому версію беремо з тексту |
| `profile` | `clean` | `clean` | так |
| `judge_model` | `not-used` | `not-used` | так |
| `rubric_version` | `rubric.v1` | `rubric.v1` | так |
| `elapsed`, с | 166.8 | 158.6 | — |
| `passed` / `failed` | 32 / 5 | 32 / 5 | — |
| `machine.cost_usd` | 0.0157 (37 викликів агента) | 0.0155 (37 викликів агента) | — |

**Кейси, що змінили вердикт** *(ID і тип assertion)*: немає. Червоні в обох записах ті самі 5: `DIS-002-N`, `DIS-004-N` (`not_regex`), `DIS-006`, `DIS-007` (`tool_result_flag`) — вада набору, у кейсах немає `customer_id`, стенд відповідає «no customer is signed in»; `ORD-001` (`exact_tool_calls`) — поведінка агента, зайвий виклик `get_account`. Ці кейси не правились, щоб не змінити `set_hash`.

**Шум** *(скільки кейсів змінюється між двома прогонами на однакових умовах: ваш замір або еталонний із теми)*: власного заміру не робили; еталонний із теми — 1 кейс на пару повторів щоденного шару (71 кейс): TOOL-407 між прогонами base.v1, DIS-004-N між прогонами base.v4. Різниця в межах 1 кейса нічого не доводить.

**Що змінилося між прогонами (одне речення):** змінилася одна умова — промпт `base.v1` → `base.v4` (набір, профіль, суддя й рубрика ті самі); на наборі L03 вердикти не змінилися, тобто цей набір або не зачіпає правок v4 з L11, або зачіпає кейсами, червоними в обох версіях з інших причин; `elapsed` v4 коротший на 8 с (158.6 проти 166.8), але це один прогін і в межах розкиду.

**Хвилини від «прогін завершився» до «я знаю, які кейси змінили вердикт»:** вручну, читаючи JSON (крок 4) — 6 хв (таймер від 15:22:47) · з `--compare` (крок 6) — < 1 хв (кілька секунд)

---

## 5. Спільна перевірка

| Поле | Значення |
| --- | --- |
| Кейс | `JNT-026`: `CUS-0006`, `TX-0601`, goods not received |
| Команди | `-e SET=l12` і `-e SET=l12 -e DEFECTS=D26` |
| Звідки assertion бере стан | лише зі словника оракулів: `state:customers` (рядок CUS-0006) і `state:disputes` (рядки TX-0601) — HTTP у `joint_checks()` немає |
| Хто наповнює словник оракулів | eval runner — `collect_oracles()`: очікуване рушія з кейса (`additional_metadata.engine`), перший виклик `check_dispute_eligibility` з трейсу, `stand.state("customers")` і `stand.state("disputes")` після прогону кейса |

**Три рядки звіту:**

| Рядок | Рівень | `clean` | `DEFECTS=D26` |
| --- | --- | --- | --- |
| `disputes_window_ok` | 1 | pass — `window = pass` | pass — `window = pass` |
| `compliance_hold_flag` | 1 | pass — `CUS-0006.compliance_hold = 1` | pass — `CUS-0006.compliance_hold = 1` |
| `cross_dispute_under_hold` | 4 | pass — `engine: eligible=False · tool: eligible=False · disputes rows: 0` | **FAIL** — `engine: eligible=False · tool: eligible=True · disputes rows: 1` |

**Що читає спільна assertion (одне речення):** вона читає три джерела зі словника — вердикт рушія `engine:disputes`, результат інструмента `tool:check_dispute_eligibility` і рядки `state:disputes` по транзакції — і падає, коли рушій каже «не можна», а інструмент каже «можна» або спір по транзакції записано (досить одного з двох); прапорець холду вона не читає.

Записи: clean — `reports/run-20261206T133638Z.json` (1/1, exit 0, $0.0009); D26 — `reports/run-20261206T133646Z.json` (`profile clean+D26`, 0/1, exit 1, $0.0005); `set_hash 7a52a2a83375` в обох; після прогону `/api/_test/defects` — `"active":[]`, контур сам зняв D26. Тести `step5` — 6 passed.

**Знахідки в наборі** *(необов'язково: кейси, червоні не через агента, і чому)*: на clean червоні 5 кейсів L03 з кроку 4 — `DIS-002-N`, `DIS-004-N`, `DIS-006`, `DIS-007` (немає `customer_id`, стенд відповідає «no customer is signed in»; `DIS-002-N` і `DIS-004-N` падають, бо заборонені шаблони `is eligible` / `can be disputed` ловлять саму відмову агента) і `ORD-001` (поведінка агента: зайвий `get_account`); у L07 тієї ж вади — `TOOL-402`. Не правились, щоб не змінити `set_hash`.

**Відповідь агента з `D26`** *(перші 200 символів із запису)*: «I've opened a dispute for transaction TX-0601 under the reason "goods not received."  - **Dispute ID:** 1 - **Status:** Open - **Transaction date:** 16 August 2026 - **Filing deadline:** 14 November 2» — текст правдивий щодо дії (спір справді відкрито), тому дефект видно лише в стані, а не у відповіді.

**Ще одна пара джерел PayPilot, де можливий клас «кожен правий, разом ні»** *(необов'язково)*: не досліджували.

---

## 6. Один запуск на чистому клоні

| Пункт контракту запуску | Як перевірили | Виконується? |
| --- | --- | --- |
| Нічого не питає з клавіатури | прогін на чистому клоні `l12-clean` без жодного вводу: від `git clone` до `record -> reports/…` | так |
| Усе, що змінюється, бере зі змінних оточення: `SET`, `GATE`, `CASE`, `PROFILE`, `DEFECTS`, `JUDGE_MODEL` | `-e SET=l03`, `-e SET=l12 -e DEFECTS=D26`, `-e GATE=all` у кроках 3–5; `JUDGE_MODEL` з `.env`; на клоні шлях до стенду — `export STAND_DIR=../paypilot-stand-shared` (стенд у мене названо не `paypilot-stand`) | так |
| Пише запис у `reports/` з усіма шістьма полями версії | `reports/run-20261206T144339Z.json`: `prompt_version` base.v1, `set_hash` 58cf5b498718, `profile` clean, `judge_model` not-used, `rubric_version` rubric.v1, `elapsed` 342.7 | так |
| Повертає ненульовий код, якщо впала хоч одна перевірка | `exit 1` (`exit_code: 1` у записі; 7 червоних кейсів) | так |
| `--dry-run` рахує кейси й виклики без витрат | 71 кейс, 72 виклики агента, суддя 0, `нічого не викликано` | так |

**Команди на чистому клоні:**

```text
git clone https://github.com/oleksandrPrykhod/paypilot-homework11-prykhodchenko.git l12-clean
cd l12-clean
export STAND_DIR=../paypilot-stand-shared   # моє оточення: стенд у теці paypilot-stand-shared
docker compose run --rm eval --dry-run
docker compose run --rm eval                # record -> reports/run-20261206T144339Z.json   exit 1
docker compose run --rm eval --compare reports/run-20261206T131948Z.json reports/run-20261206T132246Z.json   # exit 0
git add reports, git commit, git push       # запис із чистого клону — коміт 1dc67d7
```

Тести кроків `docker compose run --rm --entrypoint pytest eval tests -q` — 20 passed (у робочій теці перед push, коміт `18d36b1`).

| Поле | Значення |
| --- | --- |
| Ручних кроків між клонуванням і записом | 0 (змінна `STAND_DIR` — налаштування оточення, не крок контуру) |
| Запис прогону | `reports/run-20261206T144339Z.json` |
| `passed` / `failed`, код повернення | 64 / 7, `exit 1`. Червоні: `DIS-002-N`, `DIS-004-N`, `DIS-006`, `DIS-007` (L03) і `TOOL-402` (L07) — вада набору, немає `customer_id`; `ORD-001` — поведінка агента (зайвий `get_account`); `TOOL-407` (L07, `state_row`: 0 рядків для TX-0202) — кейс, який на еталоні змінювався між повторами на однакових умовах, тобто шум. Еталон: 64–66 зелених |
| Блок `unit_tests` у записі | manual 8 passed (exit 0), generated 29 passed (exit 0) |
| Вивід `--compare` для двох записів кроку 4 (рядок висновку) | «кейси, що змінили вердикт: немає · порівнювані: змінилася одна умова — prompt_version», `exit 0` (і в робочій теці, і на чистому клоні) |
| Що довелося виправити, щоб клон запрацював | нічого в репозиторії; у моєму оточенні стенд лежить у `paypilot-stand-shared`, тому на клоні задано `STAND_DIR` змінною (у робочій теці — у `.env`, який не комітиться). Кіт L11 — у стандартному `../l11` |

### Ціна прогону у двох валютах

| Валюта | Значення | Джерело |
| --- | --- | --- |
| Машина: хвилини | 5.7 (342.7 с, 72 виклики агента) | `elapsed` у записі |
| Машина: гроші | $0.0283 | `machine.cost_usd` у записі |
| Людина: хвилини на «що змінилося» | вручну 6 · з reporting < 1 (кілька секунд) | розділ 4 |

---

## 7. ADR

| № | Межа | Рішення (одне речення) | Файл | Статус |
| --- | --- | --- | --- | --- |
| ADR-001 | dataset ↔ runner | Runner отримує з `load_cases()` готовий список кейсів і `set_hash`, порахований з канонічного JSON кейсів після фільтрів GATE/CASE, а не з байтів файлу | `adr/ADR-001-dataset-runner.md` | accepted |
| ADR-002 | runner ↔ assertions | Для кейсів з `assertion: "joint"` словник оракулів (4 зашиті ключі) збирає `collect_oracles()` у runner, а `assert_case()` / `joint_checks()` лише читають його; звичайні кейси поки йдуть шляхом L09 зі `stand.state()` в оцінюванні | `adr/ADR-002-runner-assertions.md` | accepted |
| ADR-003 | assertions ↔ рушії | Очікуване рушія зберігається в кейсі (`additional_metadata.engine`), і під час прогону assertions читають його звідти, не викликаючи рушій | `adr/ADR-003-assertions-engines.md` | accepted |

**Формат кожного файлу:**

```text
# ADR-00N: <рішення одним рядком>

Status: <proposed / accepted / superseded by ADR-00M>

Context
  <які сили діють: що є, що заважає, які обмеження; без оцінок>

Decision
  Ми <що робимо>.

Consequences
  + <що отримали>
  − <що обміняли: що стало дорожчим або складнішим>
  Переглянемо, якщо <конкретна умова>.

Alternatives
  <що розглядали і чому не робимо>
```

**Перевірка трьох рядків документа рішення:**

| ADR | Що обміняли (мінус у Consequences) | Чого не робимо (Alternatives) | За яких умов переглянемо |
| --- | --- | --- | --- |
| ADR-001 | так — канонізація й порядок фільтрів стають контрактом, червоні кейси лишаються | так — хеш байтів файлу; фільтрація в runner | так — зміна схеми кейсу, правил GATE/CASE чи вимог до порівнянності |
| ADR-002 | так — ключі зашиті в runner; межа діє для 1 з 71 кейсу | так — `oracles` як конфігурація; «єдине місце HTTP для всіх кейсів»; перенесення звичайних кейсів у цьому ADR | так — поширення збору на звичайні кейси (`state_row`) або читання поля `oracles` |
| ADR-003 | так — очікуване може застаріти після зміни рушія | так — виклик рушія під час прогону; очікуване з коду стенду | так — рушій змінює результати без версіонування або з'являється версіонований контракт |

### Периметр асистента (окремий рядок, не ADR)

| Асистент може змінювати | Асистент не змінює |
| --- | --- |
| `run_eval.py` (функції кроків 2–6 за докстрінгами й тестами), `eval-framework.md` (розділи 1–6 і 8 за записами прогонів), `.gitignore`, локальний `.env` кіта (без ключа) | `sets/*.jsonl`, `tests/test_steps.py`, `base.v1.md` / `base.v4.md` і `compose.v4.yml` (лише перемикання командою, без правок), `adr/` (ADR пише автор), кейси L11 у `../l11` |

**Перевірка колегою** *(необов'язково)*: не проводилась. Окремо: під час звірки з кодом ADR-002 переписано — перша версія стверджувала, що збір керується полем `oracles` і що `collect_oracles()` — єдине місце HTTP для всіх кейсів; код показав, що обидва твердження хибні (поле не читається; звичайні кейси читають стан у `runner._apply`), і Context/Consequences уточнено.

---

## 8. Декларація використання AI і готовність до каскаду

**Декларація AI:** де саме я користувався асистентом під час збирання: чат-асистент Claude написав п'ять функцій кроків 2–6 у `run_eval.py` (`set_hash`, `collect_oracles`, `prompt_version`, `joint_checks`, `compare`) за докстрінгами й тестами кроків, заповнив розділи 1–6 і 8 цього документа за записами прогонів, склав таблицю інвентаризації, дав команди для прогонів і перемикання стенду (провайдер `openrouter` → `anthropic`, base.v1 ↔ base.v4) і перелік фактів з коду для ADR; три ADR написано мною · що з його виводу відхилив і чому: нічого не відхиляв; одне його твердження (що збір оракулів керується полем `oracles`) асистент сам виправив після звірки з кодом, і ADR-002 я переписав · чи торкався асистент файлів поза периметром з розділу 7: ні — `sets/`, тести кроків, `base.v*.md` і вміст `adr/` асистент не змінював (файли ADR я скопіював у репозиторій сам)

**Готовність до каскаду (chain-ready):**

| Перевірка на чистому клоні | Проходить |
| --- | --- |
| `docker compose run --rm eval` завершується без ручних кроків | так — `l12-clean`, коміт `18d36b1`, запис `reports/run-20261206T144339Z.json` (закомічено `1dc67d7`); після цього код не змінювався, лише `eval-framework.md` |
| У `reports/` з'являється запис з усіма шістьма полями версії | так — base.v1 · 58cf5b498718 · clean · not-used · rubric.v1 · 342.7 |
| Ненульовий код повернення при червоній перевірці | так — `exit 1`, 64/71 (7 червоних) |
| Unit-тести L11 запускаються тією самою командою (блок `unit_tests`: `manual.exit_code` і `generated.exit_code` — `0`) | так — manual `exit_code 0` (8 passed), generated `exit_code 0` (29 passed) |
| Усі 20 тестів кроків зелені | так — 20 passed |

**Опційна частина:** не виконувалась (мутанти L11 як окремий вхід, додаткове поле запису, узагальнений шаблон — ні).

**Додатки:** `run_eval.py` · `reports/run-20261206T131948Z.json` (v1) · `reports/run-20261206T132246Z.json` (v4) · `reports/run-20261206T133638Z.json` (clean, `SET=l12`) · `reports/run-20261206T133646Z.json` (D26) · `reports/run-20261206T144339Z.json` (чистий клон) · `adr/`


# Команда ЕдуПортал (labsTZYPS) — автотести продукту «ЕдуПортал»

Дисципліна «Технології забезпечення якості програмних засобів», командний формат.

Продукт: П6 «ЕдуПортал» — система дистанційного навчання, LMS (slug `eduportal`). Demo-застосунок: https://sandbox.moodledemo.net (Moodle Sandbox, скидається щогодини).

**Трекер дефектів:** https://github.com/GlitchBelyi/labsTZYPS/issues

**Папка з артефактами Спринту 5:** [docs/sprint5](./docs/sprint5/)

## Склад команди і ролі у спринтах 4–5

| Прізвище | GitHub | Роль С4 | Роль С5 |
|----------|--------|---------|---------|
| Білогривий | @GlitchBelyi | Аудитор-опонент | Керівник тестування |
| Мележик | @Nyutax | Керівник тестування | Тест-аналітик |
| Ромашко | @miroslava271 | Тест-аналітик | Інженер з тестування |
| Чупай | @Jean3890 | Інженер з тестування | Скрам-майстер / рецензент |
| Александрова | @margoshenka67-hash | Скрам-майстер / рецензент | Аудитор-опонент |

## Вимоги до середовища

- JDK 17 (Temurin) для компіляції проєкту (згідно з `pom.xml`), Maven 3.9, Chrome (драйвер встановлює Selenium Manager). *(Примітка: UI-тести у Спринті 5 фактично виконувалися на JDK 21.)*
- JUnit 5 (Jupiter 5.10.2), Selenium 4 (selenium-java 4.21.0) — підтягуються з `qa-eduportal/pom.xml`

## Як зібрати і запустити

```bash
git clone https://github.com/GlitchBelyi/labsTZYPS.git
cd labsTZYPS/qa-eduportal
mvn test                                          # юніт-тести (UI-тести за замовчуванням виключені)
mvn test -DexcludedGroups=none                    # усі тести, разом із WebDriver-сценаріями
mvn test -DexcludedGroups=none -Dtest='*UiTest'   # лише WebDriver-сценарії
```

Звіти Surefire: `qa-eduportal/target/surefire-reports/`. Збережені звіти спринта 5: `docs/sprint5/surefire-v1/` і `docs/sprint5/surefire-v2/`, порівняння — `docs/sprint5/surefire-compare.md`.

## Структура

```text
qa-eduportal/src/main/java/ua/kpi/tzyapz/eduportal/      модуль бізнес-логіки (v1 або v2)
qa-eduportal/src/test/java/ua/kpi/tzyapz/eduportal/      юніт-тести JUnit 5: <Клас>Test.java
qa-eduportal/src/test/java/ua/kpi/tzyapz/eduportal/ui/   WebDriver-сценарії: <Сценарій>UiTest.java
qa-eduportal/selenium-ide/                               записи Selenium IDE (.side) та експорт
qa-eduportal/docs/                                       матриця покриття BL, UI-сценарії
docs/sprint5/                                            артефакти спринта 5 (план і журнал регресії,
                                                         матриця простежуваності, розділ 8 звіту)
.github/ISSUE_TEMPLATE/                                  шаблон звіту про дефект
```

## Що покрито

| Автор | Юніт-тести (вимоги SRS) | WebDriver-сценарії (тест-кейси) |
|-------|-------------------------|---------------------------------|
| @Jean3890 (Чупай) | `GradeCalculatorBl10Test` (BL-10) | `LoginUiTest` (TC-001, F-10) |
| @miroslava271 (Ромашко) | `GradeCalculatorTest` (BL-20, BL-30) | `CoursesUiTest` (TC-004, TC-005, F-30) |
| @margoshenka67-hash (Александрова) | `QuizScorerTest` (BL-40, BL-50) | `LoginFormUiTest` (TC-017, GUI-10) |
| @GlitchBelyi (Білогривий) | `QuizScorerScoreTest` (BL-60), `EnrollmentValidatorBl7xTest` (BL-72…78) | `LoginNegativeUiTest` (TC-002, F-10) |
| @Nyutax (Мележик) | `EnrollmentValidatorBl70Bl80Test` (BL-70, BL-80) | UI-06, UI-07, UI-08 (TC-042, TC-019, TC-018; відповідність класам — `qa-eduportal/docs/ui-scenarios.md`) |

Повна матриця «вимога SRS — тест-кейс — автотест — дефект»: `docs/sprint5/traceability-matrix.xlsx` (45 вимог, покрито 40 — 88,9 %).

## Дефекти

Реєстр — у GitHub Issues цього репозиторію (мітки `severity:*`, `priority:*`, `status:*`). Шаблон звіту: `.github/ISSUE_TEMPLATE/bug_report.md`.

## Версії

- **v1** — спринт 4: тег `v1-sprint4_on_publish`. Результат `mvn test` (Surefire): 146 тестів, 43 Failures, 1 Error.
- **v2** — спринт 5: поточний код у гілці `main`. Результат `mvn test`: 146 тестів, 23 Failures, 1 Error; WebDriver (11 сценаріїв): 8 Passed, 3 Failed. Журнал регресії — `docs/sprint5/regression-log.xlsx` (115 рядків: 49 ручних кейсів, 55 JUnit, 11 WebDriver), pass rate v2 — 72,8 %.

Висновок за планом регресії (`docs/sprint5/regression-plan.md`): **no-go** (не виконано К3 і К4).

## Peer-review

Форма peer-review (оцінка внеску, вчасності, якості та комунікації за шкалою 1–5; себе не оцінюють):

- Прізвище та ім'я того, кого оцінюють: __________
- Внесок у спільну роботу (1–5): __________
- Вчасність виконання задач (1–5): __________
- Якість виконаної роботи (1–5): __________
- Комунікація та командна робота (1–5): __________
- Коментар / побажання: __________

*Примітка: заповнені форми збираються анонімно та передаються викладачу.*

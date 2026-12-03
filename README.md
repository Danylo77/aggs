# Адаптивний геопросторовий спрощувач (Adaptive Geospatial Simplifier)

Scala/JTS-бібліотека для спрощення геопросторових геометрій у форматі WKT із локально змінним допуском, який залежить від складності кожної ділянки лінії чи контуру.

## Автор

- **ПІБ:** Теплий Д. І.
- **Група:** ФЕІм-24 (спеціальність 122 «Комп’ютерні науки»)
- **Керівник:** Соколовський Б. С., доцент кафедри радіоелектронних і комп’ютерних систем
- **Дата виконання:** 2026 р.

## Загальна інформація

- **Тип проєкту:** програмна бібліотека (JAR) із консольним модулем порівняння алгоритмів
- **Мова програмування:** Scala 2.13.12 (JVM, JDK 11+); допоміжні скрипти — Python
- **Фреймворки / бібліотеки:**
  - JTS Topology Suite 1.19.0
  - JUnit 4.13.2
  - Maven (scala-maven-plugin 4.8.1, Surefire 3.2.5, exec-maven-plugin 3.1.0)
  - Python: OSMnx, Shapely, Matplotlib
- **Репозиторій:** https://github.com/Danylo77/aggs

## Опис функціоналу

- Приймання геометрії у форматі WKT та бажаного відсотка скорочення кількості вершин, повернення спрощеної геометрії у форматі WKT.
- Підтримка типів `LINESTRING`, `MULTILINESTRING`, `POLYGON`, `MULTIPOLYGON`, зокрема полігонів з отворами.
- Локальне оцінювання складності кожної вершини:
  - кут повороту;
  - відхилення від хорди;
  - щільність вершин;
  - фрактальна розмірність (box-counting).
- Змінний допуск спрощення: множник від 0,25 до 4 залежно від складності ділянки, спрощення за глобальним ранжуванням значущості вершин.
- Перевірка валідності й структури результату (тип, компоненти, отвори, кінцеві точки, замкненість кілець), повторні спроби та безпечне повернення вхідної геометрії.
- Діагностичний звіт `simplifyWithReport`: кількість вершин, досягнуте скорочення, поріг, кількість спроб, ознака fallback.
- Модуль порівняння зі стандартним алгоритмом Дугласа–Пекера з JTS: підбір допуску, метрики якості, CSV-файли та консольний звіт.
- Скрипт візуалізації результатів порівняння.

## Опис основних класів / файлів

| Клас / файл | Призначення |
|---|---|
| `AdaptiveSimplifier.scala` | Публічний API: `simplify` (WKT → WKT) і `simplifyWithReport`; перевірка параметрів |
| `AdaptiveConfig.scala` | Параметри за замовчуванням: вікна, ваги ознак, пороги, кількість спроб |
| `WktIO.scala` | Читання та запис WKT засобами JTS (двовимірний вивід) |
| `GeometryParts.scala` | Розкладання геометрії на лінії, оболонки й отвори та її відновлення |
| `ComplexityAnalyzer.scala` | Локальні ознаки складності вершин та їх зведення до оцінки від 0 до 1 |
| `BoxCounting.scala` | Оцінювання локальної фрактальної розмірності методом підрахунку комірок |
| `ToleranceModel.scala` | Перетворення складності на згладжене поле множників допуску |
| `VariableToleranceDP.scala` | Алгоритм Дугласа–Пекера з індивідуальним допуском для кожної вершини |
| `AdaptiveEngine.scala` | Ранжування вершин, вибір порога за відсотком, повторні спроби, fallback |
| `GeometryValidator.scala` | Перевірка валідності та збереження структури геометрії |
| `model/` | Винятки (`Exceptions.scala`), звіт (`SimplificationReport.scala`), результат аналізу складності (`PartComplexity.scala`) |
| `benchmark/SimplificationBenchmark.scala` | Порівняння адаптивного методу та JTS DouglasPeuckerSimplifier для однієї геометрії |
| `benchmark/DouglasPeuckerMatcher.scala` | Підбір допуску стандартного алгоритму під фактичне скорочення адаптивного методу |
| `benchmark/GeometryMetricsCalculator.scala` | Обчислення метрик: Гаусдорф, середнє відхилення, довжина, площа, симетрична різниця |
| `benchmark/BatchBenchmarkRunner.scala`, `BenchmarkCsv.scala` | Пакетний запуск за файлом WKT та запис CSV |
| `benchmark/BenchmarkCli.scala` | Консольний інтерфейс: режими `single` і `batch` |
| `benchmark/ComparisonReportFormatter.scala` | Табличний консольний звіт порівняння |
| `src/test/scala/...` | JUnit-тести: публічний контракт, структура геометрій, інваріанти алгоритму, повторні спроби, модуль порівняння |
| `run.py` | Завантаження геометрій з OpenStreetMap та запис у `wkt_examples.txt` |
| `select_best_examples.py` | Відбір показових прикладів із CSV-результатів порівняння |
| `visualize_benchmark.py` | Візуалізація оригіналу та результатів обох алгоритмів |
| `wkt_examples.txt`, `benchmark_examples.wkt` | Набір із 61 геометрії OSM та невеликий приклад із двох геометрій |

## Як запустити проєкт «з нуля»

### 1. Встановлення інструментів

Необхідно встановити:

- JDK 11 або новішу версію (перевірка: `java -version`);
- Apache Maven 3.6 або новіший (перевірка: `mvn -version`);
- Git;
- Python 3 — лише для допоміжних скриптів (завантаження даних і візуалізація).

### 2. Клонування репозиторію

```bash
git clone https://github.com/Danylo77/aggs.git
cd aggs
```

### 3. Встановлення залежностей і збирання

Залежності Scala та JTS завантажуються автоматично під час збирання проєкту.

```bash
mvn clean package
```

Для допоміжних скриптів Python додатково потрібні бібліотеки:

```bash
python -m pip install osmnx shapely matplotlib
```

### 4. Конфігурація

Файли `.env` та зовнішні сервіси не потрібні.

Параметри алгоритму зберігаються у класі `AdaptiveConfig`:

- вікна аналізу;
- ваги ознак: 0,35 / 0,30 / 0,25 / 0,10;
- мінімальний R² = 0,8;
- максимум 8 спроб.

Параметри порівняння задає `BenchmarkConfig`:

- до 30 ітерацій пошуку допуску;
- допустима різниця скорочень — 2 в. п.

### 5. Запуск

**Автоматизовані тести:**

```bash
mvn test
```

**Порівняння на одній геометрії (PowerShell):**

```powershell
mvn -q exec:java "-Dexec.mainClass=com.adaptive.simplifier.benchmark.BenchmarkCli" `
  "-Dexec.args=single 40 LINESTRING (0 0, 1 0.2, 2 0, 3 1, 4 0.5, 5 0)"
```

**Пакетне порівняння:**

```powershell
mvn -q exec:java "-Dexec.mainClass=com.adaptive.simplifier.benchmark.BenchmarkCli" `
  "-Dexec.args=batch benchmark_examples.wkt benchmark-example-results 40"
```

## API приклади

### Спрощення геометрії

```scala
AdaptiveSimplifier.simplify(
  wkt: String,
  targetReductionPercent: Double
): String
```

Приклад використання:

```scala
import com.adaptive.simplifier.AdaptiveSimplifier

val simplifiedWkt: String = AdaptiveSimplifier.simplify(
  wkt = "LINESTRING (0 0, 1 0.2, 2 0, 3 1, 4 0.5, 5 0)",
  targetReductionPercent = 40.0
)
```

**Результат:**

```text
LINESTRING (0 0, 2 0, 3 1, 5 0)
```

З 6 вершин залишилось 4, тобто фактичне скорочення становить 33,33 %: цільовий відсоток є орієнтиром, а не гарантією.

### Діагностичний звіт

Метод:

```scala
AdaptiveSimplifier.simplifyWithReport(
  wkt,
  percent
): SimplificationReport
```

Повертає той самий WKT і додаткову інформацію:

- `wkt`;
- `originalVertexCount`, `resultVertexCount`;
- `targetReductionPercent`, `achievedReductionPercent`;
- `threshold`, `attempts`, `fallbackToOriginal`;
- `fractalCoverage` — частка вершин із надійною фрактальною оцінкою;
- `rejectedCandidates` — причини відхилення кандидатів.

### Контракт поведінки

| Вхідні дані | Поведінка |
|---|---|
| `LINESTRING`, `MULTILINESTRING`, `POLYGON`, `MULTIPOLYGON` | Геометрія спрощується |
| `POINT`, `MULTIPOINT`, `GEOMETRYCOLLECTION`, `LINEARRING` | `UnsupportedGeometryTypeException` |
| `null`, порожній рядок, некоректний WKT | `InvalidWktException` |
| Невалідна за JTS геометрія (наприклад, самоперетин), нескінченні координати | `InvalidGeometryException`; автоматичне виправлення не виконується |
| Відсоток NaN, нескінченний або поза діапазоном [0; 100] | `InvalidReductionPercentException` |
| Порожня геометрія | Повертається порожній WKT |
| Відсоток 0 | Геометрія повертається без змін |
| Жоден кандидат не пройшов перевірку | Повертається вхідна геометрія (fallback) |

## Порівняння зі стандартним алгоритмом

```scala
import com.adaptive.simplifier.benchmark.{
  BenchmarkConfig,
  SimplificationBenchmark
}

val report = SimplificationBenchmark.compare(
  "LINESTRING (0 0, 1 0.2, 2 0, 3 1, 4 0.5, 5 0)",
  targetReductionPercent = 40.0,
  config = BenchmarkConfig()
)
```

Режим `batch` формує файли:

- `algorithm_metrics.csv` — метрики для кожного алгоритму;
- `paired_comparisons.csv` — попарні порівняння;
- `geometries.csv` — вхідні та вихідні геометрії.

Для `benchmark_examples.wkt` на рівні 40 % результати такі:

**record-00001:**

```text
LINESTRING (0 0, 2 0, 3 1, 5 0)
```

**record-00002:**

```text
POLYGON ((-1 4, 0 0, 8 0, 9 3, 4 9, -1 4), (2 2, 2 4, 4 4, 2 2))
```

Для другого запису наведено результат адаптивного методу (отвір спрощено до трикутника, вершини оболонки збережено).

Стандартний алгоритм Дугласа–Пекера на тому самому рівні дає:

```text
POLYGON ((0 0, 8 0, 8 8, 0 8, 0 0), (2 2, 2 4, 4 4, 4 2, 2 2))
```

## Інструкція для користувача

1. **Підключення бібліотеки.** Виконати `mvn clean package` і додати отриманий JAR до залежностей свого проєкту (або виконати `mvn install` для використання з локального репозиторію Maven).
2. **Виклик спрощення.** Передати геометрію у форматі WKT та бажаний відсоток скорочення від 0 до 100 методом `AdaptiveSimplifier.simplify`; результатом є рядок WKT.
3. **Перевірка результату.** За потреби викликати `simplifyWithReport` і переглянути фактичне скорочення, кількість спроб та ознаку `fallbackToOriginal`.
4. **Обробка помилок.** Усі винятки успадковують `SimplificationInputException` (підклас `IllegalArgumentException`) і містять опис причини.
5. **Порівняння з алгоритмом Дугласа–Пекера.** Запустити режим `single` для однієї геометрії або `batch` для файлу з геометріями (по одній у рядку); вказати відсотки скорочення через кому, наприклад `10,25,40,50,70,90`.
6. **Візуалізація.** Для рядка з `geometries.csv` побудувати рисунок командою нижче; без параметра `--output` відкривається інтерактивне вікно.

```bash
python visualize_benchmark.py benchmark-results/geometries.csv \
  --input-id record-00001-5e7a8ad36a2c --target 40 --output comparison.png
```

Скрипт за замовчуванням не приймає записи з неузгодженим скороченням або fallback; для діагностики можна додати параметр `--allow-unmatched`.

Усі відстані обчислюються на площині в одиницях вхідних координат: перетворення систем координат і геодезичні обчислення не виконуються.

### Фрагмент консольного звіту режиму single (скорочено)

```text
Target reduction: 40.00%
Reduction matched: true
Metric                      Adaptive     Douglas-Peucker
Original vertices                  6                   6
Output vertices                    4                   4
Actual reduction (%)         33.3333%            33.3333%
Hausdorff distance           0.200000            0.200000
Mean geometric deviation     0.033118            0.033118
Output valid                     true                true
Adaptive fallback               false                 N/A
```

## Приклади / скриншоти

*Тут можна розмістити скриншоти роботи програми та результати візуального порівняння геометрій.*

## Проблеми і рішення

| Проблема | Рішення |
|---|---|
| `UnsupportedGeometryTypeException` | Передати геометрію підтримуваного типу; точки й колекції геометрій не спрощуються |
| `InvalidWktException` | Перевірити синтаксис WKT і замкненість кілець (перша й остання координата кільця збігаються) |
| `InvalidGeometryException` | Виправити вхідну геометрію самостійно (наприклад, усунути самоперетин); автоматичне виправлення не виконується |
| `InvalidReductionPercentException` | Передати скінченне значення від 0 до 100 |
| Фактичне скорочення відрізняється від заданого | Це очікувана поведінка: враховуються обов’язкові опорні вершини, групи вершин однакової значущості та перевірки валідності; точні значення доступні в `simplifyWithReport` |
| Повернено вхідну геометрію (`fallbackToOriginal = true`) | Зменшити цільовий відсоток або перевірити причини у полі `rejectedCandidates` |
| Помилка збирання `mvn` | Перевірити версії JDK (11+) та Maven (3.6+) і доступ до центрального репозиторію |
| `exec:java` не знаходить клас `BenchmarkCli` | Спочатку виконати `mvn clean package` або `mvn compile`; у PowerShell брати аргументи `-D…` у лапки |
| `ModuleNotFoundError` у скриптах Python | Встановити залежності: `python -m pip install osmnx shapely matplotlib` |
| Скрипт візуалізації відхиляє запис | Обрати запис із `matched = true` або додати `--allow-unmatched` для діагностики |

## Використані джерела / література

1. LocationTech. [JTS Topology Suite Documentation](https://locationtech.github.io/jts/).
2. Open Geospatial Consortium. [Simple Feature Access — Part 1: Common Architecture](https://www.ogc.org/standard/sfa/).
3. Douglas D. H., Peucker T. K. *Algorithms for the Reduction of the Number of Points Required to Represent a Digitized Line or its Caricature.* Cartographica, 1973. [DOI: 10.3138/FM57-6770-U75U-7727](https://doi.org/10.3138/FM57-6770-U75U-7727).
4. Scala Center. [Scala Documentation](https://docs.scala-lang.org/).
5. Apache Maven. [Maven Documentation](https://maven.apache.org/guides/).
6. [OpenStreetMap Wiki](https://wiki.openstreetmap.org/).

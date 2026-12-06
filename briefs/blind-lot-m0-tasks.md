# «Сліпий лот»: задачі віхи M0 (контент-тул і баланс)

- **Дата:** 2026-12-06
- **Основний документ:** `briefs/blind-lot.md`. Агенте, прочитай його повністю перед першою задачею.
- **Мета M0:** перевірити, що генератор валіз, оцінювач і економіка дають цікаві рішення, ще до появи будь-якого UI.

## Ключове рішення: M0 будується без Unity

Уся логіка M0 — чистий C# у `Assets/BlindLot/Core/`. Ці самі файли компілюються двічі:

1. Unity бачить їх через asmdef `BlindLot.Core` з `noEngineReferences: true`.
2. Звичайний `dotnet` компілює їх як бібліотеку `netstandard2.1`, з тестами на NUnit і CLI-утилітою.

Через це M0 тестується й балансується командою `dotnet test` / `dotnet run`, без ліцензії Unity і без відкритого редактора. Unity потрібна лише для T0, щоб створити проєкт, і з M1.

**Обмеження мови (сумісність з Unity 6):**
- C# 9, без `record` і без `init`-сеттерів.
- API лише з `netstandard2.1`.
- JSON тільки через Newtonsoft.Json (у Unity це пакет `com.unity.nuget.newtonsoft-json`, у dotnet — NuGet `Newtonsoft.Json` 13.x).
- Жодного `UnityEngine.*` у Core.

## Як працювати

- Задачі виконуються **строго по порядку**, кожна закінчується окремим комітом `M0-Tn: <що зроблено>`.
- Після кожної задачі `dotnet test` має бути зеленим.
- Неописані рішення записуй у `docs/DECISIONS.md` (дата, що, чому).
- Числа балансу живуть лише в `Data/balance.json`, а не в коді.

---

## T0. Каркас проєкту (S)

**Зробити:**
- Unity 6.3 LTS, шаблон Universal 2D. Пакети: Input System, Test Framework, `com.unity.nuget.newtonsoft-json`.
- Структура тек:
  ```
  Assets/BlindLot/Core/            (asmdef BlindLot.Core, noEngineReferences: true)
  Assets/BlindLot/Data/            (items.json, balance.json)
  Assets/BlindLot/Tests/EditMode/  (asmdef BlindLot.Core.Tests, тільки Editor)
  dotnet/BlindLot.Core/            (csproj netstandard2.1: <Compile Include="../../Assets/BlindLot/Core/**/*.cs" />)
  dotnet/BlindLot.Core.Tests/      (csproj net8.0, NUnit, посилання на BlindLot.Core)
  dotnet/BlindLot.Cli/             (csproj net8.0, console, посилання на BlindLot.Core)
  docs/DECISIONS.md
  Reports/                         (вихід CLI, у .gitignore тільки Reports/previews/)
  ```
- `.gitignore` для Unity (Library/, Temp/, Obj/, Build/, Logs/, UserSettings/) і для dotnet (bin/, obj/).

**Прийнято, коли:**
- `dotnet build dotnet/BlindLot.Cli` і `dotnet test dotnet/BlindLot.Core.Tests` проходять (є 1 тест-заглушка).
- Unity відкриває проєкт без помилок у консолі.

---

## T1. Детермінований RNG і базові типи (S)

**Зробити** в `Core/`:
```csharp
namespace BlindLot.Core
{
    public enum MaterialType { Organic, Plastic, Glass, Mixed, Metal }
    public enum Rarity { Common, Uncommon, Rare, Legendary }
    public enum Category { Electronics, Music, Fashion, Jewelry, Collectibles, Home, Junk }
    public enum SuitcaseType { Cabin, Medium, Large }
    [System.Flags] public enum ScannerTools { None = 0, Color = 1, Scale = 2, SideView = 4 }

    public struct Rng   // PCG32 або xorshift128+; НЕ System.Random
    {
        public Rng(ulong seed);
        public uint NextUInt();
        public float NextFloat();                 // [0,1)
        public float Range(float min, float max); // [min,max)
        public int Range(int minIncl, int maxExcl);
        public float LogUniform(float min, float max);
        public T Weighted<T>(System.Collections.Generic.IReadOnlyList<T> items, System.Func<T, float> weight);
        public static ulong Derive(ulong seed, params int[] keys); // seed кампанії → seed дня/лота
    }
}
```

**Тести:**
- Однаковий seed дає однакові перші 1 000 значень, різні seed — різні.
- `Range` не виходить за межі (100k викликів).
- `Weighted` на вагах 60/28/10/2 дає частки в межах ±1 п.п. на 100k вибірок.
- `Derive` стабільний: значення зафіксовані в тесті як golden-значення.

---

## T2. Каталог предметів і конфіг балансу (S)

**Зробити:**
- Клас `ItemDef` з полями з розділу 5.1 брифу.
- `ItemCatalog.FromJson(string)` з методами `Get(id)`, `Group(groupId)`, `NonFiller`, `Filler`.
- Клас `BalanceConfig` з усіма числами з розділів 3 і 5 брифу і методом `BalanceConfig.FromJson(string)`:
  - стартова готівка, оренда, ціни апгрейдів, пороги медалей;
  - ймовірності типів валіз (дні 1 і 7), розміри сіток, кількість предметів, ваги рідкісності та добовий приріст;
  - густини матеріалів (стартові: Organic 1.0, Plastic 1.2, Glass 2.5, Mixed 2.0, Metal 4.0);
  - параметри NPC, магазину й ломбарду, кількість вибірок Monte Carlo (200), допуск ваги (±5%).
- `Data/items.json`: 12 груп + філер з таблиці 5.1 брифу. Footprint і depth обираєш сам, але кожен предмет має влазити у Cabin 8×6×2.
- `Data/balance.json` зі стартовими числами брифу.

**Тести:**
- Каталог завантажується, `id` унікальні.
- Кожна нефілерна група має 2–3 варіанти з **однаковим footprint** і **різним** матеріалом або вагою.
- Усі предмети влазять у Cabin.
- `balance.json` повністю десеріалізується: усі поля ненульові.

---

## T3. Генератор і пакувальник валіз (M)

**Зробити:**
```csharp
public sealed class Placement { public string ItemId; public int X, Y, Z; public bool Rotated; public int Value; }
public sealed class Lot
{
    public ulong Seed; public int Day; public SuitcaseType Type;
    public System.Collections.Generic.List<Placement> Placements;
    public int TrueValue;        // Σ Placement.Value
    public float TotalWeightKg;  // Σ ваг
    public string ToJson();      // канонічний JSON (стабільний порядок полів)
    public string Hash();        // SHA256(ToJson()) hex
}
public static class LotGenerator
{
    public static Lot Generate(ItemCatalog cat, BalanceConfig cfg, ulong seed, int day, SuitcaseType? forcedType = null);
}
```
- Логіка генерації — розділ 5.2 брифу:
  - тип валізи за днем (лінійна інтерполяція між днями 1 і 7);
  - 1–3 цінні предмети з вагами рідкісності та добовим приростом;
  - пакування: першими найбільші за об'ємом, поворот 0°/90°, first-fit, до 200 випадкових спроб на предмет;
  - філер, доки об'єм не заповниться на 55–75%.
- `Placement.Value = round(baseValue × (1 + U(−variance, +variance)))`.

**Тести** (1 000 лотів на кожен день 1–7):
- Немає перетинів, усе в межах сітки.
- Кількість предметів відповідає типу валізи, цінних предметів 1–3, заповненість 55–75%.
- Детермінізм: `Generate(seed)` двічі дає однаковий `Hash()`.
- Golden-тест: хеш 3 конкретних seed зафіксований.

---

## T4. Видимість (модель рентгену) (M)

**Зробити** `Visibility`:
- **Проєкція згори** (вздовж осі Z) і **збоку** (вздовж осі Y).
- Для кожної клітинки проєкції — список предметів, що на неї потрапляють. Предмет у клітинці **затулений**, якщо там є інший предмет зі строго більшою `density = materialDensity × depth`.
- `TopVisibleFraction(lot, i)` і `SideVisibleFraction(lot, i)` = незатулені клітинки предмета / усі його клітинки.
- `IsHidden(lot, i, tools)`: `TopVisibleFraction < 0.2`, а також `SideView` не куплено або `SideVisibleFraction < 0.2`.

**Тести** на 4 вручну складених лотах:
- Один предмет: 1.0.
- Метал над органікою: органіка < 0.2.
- Однакові густини: обидва 1.0.
- Предмет схований згори, але видимий збоку.

---

## T5. Estimator (M)

**Зробити** `Estimator.Estimate(lot, cat, cfg, tools) → float` за розділом 5.3 брифу.

**Важливо:** оцінювач бачить лише те, що бачив би гравець. Він не має права читати `ItemId` чи `Value` предмета, тільки:
- групу силуету видимих предметів;
- матеріал, якщо куплено `Color`;
- загальну вагу ±2% (детермінований шум від seed лота), якщо куплено `Scale`;
- які предмети приховані (з `Visibility` з урахуванням `SideView`).

Зроби це структурно: окремий клас `Observation`, який будується з `Lot` і `tools` і нічого зайвого не містить. Estimator приймає лише `Observation`.

**Monte Carlo:**
- 200 вибірок, seed = `Rng.Derive(lot.Seed, (int)tools)`.
- Схованим предметам — 0 (це «сюрприз»).
- З `Scale` приймаються лише вибірки, де |вага − виміряна| ≤ 5%. Якщо прийнято менше 20, повертається апріорна оцінка.

**Тести:**
- `Observation` не містить id/value (перевірка через reflection: немає полів з такими назвами).
- Детермінізм.
- На лоті з однією групою «Trumpet» з `Color` оцінка точно відповідає матеріалу.
- На 1 000 лотах середня похибка (MAPE) з `Color` < MAPE без `Color`.

---

## T6. Валідатор і контент-звіт (M)

**Зробити:**
- `Validator.CheckLot(...)`: перевірки 1–3 з розділу 5.4 брифу, повертає список порушень.
- `Validator.CheckAggregate(cat, cfg, lotsPerDay = 1000, seed)` → `ContentReport`:
  - MAPE за рівнями Base → +Color → +Scale → +SideView, для кожного дня;
  - медіана `TrueValue` за днями;
  - частки джекпотів і пустих лотів;
  - частка лотів зі схованим «сюрпризом»;
  - кожна ціль з позначкою ✅ або ❌.
- CLI: `dotnet run --project dotnet/BlindLot.Cli -- content --lots 1000 --seed 1 --out Reports/` → `Reports/content.md` + `Reports/content.csv`.
- CLI: `... -- preview --count 20 --seed 1 --out Reports/previews/` → 20 PNG ч/б проєкції згори.
  - Кожна клітинка 16×16 px, яскравість `exp(−k·Σdensity)`.
  - Свій мінімальний PNG-енкодер на `System.IO.Compression`, без сторонніх бібліотек.
  - У назві файла seed, у супровідному `index.md` — TrueValue і Estimate(Base).

**Прийнято, коли:**
- `CheckLot` дає 0 порушень на 7 000 лотах.
- `content.md` згенерований. Якщо там є ❌, це нормально до T9.
- PNG відкриваються, щільні предмети на них темніші.

---

## T7. Аукціон і NPC (S)

**Зробити:**
```csharp
public interface IBidder { string Name { get; } int GetMaxBid(Lot lot, Observation baseObs, ref Rng rng); }
public static class Auction
{
    public static int Step(int price); // 5 / 10 / 25 / 50 за порогами 100 / 500 / 2000
    public static AuctionResult ResolveDiscrete(Lot lot, System.Collections.Generic.IReadOnlyList<IBidder> npcs,
                                                int playerMaxBid, ref Rng rng);
    // Переможець — найбільший MaxBid (≥ стартова ціна $10).
    // Ціна = min(MaxBid переможця, другий MaxBid + Step(другий MaxBid)), не менше $10.
    // Нічия → перемагає той, хто перший у списку; гравець завжди останній.
    // Ніхто не досяг $10 → NO SALE.
}
```
- Rita, Bob і Viktor за таблицею розділу 3.2 брифу. Rita й Viktor мають доступ до `lot` (ціна знання), Bob — лише до `Observation` рівня Base.

**Тести:**
- Межі `Step`.
- Детермінізм.
- Гравець із `MaxBid = 0` ніколи не виграє.
- Гравець із `MaxBid = ∞` виграє завжди й платить ≤ другий MaxBid + крок.
- Viktor бере участь у 50 ± 2% лотів (10k лотів).

---

## T8. Кампанія, крамниця й боти (L)

**Зробити:**
- `CampaignState`: day, cash, inventory (місткість 20/30), tools, storageUpgrade, лог подій.
- `ShopModel.SimulateDay(...)`: покупці приходять через `U(4,7)` с протягом 60 с.
  - Категорія 70% з інвентаря / 30% будь-яка.
  - Бюджет `LogUniform(50, 1500)`.
  - `CustomerMax = value × U(0.9, 1.3)`.
  - `Offer = min(value × U(0.7, 1.15), CustomerMax)`.
  - Дія політики: Accept / Counter (`×1.2`, успіх якщо ≤ CustomerMax) / Decline.
- `Campaign.Run(policy, seed)` проходить 7 днів:
  - 5 лотів на день, seed кожного = `Derive(seed, day, lotIndex)`;
  - торги, крамниця, оренда;
  - автопродаж ломбарду за 50% при нестачі грошей, банкрутство;
  - покупка апгрейдів увечері;
  - у кінці NetWorth і медаль.
- `IPlayerPolicy`: `MaxBid(Observation obs, CampaignState s)`, `OnOffer(...)`, `BuyUpgrades(...)`.
  - **Боти бачать лише `Observation`.** `Lot` у політики не передається взагалі, щоб вони не могли «підглянути» вміст.
- Боти `RandomBot`, `NaiveBot`, `SmartBot`, `SmartBotNoUpgrades` за таблицею 5.5 брифу.

**Тести:**
- Оренда списується щодня.
- Банкрутство спрацьовує, коли грошей бракує навіть після автопродажу.
- Інвентар не переповнюється.
- Пороги медалей.
- Детермінізм усієї кампанії (golden-хеш логу подій для seed 42).

---

## T9. Симуляція балансу і тюнінг (M)

**Зробити:**
- CLI: `... -- balance --campaigns 10000 --seed 1 --out Reports/`.
  - Запускає 4 боти по 10 000 кампаній, паралельно через `Parallel.For` з детермінованими seed.
  - Вихід: `Reports/balance.md` (таблиця цілей 5.5 з ✅/❌, розподіли NetWorth, банкрутства за днями) + `Reports/balance.csv`.
- Ціль за часом: усе разом (content + balance) виконується < 5 хв на звичайному ноутбуці.
- **Тюнінг:** змінюй **тільки** `items.json` і `balance.json`, доки всі цілі з 5.4 і 5.5 брифу не стануть ✅. Кожну ітерацію записуй у `docs/DECISIONS.md`: що змінено → що покращилось.
  - **Стоп-правило:** якщо після 15 ітерацій якась ціль досі ❌, зупинись. Опиши в `docs/MILESTONE-M0.md`, яка ціль конфліктує з якою і що пропонуєш. Цілі — дизайн-оцінки, а не закон, і рішення ухвалює людина.

---

## T10. Розширення каталогу до 25–30 груп (M, можна паралельно з M1)

- Додати групи до 60–80 предметів. Кожна група — правдоподібні «двійники», що відрізняються матеріалом або вагою. Без зброї й 18+.
- Перезапустити content + balance; усе має лишитися ✅ (за потреби — повторний тюнінг за правилами T9).
- Для кожного предмета записати `spriteId` і промпт для AI-генерації в `Data/art-prompts.csv` (стиль за розділом 9 брифу). Сам арт генерує людина.

---

## Definition of Done для M0

- [ ] `dotnet test` зелений, 0 порушень `CheckLot` на 7 000 лотах.
- [ ] `Reports/content.md` і `Reports/balance.md`: усі цілі ✅ **або** `docs/MILESTONE-M0.md` пояснює кожен ❌ і пропонує рішення.
- [ ] 20 PNG-превʼю в `Reports/previews/`. Людина переглядає їх і відповідає на питання: «чи можна по силуету здогадатися, що всередині, і чи хочеться вгадувати?».
- [ ] `docs/MILESTONE-M0.md`: що зроблено, як запустити (3 команди), які числа змінено під час тюнінгу.
- [ ] Unity відкриває проєкт, EditMode-тести в Unity Test Runner теж зелені (той самий код Core).

## Промпт для coding-агента (скопіювати як є)

> Ти будуєш віху M0 гри «Blind Lot». Прочитай `docs/brief.md` (повний бриф) і `docs/m0-tasks.md` (цей список задач). Виконуй задачі T0→T9 строго по порядку, одна задача — один коміт `M0-Tn: …`. Після кожної задачі запускай `dotnet test dotnet/BlindLot.Core.Tests` і не переходь далі, поки він не зелений. Не додавай нічого з розділу «Чого НЕ робимо» брифу і нічого понад описане. Неописані рішення записуй у `docs/DECISIONS.md`. Після T6 і після T9 зупинись і покажи мені `Reports/content.md` / `Reports/balance.md` та 5 PNG з `Reports/previews/`.

**Перед стартом:** створи для гри окремий приватний репозиторій (наприклад, `blind-lot`) і поклади туди `briefs/blind-lot.md` як `docs/brief.md`, а цей файл — як `docs/m0-tasks.md`.

# ExchangeRateRepository Refactoring

## Business Requirements

1. **Must be able to update/overwrite existing rates** - For corrections when sources publish updated data
2. **Should fetch a full month of rates at once** - To minimize API calls
3. **Transactions are processed serially** - One at a time, no concurrent access
4. **Keep it simple** - Simplicity over complexity

---

## Problems Identified

### 1. Cannot Update Rates (Critical)

**Location:** `ExchangeRateRepository.cs:368-377`

**Problem:** The `AddRateToDictionaries` method threw an exception when a new rate differed from an existing rate for the same date/currency/source/frequency combination:

```csharp
if (decimal.Round(newRate, ...) != decimal.Round(savedRate, ...))
{
    _logger.LogError("Saved exchange rate differs from new value...");
    throw new ExchangeRateException($"_fxRatesByCurrency already contains rate...");
}
```

**Impact:** Rate corrections were impossible. If a central bank published a corrected rate, the system would crash instead of updating.

### 2. Data Store Ignored Duplicates

**Location:** `Program.cs:115-132` (InMemoryExchangeRateDataStore)

**Problem:** The data store only added new rates and silently ignored updates:

```csharp
if (existingRate == null)
{
    _exchangeRates.Add(rate);
}
// No else clause - updates were ignored
```

**Impact:** Even if the repository allowed updates, they wouldn't persist to storage.

### 3. Deeply Nested Dictionary Structure

**Location:** `ExchangeRateRepository.cs:22`

**Problem:** A 3-level nested dictionary made the code complex and hard to reason about:

```csharp
Dictionary<(ExchangeRateSources, ExchangeRateFrequencies),
    Dictionary<CurrencyTypes,
        Dictionary<DateTime, decimal>>> _fxRatesBySourceFrequencyAndCurrency;
```

**Impact:** Cognitive overhead when reading/maintaining the code. Required verbose access patterns.

### 4. Frequency Code Duplication

**Locations:**
- `ExchangeRateRepository.cs:144-155` (UpdateRates public)
- `ExchangeRateRepository.cs:187-210` (EnsureMinimumDateRange)
- `ExchangeRateRepository.cs:265-289` (UpdateRates private)

**Problem:** Repeated if/switch statements checking provider interfaces for each frequency type:

```csharp
if (provider is IDailyExchangeRateProvider dailyProvider)
    rates.AddRange(dailyProvider.GetDailyFxRates());
if (provider is IMonthlyExchangeRateProvider monthlyProvider)
    rates.AddRange(monthlyProvider.GetMonthlyFxRates());
// ... repeated for Weekly, BiWeekly
```

**Impact:** DRY violation. Adding a new frequency would require changes in multiple places.

---

## Solutions Implemented

### 1. Enable Rate Updates in Cache

**File:** `ExchangeRateRepository.cs`

Changed `AddRateToDictionaries` to log and update instead of throwing:

```csharp
if (_rateCache.TryGetValue(key, out var savedRate))
{
    if (decimal.Round(newRate, ...) != decimal.Round(savedRate, ...))
    {
        _logger?.LogInformation(
            "Updating rate for {currency} on {date:yyyy-MM-dd}: {oldRate} -> {newRate}...",
            key.Currency, key.Date, savedRate, newRate, key.Source, key.Frequency);
        _rateCache[key] = newRate;
        return true;
    }
    return false;
}
```

### 2. Enable Rate Updates in Data Store

**File:** `Program.cs`

Added upsert logic to `SaveExchangeRatesAsync`:

```csharp
if (existingRate == null)
{
    _exchangeRates.Add(rate);
}
else
{
    existingRate.Rate = rate.Rate;
}
```

### 3. Flatten Cache to Single Dictionary

**File:** `ExchangeRateRepository.cs`

Replaced nested dictionaries with a flat structure using a composite key record:

```csharp
private readonly record struct RateKey(
    ExchangeRateSources Source,
    ExchangeRateFrequencies Frequency,
    CurrencyTypes Currency,
    DateTime Date);

private readonly Dictionary<RateKey, decimal> _rateCache = new();
```

### 4. Extract Helper Methods

**File:** `ExchangeRateRepository.cs`

Added three helper methods to eliminate frequency duplication:

```csharp
// Returns frequencies supported by a provider
private static IEnumerable<ExchangeRateFrequencies> GetSupportedFrequencies(IExchangeRateProvider provider)

// Fetches historical rates for any frequency
private static IEnumerable<ExchangeRate> GetHistoricalRates(
    IExchangeRateProvider provider, DateTime from, DateTime to, ExchangeRateFrequencies frequency)

// Fetches latest rates for all frequencies a provider supports
private static IEnumerable<ExchangeRate> GetLatestRates(IExchangeRateProvider provider)
```

---

## How Solutions Address Business Requirements

| Requirement | Solution |
|-------------|----------|
| **Update/overwrite rates** | Cache now updates in place with logging; data store performs upsert |
| **Fetch full month at once** | Unchanged - already worked via `GetHistorical*FxRates(from, to)` methods |
| **Serial processing** | Unchanged - no thread-safety needed, kept simple single-threaded design |
| **Keep it simple** | Flat cache structure, helper methods reduce duplication, no new classes added |

---

## Files Modified

1. **`src/ExchangeRate.Core/ExchangeRateRepository.cs`**
   - Replaced nested dictionaries with flat `Dictionary<RateKey, decimal>`
   - Changed `AddRateToDictionaries` from throw-on-conflict to update-on-conflict
   - Added 3 helper methods to reduce frequency code duplication
   - Simplified `EnsureMinimumDateRange` and `UpdateRates` methods

2. **`src/ExchangeRate.Api/Program.cs`**
   - Updated `InMemoryExchangeRateDataStore.SaveExchangeRatesAsync` to support upsert

---

## Test Results

All 38 existing integration tests pass. The refactoring is fully backward-compatible.

```
Passed!  - Failed: 0, Passed: 38, Skipped: 1, Total: 39
```

---

## Code Metrics

| Metric | Before | After |
|--------|--------|-------|
| Lines in ExchangeRateRepository.cs | ~506 | ~493 |
| Nesting levels in cache | 3 | 1 |
| Frequency switch/if blocks | 3 | 0 (uses helpers) |

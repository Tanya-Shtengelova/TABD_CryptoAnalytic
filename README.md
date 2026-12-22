# Курсовой проект: Потоковая аналитика криптобирж в Colab (вариант 13)

**Назначение:** запись WebSocket-фида Coinbase в JSONL, синтетический фрагмент Binance (aggTrade, 2000 событий, SEED=42, `"synthetic": true` — публичный фид вернул HTTP 451), реплей микропакетами с `RUN_ID` и late-инъекцией, оконные агрегаты Spark Structured Streaming (watermark 30 с, чекпойнт не удаляется, UPSERT в DuckDB), задачи 4–6: межбиржевой спред и z-аномалии, `foreachBatch` + перезапуск из чекпойнта + сверка, p50/p95 и throughput при трёх скоростях; скользящие окна/OHLCV/VWAP, JSON Schema, 7 правил качества, журнал прогона, Plotly-графики.

**Порядок запуска:** Runtime → Restart session → Выполнить все (проходит на чистом Drive). GPU не нужен.

**Данные:** `/content/drive/MyDrive/crypto_project/raw/`  
**Результаты:** `logs/` (CSV: quality_report, spread_by_window, alerts_spread, reconciliation_A, reconcile_trade_count_A, report_p95, table6_aggregates, ohlcv_sliding, late_events, run_log), `figures/` (PNG), `analytics.duckdb`.

**Ограничение:** Binance возвращает HTTP 451 (география) — используется синтетический `aggTrade` в том же временном окне и с той же стартовой ценой, что Coinbase; конвейер не зависит от источника.

**Репозиторий содержит:**
1. Исходные требования к работе
2. Ноутбук `ТАБД_КП_Штенгелова_Вариант_13.ipynb` (с выводами)
3. Пояснительную записку `ТАБД_КП_Вариант13_Штенгелова.docx`
4. Презентацию `Презентация_ТАБД_защита.pptx`
5. Каталог `logs/` с результатами последнего прогона (один `RUN_ID`)

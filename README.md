# Курсовой проект: Потоковая аналитика криптобирж в Colab (вариант 13)

**Назначение:** запись WebSocket-фида Coinbase в JSONL, реплей микропакетами, оконные агрегаты Spark Structured Streaming, выгрузка в DuckDB, Plotly-графики, проверки качества.

**Порядок запуска:** Выполнить все. GPU не нужен.

**Данные:** /content/drive/MyDrive/crypto_project/raw/

**Результаты:** aggregates/ (Parquet), logs/ (CSV), figures/ (PNG).

**Ограничение:** Binance возвращает HTTP 451 (география) — используется Coinbase; конвейер не зависит от источника.

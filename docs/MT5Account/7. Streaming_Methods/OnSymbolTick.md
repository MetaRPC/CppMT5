# ✅ Streaming Live Ticks

> **Subscribe:** receive a callback for every new tick on one or more symbols (`OnSymbolTickData`), on a background thread.

**Check the first MT5 quote.** Match the exact broker symbol, including any suffix. For a bid of 1.08420, an ask of 1.08432 and a point size of 0.00001, the spread is 12 points. Convert both prices to integer points before subtracting (`108432 - 108420`).

The [offline C++ example](https://github.com/MetaRPC/MetaRPC/blob/1ef1c6dbab8c80caa2a58cc87d8b22f184f969ae/quote-check/quote.cpp) uses a clock at 10,000 ms. A quote stamped 9,800 ms is 200 ms old. Change the timestamp to 7,999 ms to see `stale`. The two-second cutoff is just for this exercise. Compare timestamps on the same clock and in the same units.

[Watch the MT5 WebSocket walkthrough](https://mrpc.pro/tutorials/console/websocket?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quote_stream&utm_content=cppmt5_en) to compare the subscription, incoming quotes and cleanup in the console. Use the SDK calls below in your application.

<details>
<summary>MT5 WebSocket walkthrough in 15 more languages</summary>
<p><a lang="es" hreflang="es" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=es&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=cppmt5_es">Español</a> · <a lang="pt" hreflang="pt" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=pt&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=cppmt5_pt">Português</a> · <a lang="fr" hreflang="fr" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=fr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=cppmt5_fr">Français</a> · <a lang="ru" hreflang="ru" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=ru&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=cppmt5_ru">Русский</a> · <a lang="zh" hreflang="zh" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=zh&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=cppmt5_zh">中文</a> · <a lang="ja" hreflang="ja" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=ja&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=cppmt5_ja">日本語</a> · <a lang="ko" hreflang="ko" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=ko&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=cppmt5_ko">한국어</a> · <a lang="vi" hreflang="vi" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=vi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=cppmt5_vi">Tiếng Việt</a> · <a lang="id" hreflang="id" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=id&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=cppmt5_id">Bahasa Indonesia</a> · <a lang="th" hreflang="th" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=th&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=cppmt5_th">ไทย</a> · <a lang="tr" hreflang="tr" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=tr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=cppmt5_tr">Türkçe</a> · <a lang="ar" hreflang="ar" dir="rtl" href="https://mrpc.pro/tutorials/console/websocket?lang=ar&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=cppmt5_ar">العربية</a> · <a lang="hi" hreflang="hi" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=hi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=cppmt5_hi">हिन्दी</a> · <a lang="bn" hreflang="bn" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=bn&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=cppmt5_bn">বাংলা</a> · <a lang="ur" hreflang="ur" dir="rtl" href="https://mrpc.pro/tutorials/console/websocket?lang=ur&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=cppmt5_ur">اردو</a></p>
</details>

**API Information:**

* **Low-level API:** `MT5Account::onSymbolTick(...)` (from `#include <metarpc/mt5_account.hpp>`, namespace `metarpc`)
* **gRPC service:** `mt5_term_api.SubscriptionService`
* **Proto definition:** `OnSymbolTick` (defined in `mt5-term-api-subscriptions.proto`)

### RPC

* **Service:** `mt5_term_api.SubscriptionService`
* **Method:** `OnSymbolTick(OnSymbolTickRequest) → stream OnSymbolTickData`

---

## 💬 Just the essentials

* **What it is.** A **server stream**: the SDK reads ticks on a background thread and calls your callback for each one.
* **Why you need it.** Push-based live prices — no polling loop.
* **Lifecycle.** The call returns a `std::unique_ptr<AccountStream>` handle: **keep it alive** to keep receiving; `stop()` (or destroying it) ends the subscription.

---

## 🧱 Signature

```cpp
// Opens a tick stream for req.symbol_names(). `callback` runs on a background
// reader thread for every OnSymbolTickData. Returns a handle that owns the stream.
// Throws ApiError / TransportError while opening.
std::unique_ptr<AccountStream> onSymbolTick(
    const pb::OnSymbolTickRequest& req,
    std::function<void(const pb::OnSymbolTickData&)> callback);
```

**Request / Stream:**

```protobuf
OnSymbolTickRequest { repeated string symbol_names = 1; }

// server streams OnSymbolTickData:
OnSymbolTickData {
  MrpcSubscriptionMqlTick symbol_tick               = 1;
  string                  terminal_instance_guid_id = 2;
}
```

---

## 🔽 Input

| Field          | C++ setter / type                       | Description                      |
| -------------- | --------------------------------------- | -------------------------------- |
| `symbol_names` | `add_symbol_names("EURUSD")` (repeated) | Symbols to stream (one or many). |

> **Prefer one stream with many symbols** over many single-symbol streams.

---

## ⬆️ Payload — `OnSymbolTickData`

| Accessor                    | Type                      | Description                     |
| --------------------------- | ------------------------- | ------------------------------- |
| `symbol_tick()`             | `MrpcSubscriptionMqlTick` | The tick (see below).           |
| `terminal_instance_guid_id()` | `string`                | Terminal session id.            |

### `MrpcSubscriptionMqlTick`

| Accessor        | Type        | Description                              |
| --------------- | ----------- | ---------------------------------------- |
| `symbol()`      | `string`    | Symbol.                                  |
| `bid()` / `ask()` | `double`  | Quote.                                   |
| `volume()`      | `uint64`    | Volume.                                  |
| `time()`        | `Timestamp` | Tick time (broker tz).                   |
| `time_utc()`    | `Timestamp` | Tick time (UTC).                         |
| `time_msc()` / `time_msc_utc()` | `int64` | Milliseconds (broker / UTC).     |
| `flags()`       | `uint32`    | Tick change flags.                       |

---

## 🧩 Notes & Tips

* **Callback runs on the reader thread.** Don't block it — push slow work to another thread/queue. Guard shared state (`std::atomic`, a mutex).
* **Keep the handle alive.** If the `unique_ptr` is destroyed, the stream stops. Store it for as long as you want ticks.
* **Exceptions in the callback are swallowed** by the reader — handle errors inside it.
* **`AccountStream` handle:** `stop()`, `running()`, `count()` (payloads received), `lastError()`.
* See the [gRPC Streaming](../../All_Guides/GRPC_STREAM_MANAGEMENT.md) guide.

---

## 🔗 Usage Examples

### 1) Stream two symbols for a while

```cpp
#include <thread>
#include <chrono>
#include <atomic>

std::atomic<int> ticks{0};

pb::OnSymbolTickRequest req;
req.add_symbol_names("EURUSD");
req.add_symbol_names("GBPUSD");

auto stream = account.onSymbolTick(req, [&](const pb::OnSymbolTickData& d) {
    const auto& t = d.symbol_tick();
    std::printf("%s  %.5f / %.5f\n", t.symbol().c_str(), t.bid(), t.ask());
    ++ticks;
});

std::this_thread::sleep_for(std::chrono::seconds(10));
stream->stop();
std::printf("Received %d ticks\n", ticks.load());
```

### 2) Keep only the latest price per symbol

```cpp
#include <map>
#include <mutex>
std::mutex m;
std::map<std::string, double> lastBid;

auto stream = account.onSymbolTick(req, [&](const pb::OnSymbolTickData& d) {
    std::lock_guard<std::mutex> lk(m);
    lastBid[d.symbol_tick().symbol()] = d.symbol_tick().bid();
});
```

---

## 📚 See Also

* [SymbolInfoTick](../2.%20Symbol_Information/SymbolInfoTick.md) — one-shot current tick (no stream)
* [OnTrade](./OnTrade.md) — stream of trade events
* [gRPC Streaming](../../All_Guides/GRPC_STREAM_MANAGEMENT.md) — lifecycle & threading rules
* **Friendly layer:** `MT5Service::subscribeTicks({"EURUSD"}, cb)` delivers a named `Tick` with UTC time.

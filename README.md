# Nobitex Scanner Android Repository · v7.9.6

## v7.9.6 signal-filter corrections

- The `await` filter is now driven by the opportunity engine and includes only setups whose economic/risk authorization is valid and which are waiting for closed 15m/5m trigger confirmation.
- Legacy MTF waiting/ready states are separated as `mtfAwait` and `mtfReady`; they are not represented as an entry authorization.
- A display-only `near` bucket surfaces a limited set of strong, liquid, fresh-data candidates with valid net R/R and clearly disclosed residual blockers. A support distance above 3.0% and up to 3.5% may be shown for observation only; the strict 3.0% entry gate is unchanged.
- Table badges, counts, watchlist bulk-add logic and Diagnostics v16 now use the same opportunity-state semantics.
- The near-confirmation bucket never sets `executionEligible`, never triggers a buy notification and never places an order.

## اصلاحات نسخه ۷٫۹٫۴
- اصلاح زمان‌بندی ۱H/۴H بر مبنای بسته‌شدن کندل و فاز زمانی واقعی سری داده؛ از نگه‌داشتن داده ۴ساعته قدیمی پس از بسته‌شدن کندل جدید جلوگیری می‌شود.
- اصلاح تجمیع کندل ۴ساعته از چهار کندل ۱ساعته با رعایت فاز زمانی نوبیتکس.
- افزودن فیلتر شفاف نامزدهای واجد شرایط پایش ۵m/۱۵m که مجوز ورود محسوب نمی‌شوند.
- ثبت اطلاعات کندل مورد انتظار و میزان عقب‌ماندگی در Diagnostics v15.

نسخه اندرویدی سامانه هوشمند نوسان‌گیری نوبیتکس، مبتنی بر Capacitor و آماده ساخت APK آزمایشی با GitHub Actions.

**راهنمای فارسی:** [REPOSITORY-SETUP-FA.md](REPOSITORY-SETUP-FA.md)  
**یادداشت تغییرات:** [CHANGELOG-FA.md](CHANGELOG-FA.md)

## Build Android APK

1. Upload the contents of this repository to the root of a GitHub repository.
2. Keep `.github/workflows/build-android.yml` at exactly this path.
3. Open **Actions** → **Build Nobitex Android APK**.
4. Select **Run workflow** (or let the workflow run after pushing to `main` / `master`).
5. Download the `nobitex-v7.9.6-android-debug-apk` artifact from the successful run.

The workflow builds a **debug APK**. It does not require signing secrets. The APK is created by GitHub Actions; this source repository does not contain a prebuilt APK.

## Local checks

Requires Node.js 22:

```bash
npm run validate
```

To build the Android project locally, install dependencies first:

```bash
npm install
npm run android:prepare
cd android
./gradlew assembleDebug
```

## 7.9.3 surveillance and buy authorization

The 15-minute session selects symbols that pass base surveillance eligibility, independently of final economic authorization. This allows technical monitoring to proceed while cost assumptions remain unconfirmed or another execution gate is still unmet. It does **not** authorize a trade: a valid buy alert still requires explicit user confirmation of actual fee/slippage/volume assumptions, all economic/risk gates, and a stable closed-candle 5m/15m trigger. The session panel shows the authorization state and provides a shortcut to its settings.

## Security

- Do not commit Nobitex API keys, private keys, passwords, keystores, or signing credentials.
- Use a dedicated Nobitex API key with **READ-only** permission in the app.
- No order placement, trading, or withdrawal automation is included.
- Read [SECURITY.md](SECURITY.md) before publishing changes.

## 15-minute smart-rotation trading session (v7.9.3)

After the complete market scan and a fresh market quote, start a user-controlled 15-minute session with 8, 10, 12, or 15 eligible candidates (12 by default). A session may monitor candidates that pass base surveillance eligibility even when economic authorization is not yet granted. Economic/risk gates remain mandatory for a valid buy alert; surveillance alone never authorizes entry. Ranking is independent of table filters. The selector allocates approximately 70% to candidates absent from the immediately previous session, prioritizing those absent from both recent sessions, and 30% to strong returning candidates. A repeat from the immediately previous session must meet at least the median ranking and tradeability scores of the current eligible pool. Missing slots are filled only from currently eligible candidates. In 7.9.2, scheduled 5m/15m OHLC refreshes were limited to selected symbols; v7.9.4 removes that scope restriction and continues monitoring every eligible candidate. Trigger confirmations, rotation history, and blocker diagnostics are stored locally for up to 30 sessions. Existing execution gates remain unchanged; no orders are placed.


## Near-entry and forming opportunities (v7.9.3)

- «نزدیک به ماشه ورود» فقط نمادهای دارای صلاحیت پایش، همه شروط سخت ریسک، R/R معتبر، مجوز اقتصادی و کندل‌های تازه ۵m/۱۵m را نشان می‌دهد که هنوز ماشه نهایی آن‌ها کامل نشده است.
- «فرصت‌های در حال شکل‌گیری» فقط برای نامزدهای دارای Snapshot معتبر و شروط اقتصادی سخت برقرار است که حداکثر دو شرط فنی/تأییدی یا تأیید فرضیات هزینه آن‌ها باقی مانده باشد.
- نمادهای دارای R/R ناکافی، حمایت/مقاومت نامعتبر، داده کهنه یا نامعتبر، یا موانع متعدد فنی در این دو فهرست قرار نمی‌گیرند.
- این دو فهرست صرفاً برای پایش‌اند؛ هیچ‌یک به‌تنهایی سیگنال خرید یا سفارش خودکار ایجاد نمی‌کند.


## 7.9.3 legacy-compatible discovery
The earlier v4 discovery profile is restored as a separate candidate-generation layer using 40% 1H and 60% 4H aggregation and the historical continuation/reversal/wait thresholds. It only broadens discovery and ranking. Current data integrity, structural support/resistance, net R/R, fees/slippage confirmation, market freshness, closed 15m/5m trigger, and execution authorization gates remain unchanged.
Scheduled 15m/5m surveillance now continues for all currently eligible symbols across the scanned market universe. Session-selected symbols receive tie-break priority only; queue age keeps monitoring fair.

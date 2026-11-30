# پاسخ‌ها

نام و شماره‌ی دانشجویی: مسیح مهدوی نیا
محمدرضا رضویان
ایلیا حبیبیان 

لینک Fork: [<لینک گیت‌هاب Fork خودت>](https://github.com/masih-mn/s09-labshop-resilience)

خروجی آخرین `bash chaos.sh` 
================ LabShop chaos results ================
PASS  RES-1  PayFast hung for 8s, the shop answered in 2.8s
PASS  RES-2  declined: 1 call; 503 x2: paid on attempt 3; waits [146 185 64] ms; 503 forever: 3 attempts in 1.2s
PASS  RES-3  3 attempts, one charge: every attempt carried the same Idempotency-Key
PASS  RES-4  timeout: 504 + PAYMENT_UNKNOWN, then PAID by the reconciler; 503 x3: 503 + FAILED
PASS  RES-5  same key: same answer, one charge; other body: 409; five at once: one charge (answers: 409 409 409 409 201)
PASS  RES-6  3 orders paid while RabbitMQ was down; the kitchen got all 3 after it came back
PASS  RES-7  one event delivered twice: one ticket; messages are acked by the kitchen
....  RES-8  (optional) not done: all five orders waited for the slow PayFast
=======================================================
7 of 7 required problems pass
Service logs: docker compose logs shop   (or kitchen, payfast)


[<لینک اجرای سبز Actions>](https://github.com/masih-mn/s09-labshop-resilience/actions/runs/46414664602/job/141834161227)

## علت ریشه‌ای و اصلاح (هر کدوم یکی دو خط)

| مشکل | علت ریشه‌ای | چی رو عوض کردید |
|---|---|---|
| RES-1 | `http.Client{}` هیچ Timeout نداشت؛ هر سفارش تا ۸ ثانیه یه اتصال و Goroutine رو برای PayFast کند نگه می‌داشت. | `NewPayFast` مقدار `PAYFAST_TIMEOUT_MS` رو از محیط می‌خونه و به‌عنوان `Timeout` کلاینت می‌ذاره. |
| RES-2 | همه‌ی خطاها تکرار می‌شدن (حتی ۴۰۲) و صبر بین تلاش‌ها ثابت ۱ ثانیه بود، پس همه‌ی کلاینت‌ها هم‌زمان برمی‌گشتن. | فقط خطای شبکه و ۴۲۹/۵۰۲/۵۰۳/۵۰۴ تکرار می‌شه، ۴۰۲ فوراً `Declined` برمی‌گردونه، و صبر با Exponential Backoff + Full Jitter حساب می‌شه (حداکثر ۳ تلاش). |
| RES-3 | هر تلاش یه `Idempotency-Key` جدید می‌فرستاد، پس PayFast هر تلاش رو یه شارژ تازه می‌دید. | کلید یک بار قبل از حلقه ساخته می‌شه و همه‌ی تلاش‌های یه سفارش همون کلید رو می‌فرستن. |
| RES-4 | Timeout (نمی‌دونیم) با شکست (می‌دونیم) یکی گرفته می‌شد و سفارش `FAILED` می‌شد، در حالی که ممکن بود PayFast شارژ کرده باشه. | `Unknown` حالا `504 UPSTREAM_TIMEOUT` و وضعیت `PAYMENT_UNKNOWN` می‌ده تا Reconciler تکلیفش رو روشن کنه؛ `Unavailable` می‌شه `503 SERVICE_UNAVAILABLE` و `FAILED`. اگه یه تلاش Timeout شده باشه، نتیجه‌ی نهایی `Unknown` می‌مونه. |
| RES-5 | «اول بگرد، آخر ذخیره کن» بین دو درخواست هم‌زمان فاصله داره، پس هر دو کلید رو پیدا نمی‌کنن و هر دو سفارش می‌سازن. | کلید با `INSERT ... ON CONFLICT DO NOTHING` در همون تراکنشِ ساخت سفارش ثبت می‌شه؛ کلید اصلی جدول برنده رو مشخص می‌کنه. شارژ بیرون تراکنش انجام می‌شه و تراکنش دوم وضعیت و جواب رو با هم ذخیره می‌کنه. |
| RES-6 | `setStatus` بعد از `UPDATE` مستقیم به RabbitMQ `Publish` می‌کرد (Dual Write)؛ با قطع بودن RabbitMQ رخداد برای همیشه گم می‌شد. | `setStatus` رخداد `OrderPaid` رو با `insertEvent` در جدول `outbox` و در همون تراکنشِ `UPDATE` می‌نویسه؛ Relay بعداً منتشرش می‌کنه. |
| RES-7 | آشپزخونه با `autoAck` می‌خوند و برای هر پیام بدون چک تکراری بودن تیکت می‌ساخت. | `autoAck=false` شد و `Ack` بعد از Commit فرستاده می‌شه؛ در یک تراکنش `event_id` در `processed_events` ثبت می‌شه (`ON CONFLICT DO NOTHING`) و اگه قبلاً بوده، تیکت ساخته نمی‌شه. |
| RES-8 (اختیاری) | انجام نشد. | - |

## پنج سؤال کوتاه

1. قبل از RES-1 تماس بی‌انتها منتظر می‌موند و هیچ‌وقت تلاش دوم نداشت. بعد از Timeout، تلاش‌های بعدی شروع شدن و چون هر تلاش کلید جدید داشت، PayFast هر کدوم رو یه سفارش تازه حساب کرد. درخواست اول واقعاً انجام شده بود و فقط جوابش دیر رسیده بود. پس Timeout باعث Retry شد و Retry بدون کلید ثابت، شارژ تکراری ساخت.

2. `504 PAYMENT_UNKNOWN` راستش رو می‌گه: «نمی‌دونیم پول کم شده یا نه». مشتری می‌فهمه نباید دوباره پرداخت کنه و باید وضعیت سفارش رو ببینه، و Reconciler بعداً تکلیف رو روشن می‌کنه. با `502 لطفاً دوباره تلاش کنید` مشتری دوباره سفارش می‌ده و ممکنه دو بار پول بده.

3. اگه اول بگردیم و آخر ذخیره کنیم، پنج درخواست هم‌زمان هر پنج تا کلید رو «پیدا نشده» می‌بینن (چون هنوز کسی ذخیره‌ش نکرده) و هر پنج تا کار رو انجام می‌دن. `INSERT ... ON CONFLICT` چک و ثبت رو یک کار اتمیک می‌کنه و کلید اصلی جدول فقط یک برنده می‌ذاره؛ بقیه یا `REQUEST_IN_PROGRESS` می‌گیرن یا همون جواب ذخیره‌شده رو.

4. Relay اول پیام رو منتشر می‌کنه و بعد `published_at` رو می‌نویسه. اگه شاپ بین این دو قدم بمیره یا Commit شکست بخوره، همون ردیف دوباره منتشر می‌شه و آشپزخونه دو بار می‌گیره (حداقل یک بار، At-least-once). بعد از RES-7 مشکلی نیست چون آشپزخونه `event_id` رو در `processed_events` ثبت می‌کنه و رخداد تکراری اثر دومی نداره.

5. در ACC1-S هنگام افتتاح حساب، بعد از ساخت حساب، سرویس دفترکل (LDG2-S) را برای ثبت حساب صدا می‌زنیم. اگر این فراخوانی Timeout بخورد، نمی‌دانیم LDG2-S حساب را ساخته یا نه، پس نباید آن را «شکست» حساب کنیم. وضعیت میانی PENDING_ACTIVATION است و به مشتری 504 با code برابر UPSTREAM_TIMEOUT می‌دهیم. یک Reconciler پس‌زمینه در خود ACC1-S بعداً از LDG2-S می‌پرسد حساب ثبت شده یا نه و حساب را ACTIVE یا FAILED می‌کند. تکرار فراخوانی هم با همان Idempotency-Key انجام می‌شود (GEN-07)، پس حساب دوتایی ساخته نمی‌شود.
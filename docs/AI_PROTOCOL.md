# بروتوكول اتصال الذكاء الاصطناعي

هذا عقد أولي يجب تثبيته واختباره قبل ربط EA بالخدمة.

## حقول الطلب المقترحة
- `request_id`: معرف فريد للطلب.
- `timestamp_utc`: وقت إنشاء الطلب بتوقيت UTC.
- `valid_until`: آخر وقت لقبول الرد.
- `instrument`: الرمز الفعلي لدى الوسيط، مثل XAUUSD.
- `market_data_timestamp`: وقت آخر بيانات سوق مستخدمة.
- `timeframe`: الإطار الزمني.
- `bid`, `ask`, `spread_points`: بيانات السعر الحالية.
- `ohlc`: شموع مختارة ومؤشرات محسوبة عند الحاجة.
- `risk_limits`: حدود المخاطر التي يسمح EA بتطبيقها.

## شكل الرد المقترح
```json
{
  "request_id": "xau-example-001",
  "timestamp_utc": "2026-12-10T12:00:00Z",
  "valid_until": "2026-12-10T12:01:00Z",
  "instrument": "XAUUSD",
  "market_data_timestamp": "2026-12-10T11:59:00Z",
  "decision": "WAIT",
  "confidence_score": 0,
  "entry_price": null,
  "stop_loss": null,
  "take_profit": [],
  "reason": "Insufficient confirmation"
}
```

## شروط قبول الرد في EA
- تطابق `request_id` والرمز.
- وجود الطوابع الزمنية وصحتها.
- عدم تجاوز `valid_until`.
- القرار واحد من BUY أو SELL أو WAIT.
- القيم الرقمية ضمن حدود منطقية؛ لا تقبل NaN أو Infinity.
- لا يُسمح بفتح صفقة إذا كان وقف الخسارة أو حجم العقد غير صالح.
- `confidence_score` لا يتجاوز وحده بوابة المخاطر ولا يضمن الربح.

أي حقل مفقود أو غير صالح يعني رفض الرد والتحول إلى WAIT.
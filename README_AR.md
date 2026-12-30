# Ali Cloudflare Tunnel — نسخة أولية

## فتح المشروع
1. فك ضغط الملف.
2. افتح مجلد `AliCloudflareTunnel` في Android Studio.
3. انتظر Gradle Sync.
4. اختر Build > Build APK(s).

## ما الذي تفعله النسخة؟
- واجهة عربية لإدخال Cloudflare API Token وAccount ID.
- تتحقق من صلاحية التوكن عبر Cloudflare API.
- تكتشف رابط Trojan TCP وتوضح أنه غير مدعوم عبر Workers المجاني.
- لا تحفظ التوكن ولا ترسله إلى أي جهة غير Cloudflare.

## مهم جداً
هذه نسخة أولية وليست نفق VPN جاهزاً، ولا تنشئ اتصالاً بديلاً لرابط Trojan TCP. نشر Worker وحده لا يحوّل TCP الخام إلى WebSocket. يلزم أن يوفّر مزود السيرفر بروتوكول نقل متوافقاً، أو بنية وسيطة تدعم ذلك.

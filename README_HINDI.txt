MR & MRS BEAUTY BUSINESS MANAGER — V166 SINGLE DEPLOYMENT BUNDLE

इस ZIP में ये deployment files हैं:
1) app-source.zip — पूरा updated application source.
2) render.yaml — Render build/start configuration.

GITHUB REPLACEMENT:
- GitHub repository के root में app-source.zip को इसी नाम से replace करें.
- render.yaml को repository root में इसी नाम से रखें/replace करें.
- इस outer ZIP को app-source.zip के नाम से upload न करें.
- app-source.zip के अंदर की files अलग-अलग upload न करें.

V166 FIX:
Render logs में missing app.staff_attendance relation मिला था. Production में migration 018 की attendance और leave tables अनुपस्थित हैं. V166 उन endpoints को missing-table-safe बनाता है ताकि वे HTTP 500 न दें. Attendance/leave feature migration 018 सुरक्षित रूप से लागू होने तक disabled रहेगा.

IMPORTANT:
- Production database, customer data, Render environment variables और Razorpay settings इस release में नहीं बदले गए.
- कोई production migration अपने-आप नहीं चलती.
- Migration 018–031 चलाने से पहले verified recovery copy/backup की सुरक्षा सुनिश्चित करें.
- DATABASE_URL, API keys, passwords या Razorpay secrets को GitHub में न डालें.
- Deploy के बाद /health, login, cloud sync, Reports, Smart Billing, invoice, payment और PDF जाँचें.

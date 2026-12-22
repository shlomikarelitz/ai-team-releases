# AI TEAM privacy notice

Last updated: 22 December 2026. A Hebrew version follows the English one.

## In short

AI TEAM runs on your computer. It has no telemetry, analytics or advertising, and no AI TEAM account. Data leaves your computer only in the cases listed below.

## AI vendors

AI TEAM works with AI vendors (such as Anthropic, OpenAI, Google, GitHub, OpenCode and Kiro) through each vendor's own command-line program and your own login there. What you write, and the files and command output the agents read, go to the vendor whose agent is working, under that vendor's terms and privacy policy. One request may be split between several vendors. Some of this runs in the background, for example the short project notes collected once per folder. You can turn agents off in Accounts.

Remaining quota is read through the vendors' programs (for Copilot also through the GitHub CLI). If you installed the optional third-party tool `quota-axi` yourself, it is used for quota as well, under its own terms.

Git and GitHub actions that you or an agent run (clone, fetch, push, pull requests) contact the servers of your repositories.

## Update checks

The app checks for a new version automatically, about once every six hours while it is in use, by calling `api.github.com` for the public repository `shlomikarelitz/ai-team-releases`. An installer is downloaded from GitHub only when you choose to update. GitHub receives your IP address and the usual request details; the app sends no identifier of you.

## Problem reports

A report is sent only when you click Send, after you see a preview of exactly what will be sent. It goes to `https://ai-team-reports.shlomikarelitz.workers.dev`, a service run on Cloudflare (unless you configured another address).

- Contents: a report number and time, app version, Windows version, Node.js version, which agents are installed and signed in, your title and description, recent errors of the app window, the last lines of the server log (you can leave them out), and a contact email if you choose to type one.
- Redaction: secrets, email addresses, user and computer names and home-folder paths are hidden automatically. This is best effort, so check the preview. The contact email you type is sent as written.
- The service stores those fields and a salted hash of your IP address (not the address itself), used to limit abuse.
- Retention: reports are kept until the operator deletes them; there is no automatic deletion.
- Use: to investigate and fix problems. The operator may use automated AI tools for this and may copy a report's title and description to a private issue tracker. The contact email is not given to those AI tools.

If there is no report service or sending fails, the report is saved only on your computer.

## Voice dictation

The dictation button uses the speech recognition of the browser that shows the app (Edge or Chrome). That browser may send your audio to its maker (Microsoft or Google). Nothing is recorded unless you press the button.

## Remote access

Off by default. If you enable it, the app also listens on your Tailscale address so that devices you pair can use it. Traffic goes over your Tailscale network, under Tailscale's terms. The names of paired devices are stored on your computer.

## Data on your computer

Settings, logs, conversation data, agent briefs and outputs, and saved reports are kept on your computer (by default under `%APPDATA%\AI TEAM`). The app also reads the conversation history that the vendors' programs keep on your computer, to list it. Uninstalling keeps your data; delete that folder to remove it. The vendors' programs keep their own data.

## Contact

Contact: use "Report a problem" in the app (the report reaches the operator only when you click Send). To ask for a report to be deleted, quote its number.

---

<div dir="rtl">

## הודעת פרטיות (עברית)

### בקצרה
AI TEAM רצה במחשב שלך. אין בה טלמטריה, ניתוח שימוש או פרסום, ואין חשבון AI TEAM. מידע יוצא מהמחשב רק במקרים שלהלן.

### ספקי ה-AI
העבודה מול ספקי ה-AI (כגון Anthropic, OpenAI, Google, GitHub, OpenCode ו-Kiro) נעשית דרך תוכנת שורת הפקודה של כל ספק וההתחברות שלך אצלו. מה שכתבת, והקבצים ופלט הפקודות שהסוכנים קוראים, נשלחים לספק שהסוכן שלו עובד, לפי התנאים ומדיניות הפרטיות שלו. בקשה אחת יכולה להתחלק בין כמה ספקים. חלק מזה רץ ברקע, למשל הערות קצרות על הפרויקט שנאספות פעם אחת לכל תיקייה. אפשר לכבות סוכנים במסך החשבונות.

המכסה שנותרה נקראת דרך התוכנות של הספקים (ב-Copilot גם דרך GitHub CLI). אם התקנת בעצמך את הכלי `quota-axi` של צד שלישי, משתמשים גם בו, לפי התנאים שלו.

פעולות git ו-GitHub שאתה או סוכן מריצים (clone, fetch, push, pull request) פונות לשרתים של המאגרים שלך.

### בדיקת עדכונים
האפליקציה בודקת אוטומטית אם יש גרסה חדשה, בערך פעם בשש שעות בזמן השימוש, בפנייה ל-`api.github.com` עבור המאגר הציבורי `shlomikarelitz/ai-team-releases`. קובץ התקנה יורד מ-GitHub רק כשבוחרים לעדכן. GitHub מקבל את כתובת ה-IP ופרטי הבקשה הרגילים; האפליקציה לא שולחת מזהה שלך.

### דיווח על תקלה
דיווח נשלח רק בלחיצה על "שליחה", אחרי תצוגה של בדיוק מה שיישלח, אל `https://ai-team-reports.shlomikarelitz.workers.dev`, שירות שרץ על Cloudflare (אלא אם הגדרת כתובת אחרת).

- תוכן: מספר וזמן הדיווח, גרסת האפליקציה, Windows ו-Node.js, אילו סוכנים מותקנים ומחוברים, הכותרת והתיאור, שגיאות אחרונות בחלון, השורות האחרונות ביומן השרת (אפשר להשמיט), ואימייל ליצירת קשר אם בחרת להקליד.
- הסתרה: סודות, כתובות אימייל, שמות משתמש ומחשב ונתיבי תיקיית הבית מוסתרים אוטומטית. ההסתרה אינה מושלמת, לכן כדאי לעבור על התצוגה. האימייל שהקלדת ליצירת קשר נשלח כמו שהוא.
- השירות שומר את השדות האלה ואת הגיבוב (hash) עם מלח של כתובת ה-IP, ולא את הכתובת עצמה, כדי להגביל שימוש לרעה.
- שמירה: הדיווחים נשמרים עד שמפעיל השירות מוחק אותם; אין מחיקה אוטומטית.
- שימוש: בדיקה ותיקון של תקלות. המפעיל רשאי להיעזר בכלי AI אוטומטיים ולהעתיק כותרת ותיאור למעקב תקלות פרטי. אימייל הקשר לא נמסר לכלים האלה.

אם אין שירות דיווח או שהשליחה נכשלה, הדיווח נשמר רק במחשב שלך.

### הכתבה קולית
כפתור ההכתבה משתמש בזיהוי הדיבור של הדפדפן שמציג את האפליקציה (Edge או Chrome). הדפדפן עשוי לשלוח את השמע ליצרן שלו (Microsoft או Google). שום דבר לא מוקלט בלי לחיצה על הכפתור.

### גישה מרחוק
כבויה כברירת מחדל. אם מפעילים אותה, האפליקציה מאזינה גם בכתובת Tailscale שלך כדי שמכשירים שצימדת יוכלו להשתמש בה. התעבורה עוברת ברשת Tailscale שלך, לפי התנאים של Tailscale. שמות המכשירים המצומדים נשמרים במחשב.

### מידע במחשב שלך
הגדרות, יומנים, נתוני שיחות, תדריכים ופלטים של סוכנים ודיווחים שמורים נמצאים במחשב (כברירת מחדל תחת `%APPDATA%\AI TEAM`). האפליקציה קוראת גם את היסטוריית השיחות שתוכנות הספקים שומרות במחשב, כדי להציג אותה. הסרת ההתקנה משאירה את הנתונים; למחיקה מוחקים את התיקייה. תוכנות הספקים שומרות נתונים משלהן.

### יצירת קשר
ליצירת קשר: דרך "דיווח על תקלה" באפליקציה (הדיווח מגיע אלינו רק כשלוחצים "שלח"). בבקשה למחוק דיווח יש לציין את מספרו.

</div>

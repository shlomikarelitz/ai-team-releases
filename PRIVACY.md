# AI TEAM privacy notice

Last updated: 23 December 2026. A Hebrew version follows the English one.

## In short

AI TEAM runs on your computer. It has no telemetry, analytics or advertising, and no AI TEAM account. Data leaves your computer only in the cases listed below.

## Who is responsible

This notice is given by Shlomo Karelitz, a private individual in Israel and the AI TEAM licensor named in the license agreement (`LICENSE`), here called the operator. The operator decides how problem reports are handled. What stays on your computer is under your control. What you send to an AI vendor through its program is handled by that vendor under its own privacy policy.

## AI vendors

AI TEAM works with AI vendors (such as Anthropic, OpenAI, Google, GitHub, OpenCode and Kiro) through each vendor's own command-line program and your own login there. AI TEAM does not collect your passwords or sign-in tokens. What you write, and the files and command output the agents read, go to the vendor whose agent is working, under that vendor's terms and privacy policy. One request may be split between several vendors. Some of this runs in the background, for example the short project notes collected once per folder. You can turn agents off in Accounts.

Remaining quota is read through the vendors' programs (for Copilot also through the GitHub CLI). If you installed the optional third-party tool `quota-axi` yourself, it is used for quota as well, under its own terms.

Git and GitHub actions that you or an agent run (clone, fetch, push, pull requests) contact the servers of your repositories.

## Update checks

The app checks for a new version automatically, about once every six hours while it is in use, by calling `api.github.com` for the public repository `shlomikarelitz/ai-team-releases`. An installer is downloaded from GitHub only when you choose to update. GitHub receives your IP address and the usual request details; the app sends no identifier of you. The Microsoft Store version does not make this check; it gets updates from the Store.

## Problem reports

A report is sent only when you click Send, after you see a preview of exactly what will be sent. You do not have to send one, and no law requires it; without a report the operator may not be able to fix your problem. It goes to `https://ai-team-reports.shlomikarelitz.workers.dev`, a service run on Cloudflare (unless you configured another address).

- Contents: a report number and time, app version, Windows version, Node.js version, which agents are installed and signed in, your title and description, recent errors of the app window, the last lines of the server log (you can leave them out), and a contact email if you choose to type one.
- Redaction: secrets, email addresses, user and computer names and home-folder paths are hidden automatically. This is best effort, so check the preview, and do not include other people's personal data. The contact email you type is sent as written.
- The service stores those fields and a salted hash of your IP address (not the address itself), used to limit abuse.
- Basis: you choose to send the report; the IP hash serves the operator's interest in preventing abuse.
- Use: to investigate and fix problems and to improve AI TEAM. The operator may have a report's title, description, versions, agent list, window errors and log lines processed by AI coding services of vendors such as Anthropic, OpenAI, Google or GitHub, to find and fix the problem automatically. Those vendors handle it under their own terms and may do so outside Israel, mainly in the United States. The operator may also copy the title and description to a private issue tracker on GitHub. The contact email and the IP hash are not given to AI services or to the issue tracker.
- Hosting: Cloudflare stores the reports for the operator and may do so outside Israel.
- Retention: reports, including the contact email, are deleted no later than 12 months after they arrive. Hourly counters used to limit abuse are deleted within about two hours.
- Security: reports are sent over HTTPS, and access to the stored reports requires secret keys held by the operator.

If there is no report service or sending fails, the report is saved only on your computer.

## Your rights

You may ask to see a report you sent, to have it corrected or deleted, and to stop its further use; stopping does not affect use made before. To do so, use "Report a problem" in the app and quote the report number, which the app shows after sending; the number is how the operator knows the report is yours. The operator answers within 30 days. If you are not satisfied, you may complain to the Privacy Protection Authority in Israel or, if you live in the European Union, the EEA or the United Kingdom, to the data protection authority there.

## Voice dictation

The dictation button uses the speech recognition of the browser that shows the app (Edge or Chrome). That browser may send your audio to its maker (Microsoft or Google). Nothing is recorded unless you press the button.

## Remote access

Off by default. If you enable it, the app also listens on your Tailscale address so that devices you pair can use it. Traffic goes over your Tailscale network, under Tailscale's terms. The names of paired devices are stored on your computer.

## Data on your computer

Settings, logs, conversation data, agent briefs and outputs, and saved reports are kept on your computer (by default under `%APPDATA%\AI TEAM`). The app also reads the conversation history that the vendors' programs keep on your computer, to list it. Uninstalling keeps your data; delete that folder to remove it. The vendors' programs keep their own data.

## Children

AI TEAM is not meant for children under 16, and the operator does not knowingly receive reports from them.

## Changes

When this notice changes, the date at the top changes, and important changes are mentioned in the release notes.

## Contact

Contact: use "Report a problem" in the app (the report reaches the operator only when you click Send). To see, correct or delete a report, quote its number.

---

<div dir="rtl">

## הודעת פרטיות (עברית)

עדכון אחרון: 23 בדצמבר 2026.

### בקצרה
AI TEAM רצה במחשב שלך. אין בה טלמטריה, ניתוח שימוש או פרסום, ואין חשבון AI TEAM. מידע יוצא מהמחשב רק במקרים שלהלן.

### מי אחראי
את ההודעה הזאת נותן שלמה קרליץ (Shlomo Karelitz), אדם פרטי בישראל ובעל הרישיון של AI TEAM לפי הסכם הרישיון (`LICENSE`), שנקרא כאן המפעיל. המפעיל קובע איך מטפלים בדיווחים על תקלות. מה שנשאר במחשב שלך נמצא בשליטתך. מה שנשלח לספק AI דרך התוכנה שלו מטופל אצל אותו ספק לפי מדיניות הפרטיות שלו.

### ספקי ה-AI
העבודה מול ספקי ה-AI (כגון Anthropic, OpenAI, Google, GitHub, OpenCode ו-Kiro) נעשית דרך תוכנת שורת הפקודה של כל ספק וההתחברות שלך אצלו. AI TEAM לא אוספת סיסמאות או אסימוני התחברות. מה שכתבת, והקבצים ופלט הפקודות שהסוכנים קוראים, נשלחים לספק שהסוכן שלו עובד, לפי התנאים ומדיניות הפרטיות שלו. בקשה אחת יכולה להתחלק בין כמה ספקים. חלק מזה רץ ברקע, למשל הערות קצרות על הפרויקט שנאספות פעם אחת לכל תיקייה. אפשר לכבות סוכנים במסך החשבונות.

המכסה שנותרה נקראת דרך התוכנות של הספקים (ב-Copilot גם דרך GitHub CLI). אם התקנת בעצמך את הכלי `quota-axi` של צד שלישי, משתמשים גם בו, לפי התנאים שלו.

פעולות git ו-GitHub שאתה או סוכן מריצים (clone, fetch, push, pull request) פונות לשרתים של המאגרים שלך.

### בדיקת עדכונים
האפליקציה בודקת אוטומטית אם יש גרסה חדשה, בערך פעם בשש שעות בזמן השימוש, בפנייה ל-`api.github.com` עבור המאגר הציבורי `shlomikarelitz/ai-team-releases`. קובץ התקנה יורד מ-GitHub רק כשבוחרים לעדכן. GitHub מקבל את כתובת ה-IP ופרטי הבקשה הרגילים; האפליקציה לא שולחת מזהה שלך. הגרסה מ-Microsoft Store לא מבצעת את הבדיקה הזאת; היא מקבלת עדכונים מהחנות.

### דיווח על תקלה
דיווח נשלח רק בלחיצה על "שליחה", אחרי תצוגה של בדיוק מה שיישלח. אין חובה לשלוח דיווח, ואין חובה כזאת בחוק; בלי דיווח ייתכן שהמפעיל לא יוכל לתקן את התקלה. הדיווח נשלח אל `https://ai-team-reports.shlomikarelitz.workers.dev`, שירות שרץ על Cloudflare (אלא אם הגדרת כתובת אחרת).

- תוכן: מספר וזמן הדיווח, גרסת האפליקציה, Windows ו-Node.js, אילו סוכנים מותקנים ומחוברים, הכותרת והתיאור, שגיאות אחרונות בחלון, השורות האחרונות ביומן השרת (אפשר להשמיט), ואימייל ליצירת קשר אם בחרת להקליד.
- הסתרה: סודות, כתובות אימייל, שמות משתמש ומחשב ונתיבי תיקיית הבית מוסתרים אוטומטית. ההסתרה אינה מושלמת, לכן כדאי לעבור על התצוגה, ולא לכלול מידע אישי של אחרים. האימייל שהקלדת ליצירת קשר נשלח כמו שהוא.
- השירות שומר את השדות האלה ואת הגיבוב (hash) עם מלח של כתובת ה-IP, ולא את הכתובת עצמה, כדי להגביל שימוש לרעה.
- בסיס: הבחירה שלך לשלוח את הדיווח; הגיבוב של כתובת ה-IP משרת את האינטרס של המפעיל למנוע שימוש לרעה.
- שימוש: בדיקה ותיקון של תקלות ושיפור AI TEAM. המפעיל רשאי להעביר את הכותרת, התיאור, הגרסאות, רשימת הסוכנים, שגיאות החלון ושורות היומן לעיבוד בשירותי AI לכתיבת קוד של ספקים כגון Anthropic, ‏OpenAI, ‏Google או GitHub, כדי לאתר ולתקן את התקלה אוטומטית. הספקים מטפלים במידע לפי התנאים שלהם, וייתכן שמחוץ לישראל, בעיקר בארצות הברית. המפעיל רשאי גם להעתיק את הכותרת והתיאור למעקב תקלות פרטי ב-GitHub. אימייל הקשר והגיבוב של כתובת ה-IP לא נמסרים לשירותי AI או למעקב התקלות.
- אחסון: Cloudflare שומרת את הדיווחים עבור המפעיל, וייתכן שמחוץ לישראל.
- שמירה: דיווחים, כולל אימייל הקשר, נמחקים לא יאוחר מ-12 חודשים מקבלתם. מונים שעתיים להגבלת שימוש לרעה נמחקים בתוך כשעתיים.
- אבטחה: הדיווחים נשלחים ב-HTTPS, והגישה לדיווחים השמורים דורשת מפתחות סודיים שנמצאים אצל המפעיל.

אם אין שירות דיווח או שהשליחה נכשלה, הדיווח נשמר רק במחשב שלך.

### הזכויות שלך
אפשר לבקש לעיין בדיווח ששלחת, לתקן או למחוק אותו, ולהפסיק את המשך השימוש בו; ההפסקה לא חלה על שימוש שכבר נעשה. לשם כך שולחים "דיווח על תקלה" מהאפליקציה ומציינים את מספר הדיווח, שהאפליקציה מציגה אחרי השליחה; לפי המספר המפעיל יודע שהדיווח שלך. המפעיל משיב בתוך 30 יום. אם התשובה לא מספקת, אפשר להתלונן לרשות להגנת הפרטיות בישראל, ומי שגר באיחוד האירופי, ב-EEA או בבריטניה, גם לרשות להגנת המידע שם.

### הכתבה קולית
כפתור ההכתבה משתמש בזיהוי הדיבור של הדפדפן שמציג את האפליקציה (Edge או Chrome). הדפדפן עשוי לשלוח את השמע ליצרן שלו (Microsoft או Google). שום דבר לא מוקלט בלי לחיצה על הכפתור.

### גישה מרחוק
כבויה כברירת מחדל. אם מפעילים אותה, האפליקציה מאזינה גם בכתובת Tailscale שלך כדי שמכשירים שצימדת יוכלו להשתמש בה. התעבורה עוברת ברשת Tailscale שלך, לפי התנאים של Tailscale. שמות המכשירים המצומדים נשמרים במחשב.

### מידע במחשב שלך
הגדרות, יומנים, נתוני שיחות, תדריכים ופלטים של סוכנים ודיווחים שמורים נמצאים במחשב (כברירת מחדל תחת `%APPDATA%\AI TEAM`). האפליקציה קוראת גם את היסטוריית השיחות שתוכנות הספקים שומרות במחשב, כדי להציג אותה. הסרת ההתקנה משאירה את הנתונים; למחיקה מוחקים את התיקייה. תוכנות הספקים שומרות נתונים משלהן.

### ילדים
AI TEAM לא מיועדת לילדים מתחת לגיל 16, והמפעיל לא מקבל מהם דיווחים ביודעין.

### שינויים
כשההודעה משתנה, התאריך שבראשה משתנה, ושינויים חשובים מוזכרים בהערות הגרסה.

### יצירת קשר
ליצירת קשר: דרך "דיווח על תקלה" באפליקציה (הדיווח מגיע אלינו רק כשלוחצים "שליחה"). כדי לעיין בדיווח, לתקן או למחוק אותו, יש לציין את מספרו.

</div>

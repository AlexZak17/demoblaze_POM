# Demoblaze Selenium POM Test Suite

## סקירת הפרויקט

פרויקט בדיקות אוטומטיות ליישום הדמו **https://www.demoblaze.com**. הבדיקות נכתבו ב-Python באמצעות Selenium WebDriver, pytest/unittest וה-Page Object Model (POM), ומכילות דוחות Allure סטטיים שנוצרו מריצות קודמות.

הפרויקט מאמת פונקציונליות משתמש מאזורי הבית והעגלה: ניווט בדף הבית, שליטה בתמונות הראשיות, התחברות למערכת והוספת מוצר לעגלת הקניות.

## טכנולוגיות ומפת כלליות

| רכיב | טכנולוגיה |
|---|---|
| שפת פיתוח | Python |
| שליטת דפדפן | Selenium WebDriver |
| מסגרת הרצה ואיסוף טסטים | pytest + unittest |
| ארכיטקטורת בדיקות | Page Object Model (POM) |
| דפדפן יעד | Google Chrome |
| דוח בדיקות | Allure Report |

## מבנה המאגר

```text
demoblaze_POM/
├── services/
│   ├── constructors/
│   │   ├── homepage_blaze_locators.py  # Locator-ים של דף הבית
│   │   └── cart_blaze_locators.py      # Locator-ים של עגלת הקניות
│   ├── pages/
│   │   ├── blaze_homepage.py           # פעולות משתמש בדף הבית
│   │   └── blaze_cart_page.py          # פעולות משתמש בעגלה
│   └── utilities/
│       └── blaze_driver.py             # Setup, teardown והספריות החוצה
├── tests/
│   ├── test_demoblaze_home_chrome.py   # בדיקות דף הבית
│   └── test_demoblaze_cart_chrome.py   # בדיקות עגלת הקניות
└── allure-report/                       # דוח Allure מיצוא קיים
```

### שכבות POM

- **Locators**: מרכזים את מאפייני האיתור של אלמנטים בדף; כרגע משתמשים בעיקר ב-XPath.
- **Page Objects**: מכילים פעולות משתמש והמתנות מפורשות, ללא assertions של תוצאה.
- **Test Classes**: יורשות את מחלקת ההתקנה/ניקוי ואת מחלקת ה-Page Object ומבצעות את התנאים הצפויים.
- **Driver Fixture:** `setUp()` מפעיל Chrome ונפתח את אתר הדמו; `tearDown()` סוגר את הדפדפן לאחר המתנה קצרה.

## מטריצת בדיקות

| קובץ טסט | טסט | סוג כיסוי | אופן אימות |
|---|---|---|---|
| `test_demoblaze_home_chrome.py` | `test_Home_button` | Navigation / Smoke | בדיקה שכתובת הדפדפן הופנתה ל-`index.html` |
| `test_demoblaze_home_chrome.py` | `test_button_change_picture` | UI / Carousel | בדיקה שהחלפת התמונה הציגה אלמנט תמונה |
| `test_demoblaze_home_chrome.py` | `test_button_next` | UI / Product navigation | בדיקה שהמוצר הבא בתצוגה נראה |
| `test_demoblaze_home_chrome.py` | `test_button_previous` | UI / Product navigation | בדיקה שחזרה לתצוגה הקודמת מוצגת |
| `test_demoblaze_home_chrome.py` | `test_first_button_header_picture` | Header / Carousel indicator | בחירת הסמן הראשון ואימות הופעת הסמן/התמונה |
| `test_demoblaze_home_chrome.py` | `test_second_button_header_picture` | Header / Carousel indicator | בחירת הסמן השני ואימות התמונה המתאימה |
| `test_demoblaze_home_chrome.py` | `test_third_button_header_picture` | Header / Carousel indicator | בחירת הסמן השלישי ואימות התמונה המתאימה |
| `test_demoblaze_home_chrome.py` | `test_valid_LoggedIn` | Positive authentication | התחברות עם משתמש קיים ואימות הודעת משתמש מחובר |
| `test_demoblaze_cart_chrome.py` | `test_add_product_to_cart` | End-to-End / Cart | הוספת מוצר, אישור Alert, כניסה לעגלה ואיתור המוצר |

הסוויטה מכילה בעיקר בדיקות **פונקציונליות UI חיוביות** ובדיקות **Smoke/Sanity**. כרגע אין בדיקות אימות שליליות, בדיקות גבולות קלט, תרחישי שפה/כיוון תואמים, מספר פריטים או בדיקות רשת/API.

## דרישות מקדימות

- Python 3.11 ומעלה מומלץ.
- Google Chrome מותקן.
- ChromeDriver תואם לגרסת Chrome.
- Allure CLI, לצורך יצירה ופתיחה של הדוחות משורת הפקודה.
- גישה יציבה לאתר `https://www.demoblaze.com`.

מאחר שאין במאגר קובץ תלות עם גרסאות נעולות, מומלץ להגדיר סביבה וירטואלית ולהתקין את החבילות שהפרויקט משתמש בהן:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install selenium pytest allure-pytest validators
```

ChromeDriver יכול להיות מנוהל על ידי Selenium Manager בגרסאות Selenium עדכניות. לחלופין, יש להוסיף את ChromeDriver ל-`PATH` ולהבטיח שהגרסה תואמת ל-Chrome.

## הרצת הבדיקות

הרצת כל הבדיקות:

```bash
python -m pytest -v tests
```

הרצת קובץ בודד:

```bash
python -m pytest -v tests/test_demoblaze_home_chrome.py
python -m pytest -v tests/test_demoblaze_cart_chrome.py
```

הרצת טסט יחיד:

```bash
python -m pytest -v tests/test_demoblaze_home_chrome.py::TestBlazeHome::test_valid_LoggedIn
python -m pytest -v tests/test_demoblaze_cart_chrome.py::Cart::test_add_product_to_cart
```

כל בדיקה מקבלת instance חדש של Chrome באמצעות `setUp()` ולכן היא אינה תלויה במצב הדפדפן שהותיר טסט קודם.

## Allure Reports

יצירת תוצרי Allure חדשה:

```bash
python -m pytest tests --alluredir=allure-results
allure generate allure-results -o allure-report --clean
allure open allure-report
```

דוח Allure קיים כבר במאגר תחת `allure-report/`; לדוח מיצוא קודם שנבדק יש 9/9 טסטים מוצלחים, 0 תקלות ו-0 טסטים מדולגים.

## נתוני בדיקה ואינטגרציות

- הבדיקות משתמשות בנתוני חשבון קבועים לצורך התחברות: `alex12345 / 12345`.
- פריט העגלה מוגדר במוצר בעל `idp_=1`.
- יש תלות מלאה באתר חיצוני ועל זמינותו; קריסת אתר, שינוי תוכן או שינוי Layout יכולים לגרום לכשלונות.
- אין Mock או Stub לשירותי האינטרנט, ולכן התוצאות רגישות לשינויי תוכן ולזמני תגובה.

## שיקולי QA ונקודות לשיפור

- **יציבות Locator-ים:** רבים מהמאפיינים מבוססים על XPath מלא וארוך; מומלץ להעביר לבחירת CSS/XPath יציב המבוסס על `id`, `name` או `data-*`.
- **ויזואליות של Assertions:** יש להשוות ערכים אמיתיים, למשל URL והטקסט של שם המשתמש והמוצר, במקום לבדוק קיום אלמנט בלבד.
- **Assertions בעגלה:** יש לקרוא את המוצר שנמצא בדף ולהשוות את הטקסט הצפוי במפורש.
- **משאב ונקיון:** להחליף את `sleep(1)` ב-Explicit/Implicit Waits נקיים ולהשתמש ב-Driver manager.
- **צד שלילי:** להוסיף טסטים להתחברות שגויה, שם משתמש חסר, סיסמה שגויה והודעות שגיאה.
- **תיקון ארכיטקטורה:** להפריד הגדרות נתוני בדיקה ולבצע ערבול חכם לתלות המוצר.
- **CI/CD:** להוסיף קובץ תצורה עם גרסאות תלויות קבועות, הרצת headless, צילום מסך בכשלון, דיווח Allure ושמירת תוצרים.
- **אבטחת נתונים:** לא לשמור סיסמאות אמיתיות בקוד ולהעביר נתונים רגישים באמצעות משתני סביבה או Vault.
- **Coverage:** להרחיב את הסוויטה לפריטים מרובים, הוספה/מחיקה מהעגלה, סיכום מחיר ותהליכי Checkout.
- **תקינות קוד:** להוסיף requirements או pyproject ולהסיר ייבואי קוד שאינם בשימוש.

## פתרון תקלות נפוצות

| תסמונת כשל | בדיקה / פעולה |
|---|---|
| `SessionNotCreatedException` | ודאו ש-ChromeDriver תואם לגרסת Chrome והמנוהל ב-`PATH` |
| אלמנט לא נמצא / Timeout | בדקו זמינות האתר, שינויים ב-XPath או גרסה חדשה של העמוד |
| Alert לא הופיע | הגדילו את זמן ההמתנה או ודאו שהמוצר נלחץ והאירוע הופעל |
| `ModuleNotFoundError` | הפעילו את ה-virtualenv והתקינו את החבילות בסעיף הדרישות |
| Allure CLI לא נמצא | התקינו Allure CLI והוסיפו אותו ל-`PATH` |

## קריטריונים לאישור רגרסיה

- כל הבדיקות בשרשור נכשלות רק אם האפליקציה או סביבת הבדיקה ירדו.
- אין תקלות חדשות בדף הבית ובתהליך הוספת מוצר לעגלה.
- כל טסט נוצר ומסתיים בניקוי תקין של הדפדפן.
- דוח Allure נוצר ללא טסטים פגומים או דלויים בלתי מוסברים.

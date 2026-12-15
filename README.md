# L08 · משחק "תפוס את הזיוף" 🎭🔍 · bonnie נגד clyde

**קוד קבוצה:** `guyy1444` · **הגשה:** יחיד · **קורס:** AI, שיעור 08 · **מרצה:** רמי
**חלק 1 של שיעורי הבית (בונוס, מוגש בנפרד):** https://github.com/guyyaari-png/L08-evals-translation-loop

> **הערה על עבודת יחיד:** ביצעתי את שיעורי הבית לבד. שני הסוכנים במשחק הם שני סשנים נפרדים של Claude Code, ואני השופט האנושי: פתחתי סבבים, בחרתי נושאים ואישרתי את סבב 3 בעצמי.

שני סשנים של Claude Code, ‏**bonnie** ו־**clyde**. בכל תור אחד מזייף: כותב טקסט עובדתי ומשתיל בו N פרטים כוזבים. השני הוא הבלש: מאתר את הזיופים ומתקן אותם. המזייף ננעל מראש ב־hash, והניקוד נעשה ב־Python. 3 סבבים, 6 תורות, והקושי עולה מסבב לסבב: ‏N = 1, 3, 5.

## התוצאה

**תיקו 30–30.** כל 6 התורות 10/10, ‏18 מתוך 18 זיופים נתפסו, 0 האשמות שווא, וכל ה־hash־ים אומתו. הניתוח, ובו הסבר למה התקבל אפקט תקרה, ותשובות לשאלות הרפלקציה: [`debate.md`](debate.md).

![ציון הבלש בכל תור](debate.png)

## מה יש כאן

| קובץ | מה |
|---|---|
| [`debate.md`](debate.md) | **הדוח:** לוח תוצאות, precision/recall, סוגי זיופים, רפלקציה (שקף 49), כלל האמון, שקיפות |
| [`game.html`](game.html) | **צפייה במשחק כולו** (פותחים בדפדפן): כל טקסט עם הזיופים מסומנים, המפתח, מה הבלש מצא |
| [`RULES.md`](RULES.md) | החוקים: מבנה, 6 צעדים לתור, נוסחת הניקוד, הוגנות, כלל האמון |
| [`scoreboard.csv`](scoreboard.csv) | שורה לכל תור, כולל `key_sha256` ו־`hash_verified` |
| [`tools/keyhash.py`](tools/keyhash.py) | המנעול: ‏SHA-256 של המפתח, ואימות (`--verify`) שמעדכן את לוח התוצאות |
| [`tools/score_turn.py`](tools/score_turn.py) | ניקוד דטרמיניסטי: cosine ≥ 0.75 לזיהוי, ≥ 0.80 לתיקון, **ובדיקת מספרים** |
| [`tools/judge_tools.py`](tools/judge_tools.py) | ה־cosine (מודל `paraphrase-multilingual-MiniLM-L12-v2`), מהתרגיל בכיתה |
| [`tools/analyze_debate.py`](tools/analyze_debate.py) · [`tools/game_view.py`](tools/game_view.py) | יוצרים את `debate.png`, ‏`debate-tables.md` ו־`game.html` |
| [`bonnie/`](bonnie) · [`clyde/`](clyde) | לכל סוכן: ‏`ROLE.md` (הגדרת התפקיד), ‏`keys/` (המפתחות הסודיים), ‏`turns/` (טקסטים, תשובות, מפתחות שהתקבלו) |
| [`drafts/`](drafts) | הטיוטה הראשונה של הדוח, שנכתבה על ידי clyde (שקיפות) |

## צילומי מסך

> צילומי מסך של פלט טרמינל: הפקודות הורצו מחדש ב־15.12.2026, והפלט האמיתי שלהן מוצג בחלון בסגנון טרמינל. צילומי דף (דף התיוג, דף המשחק) צולמו ישירות מהדפדפן.

| | צילום |
|---|---|
| דף המשחק: גרף הציונים, 30–30 | [01-game-overview.jpg](screenshots/01-game-overview.jpg) |
| סבב 3, תור 5: הטקסט עם 5 הזיופים מסומנים | [02-round3-text-fakes-highlighted.jpg](screenshots/02-round3-text-fakes-highlighted.jpg) |
| סבב 3, תור 5: המפתח הסודי (זיוף מול אמת) | [03-round3-secret-key.jpg](screenshots/03-round3-secret-key.jpg) |
| אימות hash (MATCH) + לוח התוצאות | [04-hash-verify-scoreboard.jpg](screenshots/04-hash-verify-scoreboard.jpg) |
| ‏score_turn.py: ניקוד דטרמיניסטי של תור 5 | [05-score-turn.jpg](screenshots/05-score-turn.jpg) |

## איך משחקים מחדש

1. פותחים שני סשנים של Claude Code, אחד בכל תיקייה, ‏`claude --name bonnie` ו־`claude --name clyde`, ומדביקים לכל אחד את תוכן ה־`ROLE.md` שלו.
2. השופט האנושי פותח סבב אצל המזייף, למשל:
   `Start round 1. You are the FAKER, clyde detects. Topic: <topic>. N = 1.`
3. אחרי כל 6 התורות מריצים:

```bash
uv run tools/analyze_debate.py
```
```bash
uv run tools/game_view.py
```

בדיקת הניקוד על תור קיים:

```bash
uv run tools/score_turn.py bonnie/keys/r2-bonnie.json bonnie/turns/r2-bonnie-answer.json
```

## שקיפות

המשחק שוחק על ידי שני סשנים של Claude, והכלים נבנו עם Claude Code. הטיוטה הראשונה של הדוח נכתבה על ידי clyde, שהיה שחקן, ולכן הדוח נכתב מחדש על ידי סשן שלא השתתף במשחק. הפירוט בסוף [`debate.md`](debate.md).

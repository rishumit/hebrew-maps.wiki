# הוראות העלאת הויקי ל-GitHub

## איך מפעילים ויקי ב-GitHub

1. היכנסו לדף הריפוזיטורי: https://github.com/rishumit/hebrew-maps
2. לחצו על לשונית **"Wiki"**
3. לחצו **"Create the first page"**
4. שמרו דף ריק כדי להפעיל את הויקי

## העלאת הדפים

**אפשרות 1 – ידנית (מומלצת לדפים ראשונים):**

לכל דף:
1. ב-Wiki לחצו **"New Page"**
2. שם הדף = שם הקובץ **ללא** `.md` (למשל: `Home`, `Installation`, `Features`)
3. העתיקו את תוכן הקובץ המתאים
4. לחצו **"Save Page"**

**סדר מומלץ להעלאה:**
1. `Home` ← זה הדף הראשי שכולם רואים
2. `Installation`
3. `Features`
4. `Updating-Data`
5. `Offline-Maps`
6. `Privacy`
7. `Troubleshooting`
8. `FAQ`
9. `Architecture`
10. `Contributing`

---

**אפשרות 2 – Git (לכל הדפים בבת אחת):**

```bash
# שכפול הויקי (אחרי שיצרתם דף ראשון)
git clone https://github.com/rishumit/hebrew-maps.wiki.git
cd hebrew-maps.wiki

# העתקת הקבצים
copy /Y "C:\Users\user\Videos\hebrew-maps-wiki\*.md" .

# דחיפה
git add .
git commit -m "add wiki pages"
git push
```

---

## שמות הדפים

| קובץ | שם ב-GitHub Wiki |
|------|----------------|
| `Home.md` | `Home` |
| `Installation.md` | `Installation` |
| `Features.md` | `Features` |
| `Updating-Data.md` | `Updating-Data` |
| `Offline-Maps.md` | `Offline-Maps` |
| `Privacy.md` | `Privacy` |
| `Troubleshooting.md` | `Troubleshooting` |
| `FAQ.md` | `FAQ` |
| `Architecture.md` | `Architecture` |
| `Contributing.md` | `Contributing` |

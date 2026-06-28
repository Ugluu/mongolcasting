# 🚀 Deploy хийх алхам алхмаар заавар

Энэ файл нь `mongolcasting` сайтыг GitHub дээр байршуулж, интернэтэд гаргах бүх алхмыг тайлбарлана. **Хоёр арга** өгсөн — өөртөө тохирохыг нь сонго.

---

## 📁 Эхлээд: эдгээр файлууд repo-д байх ёстой

```
mongolcasting/
├── index.html      ← сайт (заавал ийм нэртэй байх ёстой!)
├── README.md       ← танилцуулга
├── CNAME           ← домэйн (www.mongolcasting.com)
├── .gitignore      ← git-д оруулахгүй файлууд
└── DEPLOY.md       ← энэ заавар
```

> ⚠️ Сайтын файл заавал **`index.html`** нэртэй байх ёстой. GitHub Pages эхний хуудсыг ингэж олдог.

---

# АРГА 1 — Хялбар (терминалгүйгээр, хулганаар) 🖱️

Код/терминал мэддэггүй бол энэ замаар яв.

### Алхам 1. GitHub account үүсгэх
1. https://github.com → **Sign up**
2. Имэйл, нууц үг, хэрэглэгчийн нэр оруул (жишээ нь `mongolcasting`)

### Алхам 2. Шинэ repository үүсгэх
1. Баруун дээд **+** → **New repository**
2. **Repository name:** `mongolcasting`
3. **Public** сонго (Pages үнэгүй ажиллахад public хэрэгтэй)
4. **Create repository** дар

### Алхам 3. Файлуудаа upload хийх
1. Шинэ repo хуудсан дээр **"uploading an existing file"** холбоос дар
2. Энэ хавтасны **бүх файлыг** (index.html, README.md, CNAME, .gitignore) чирч оруул
3. Доош гүйлгээд **Commit changes** дар

### Алхам 4. GitHub Pages асаах
1. Repo дотроо **Settings** → зүүн талаас **Pages**
2. **Source** → **Deploy from a branch**
3. **Branch** → `main` сонго, хавтас `/ (root)` → **Save**
4. 1-2 минут хүлээ. Дээд талд ногоон холбоос гарна:
   `https://<таны-нэр>.github.io/mongolcasting/`

✅ Сайт интернэтэд гарлаа!

---

# АРГА 2 — Командын мөр (git мэддэг бол) ⌨️

### Урьдчилсан нөхцөл
- Git суулгасан байх → https://git-scm.com
- GitHub дээр хоосон `mongolcasting` repo үүсгэсэн байх (Арга 1-ийн Алхам 2)

### Командууд

```bash
# 1. Энэ хавтас руу ороод git эхлүүл
cd mongolcasting
git init
git add .
git commit -m "Initial commit: MongolCasting demo"

# 2. GitHub repo-той холбо (<таны-нэр>-ээ солих)
git branch -M main
git remote add origin https://github.com/<таны-нэр>/mongolcasting.git

# 3. Push хий
git push -u origin main
```

> Push хийхэд GitHub нэр/нууц үг асууж магадгүй. Нууц үгийн оронд **Personal Access Token** хэрэгтэй болж болзошгүй:
> GitHub → Settings → Developer settings → Personal access tokens → Generate new token (repo эрхтэй).

### Pages асаах
Арга 1-ийн **Алхам 4**-тэй ижил (Settings → Pages → main → Save).

---

# 🌐 Домэйн (www.mongolcasting.com) холбох

Домэйнээ авсны **дараа** дараах алхмыг хий:

### Алхам 1. GitHub талд
- `CNAME` файлд аль хэдийн `www.mongolcasting.com` бичээстэй ✓
- Settings → Pages → **Custom domain** хэсэгт `www.mongolcasting.com` бичээд **Save**

### Алхам 2. Домэйн нийлүүлэгч (registrar) талд
Домэйн худалдаж авсан газраа (GoDaddy, Namecheap, эсвэл Монголын .mn бол **Datacom/mn**) DNS тохиргоо нэмнэ:

**www subdomain-д (CNAME record):**
```
Type:  CNAME
Name:  www
Value: <таны-нэр>.github.io
```

**Үндсэн домэйн (mongolcasting.com → www рүү чиглүүлэх, A record):**
```
Type: A    Name: @    Value: 185.199.108.153
Type: A    Name: @    Value: 185.199.109.153
Type: A    Name: @    Value: 185.199.110.153
Type: A    Name: @    Value: 185.199.111.153
```
> Эдгээр 4 IP нь GitHub Pages-ийн албан ёсны хаягууд.

### Алхам 3. HTTPS асаах
- DNS тархахад хэдэн цаг (заримдаа 24 цаг хүртэл) болно
- Settings → Pages → **Enforce HTTPS** checkbox-ийг идэвхжүүл (гарч ирэхэд)

✅ `https://www.mongolcasting.com` ажиллана!

---

# 🔄 Дараа нь засвар оруулах

`index.html`-аа засаад дахин upload (Арга 1), эсвэл:

```bash
git add .
git commit -m "Шинэчлэл: <юу зассаныг бич>"
git push
```

Сайт автоматаар шинэчлэгдэнэ (1-2 минут).

---

# ⚠️ Анхаарах зүйлс

1. **Repo заавал Public байх** — private бол Pages үнэгүй ажиллахгүй (Pro план хэрэгтэй).
2. **Supabase түлхүүр (key) бичих болбол `.env`-д хадгал, git-д БҮҮ оруул.** `.gitignore` үүнийг хамгаалж байгаа.
3. **Зургууд:** одоо Unsplash-аас татаж байгаа. Бодит уран бүтээлчдийн зураг тавихдаа зөвшөөрөл авсан байх ёстойг санаарай (хуулийн шаардлага).
4. GitHub Pages зөвхөн **статик** сайт хостолно. Бодит нэвтрэлт/database нэмэхэд Supabase эсвэл backend хэрэгтэй.

---

# 🔜 Дараагийн алхам: бодит систем

Demo ажиллаж эхэлсний дараа:
1. **Supabase** account үүсгэх (supabase.com, үнэгүй)
2. Database хүснэгт: `performers`, `casting_calls`, `consents`
3. Supabase Auth-аар бодит нэвтрэлт залгах
4. `index.html`-ийн demo өгөгдлийг Supabase-ийн жинхэнэ өгөгдлөөр солих

Энэ алхамд тусламж хэрэгтэй бол хэлээрэй — Supabase холболтын кодыг бэлдэж өгье.

# Operatsion tizimlar — 4-topshiriq

**Mavzu:** Erkin mavzu (Operatsion tizimlar faniga oid C dasturi)
**Guruhlar:** SRM001-3, SRM002-2, SRM003-2
**O'qituvchi:** Bekimmetova Durdona

---

## 📌 Topshiriq

Operatsion tizimlar mavzularidan birini tanlab, **C tilida** ishlaydigan dastur yozing.

Mavzu namunalari:
- Jarayonlar: `fork()`, `exec()`, `wait()` — mini shell
- Operatsion tizim qurish
- Fayl tizimi: katalogni rekursiv aylanish, fayl nusxalash utilitasi
- O'yin yoki robototexnika loyihasi

O'zingiz boshqa mavzu taklif qilishingiz mumkin.

---

## 1-qadam: Loyihangizni o'z GitHub'ingizga yuklang

Loyiha reposida quyidagilar bo'lishi shart:
- `.c` fayllar (kod)
- `README.md` — F.I.Sh, guruh, mavzu, qisqa tavsif, qanday ishga tushiriladi
- `Makefile` yoki kompilyatsiya buyrug'i (masalan: `gcc main.c -o main -pthread`)

```bash
cd ~/mening-loyiham
git init
git add .
git commit -m "4-topshiriq: <mavzu>"
gh repo create os-a4-<familiya> --public --source=. --push
```

---

## 2-qadam: Shu repodagi jadvalga o'zingizni qo'shing

> ⚠️ Jadvallar **guruhlar bo'yicha alohida**. Faqat **o'z guruhingiz jadvalining oxiriga** qator qo'shing. Boshqa guruh jadvaliga tegmang.

**1. Fork va clone**

Ushbu sahifada yuqori o'ngdagi **Fork** tugmasini bosing, so'ng:

```bash
git clone https://github.com/<USERNAME>/os-a4-topshiriqlar.git
cd os-a4-topshiriqlar
git remote add upstream https://github.com/Bekimmetova-classroom/os-a4-topshiriqlar.git
```

**2. Eng yangi holatdan branch oching** (conflict kamayishi uchun)

```bash
git fetch upstream
git checkout -b <guruh>-<familiya> upstream/main
```

**3. O'z guruhingiz jadvalining OXIRIGA qator qo'shing**

`README.md` ni oching, pastdagi **"Topshirganlar ro'yxati"** bo'limida o'z guruhingizni toping va jadvalning eng oxirgi qatoridan keyin yozing (`#` — oxirgi raqam + 1):

```
| 8 | Familiya Ism | Mavzu | https://github.com/<USERNAME>/os-a4-<familiya> |
```

```bash
git add README.md
git commit -m "<guruh> Familiya Ism qo'shildi"
git push origin <guruh>-<familiya>
```

**4. Pull Request oching**

GitHub'da o'z fork'ingizga kiring → **Compare & pull request**.
Sarlavha: `<guruh> Familiya Ism` (masalan: `SRM002-2 Familiya Ism`)

---

## 3-qadam: Merge conflict chiqsa

Agar PR'da **"This branch has conflicts"** yozuvi chiqsa — demak sizdan oldin boshqa talaba qo'shilgan. Uni o'zingiz hal qilasiz:

```bash
git fetch upstream
git merge upstream/main
```

`README.md` da shunday belgilar paydo bo'ladi:

```
<<<<<<< HEAD
| 9 | Sizning qatoringiz | ... |
=======
| 9 | Boshqa talabaning qatori | ... |
>>>>>>> upstream/main
```

Nima qilish kerak:
1. `<<<<<<<`, `=======`, `>>>>>>>` qatorlarini o'chiring
2. **IKKALA qatorni ham qoldiring** — avval `main`dagisi, keyin sizniki
3. O'z raqamingizni to'g'rilang (oxirgi raqam + 1)

```bash
git add README.md
git commit -m "Merge conflict hal qilindi"
git push origin <guruh>-<familiya>
```

PR avtomatik yangilanadi.

---

## Qoidalar

- Boshqa talabaning qatorini **o'chirmang va o'zgartirmang** — bunday PR qaytariladi
- Faqat **o'z guruhingiz** jadvaliga qo'shiling
- Bitta talaba — bitta PR
- Loyiha reposi **public** bo'lishi kerak
- Deadline'dan keyin kelgan PR'lar baholanmaydi
- Conflict'ni o'zingiz hal qilish — topshiriqning bir qismi

---

## Baholash

| Mezon | Ball |
|-------|------|
| Dastur ishlaydi va mavzuga mos | 20 |
| Kod sifati va izohlar | 20 |
| Loyiha README va Makefile | 20 |
| To'g'ri PR va conflict'ni hal qilish | 20 |
| Himoya (savollarga javob) | 20 |
| **Jami** | **100** |

---

## Topshirganlar ro'yxati

<<<<<<< HEAD
### O'qituvchi (namuna)

| # | F.I.Sh | Mavzu | Repo |
|---|--------|-------|------|
| 0 | Bekimmetova Durdona | Namuna | https://github.com/Bekimmetova |

### SRM001-3

| # | F.I.Sh | Mavzu | Repo |
|---|--------|-------|------|
| 1 | Jabbarbergenov Inamjon | Mini Shell: fork/exec/wait, pipe va yo'naltirish | https://github.com/Inamjon/os-a4-jabbarbergenov |

### SRM002-2

| # | F.I.Sh | Mavzu | Repo |
|---|--------|-------|------|
| 1 | Xurramov Behruz | UzKey | https://github.com/BehruzXurramov/UzKey |
| 2 | Amirqulov Bahromjon | Mini Shell (Sodda buyruqlar interpretatori) | https://github.com/AmirqulovBaxromjon/os-a4-amirqulov |
| 3 | Homidov Abdukamol | TURBO JANG! — 3D poyga va parkovka o'yini | https://github.com/Abdukamol0870/os-a4-homidov |
| 4 | Ravshanov Rustamjon | Ilon arenasi (o'yin) | https://github.com/Rustam0614/os-a4-ravshanov |
| 5 | Tohtamishova Mehribon | Kutubxona kitoblarini boshqarish tizimi (C) | https://github.com/tokhtamishovamehribon-jpg/os-a4-topshiriqlar |
| 6 | Sapartosheva Saida | Mini Shell (fork, execvp, waitpid) | https://github.com/Saida1404/mini-shell-os |
| 7 | Ozodov Xudoyshukur | OxfOS: noldan yozilgan grafik operatsion tizim (C, Assembly) | https://github.com/ozod0VMRX/os-a4-ozodov |
| 8 | Xoldarov Ozodbek | Jarvis: qo'l ishoralari bilan kompyuterni boshqarish (ko'p jarayonli va ko'p oqimli) | https://github.com/ozodbekxoldarov/os-a4-xoldarov |

### SRM003-2

| # | F.I.Sh | Mavzu | Repo |
|---|--------|-------|------|
| 1 | Seytmanov Samad | Sudoku Game | https://github.com/seytmanov/os-a4-seytmanov |
=======
| # | F.I.Sh | Guruh | Mavzu | Repo |
|---|--------|-------|-------|------|
| 0 | Bekimmetova Durdona | O'qituvchi | Namuna | https://github.com/Bekimmetova |
| 1 | Xurramov Behruz | SRM002-2 | UzKey | https://github.com/BehruzXurramov/UzKey |
| 2 | Amirqulov Bahromjon | SRM002-2 | Mini Shell (Sodda buyruqlar interpretatori) | https://github.com/AmirqulovBaxromjon/os-a4-amirqulov |
| 4 | Homidov Abdukamol | SRM002-2 | TURBO JANG! — 3D poyga va parkovka o'yini | https://github.com/Abdukamol0870/os-a4-homidov |
| 5 | Ravshanov Rustamjon | SRM002-2 | Ilon arenasi (o'yin) | https://github.com/Rustam0614/os-a4-ravshanov |
| 6 | Tohtamishova Mehribon | SRM002-2 | Kutubxona kitoblarini boshqarish tizimi (C) | https://github.com/tokhtamishovamehribon-jpg/os-a4-topshiriqlar |
| 7 | Jabbarbergenov Inamjon | SRM001-3 | Mini Shell: fork/exec/wait, pipe va yo'naltirish | https://github.com/Inamjon/os-a4-jabbarbergenov |
| 8 | Sapartosheva Saida | SRM002-2 | Mini Shell (fork, execvp, waitpid) | https://github.com/Saida1404/mini-shell-os |
| 8 | Ozodov Xudoyshukur | SRM002-2 | OxfOS: noldan yozilgan grafik operatsion tizim (C, Assembly) | https://github.com/ozod0VMRX/os-a4-ozodov |
| 9 | Seytmanov Samad | SRM003-2 | Sudoku Game | https://github.com/seytmanov/os-a4-seytmanov |
>>>>>>> 9cb6dfdd42f93c0512f41f26496c4195d8f80144

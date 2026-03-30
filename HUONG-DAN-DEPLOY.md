# HUONG DAN DEPLOY LEN GITHUB (Chi tiet tung buoc)

## Cach 1: Upload truc tiep tren web (De nhat — 2 phut)

### Buoc 1: Tao tai khoan GitHub (neu chua co)
- Vao https://github.com → Sign up
- Xac nhan email

### Buoc 2: Tao repository moi
- Nhan nut **"+"** goc tren phai → **"New repository"**
- Dien thong tin:
  - Repository name: `smart-manufacturing-demo` (hoac ten bat ky)
  - Description: `Mo phong tuong tac du an san xuat thong minh`
  - Chon **Public** (de doi tac xem duoc)
  - Tick **"Add a README file"**
- Nhan **"Create repository"**

### Buoc 3: Upload file
- Trong repo vua tao, nhan **"Add file"** → **"Upload files"**
- Keo tha TOAN BO cac file sau vao:
  ```
  index.html
  chiet-rot.html
  robot-hut-bui.html
  bao-cao-kha-thi.md
  README.md
  ```
- O commit message ghi: `Upload project files`
- Nhan **"Commit changes"**

### Buoc 4: Bat GitHub Pages
- Vao tab **"Settings"** (thanh menu tren cung cua repo)
- Menu ben trai: nhan **"Pages"**
- Muc **"Source"**: chon **"Deploy from a branch"**
- Muc **"Branch"**: chon **"main"**, folder chon **"/ (root)"**
- Nhan **"Save"**
- **Doi 1-2 phut** de GitHub build

### Buoc 5: Lay link gui doi tac
- Quay lai trang **Settings → Pages**
- Se thay dong: **"Your site is live at https://\<username\>.github.io/smart-manufacturing-demo/"**
- Copy link nay gui cho doi tac

### Link doi tac se truy cap:
```
Trang chu:     https://<username>.github.io/smart-manufacturing-demo/
Chiet rot:     https://<username>.github.io/smart-manufacturing-demo/chiet-rot.html
Robot hut bui: https://<username>.github.io/smart-manufacturing-demo/robot-hut-bui.html
```

---

## Cach 2: Dung Git command line (Cho dev)

### Buoc 1: Tao repo tren GitHub (nhu tren, KHONG tick "Add README")

### Buoc 2: Mo terminal/cmd, chay tung lenh:

```bash
# Di chuyen vao thu muc chua cac file project
cd duong-dan-den-thu-muc-project

# Khoi tao git
git init

# Them toan bo file
git add .

# Commit
git commit -m "Initial commit: Smart Manufacturing Demo"

# Ket noi voi GitHub repo
git remote add origin https://github.com/<username>/smart-manufacturing-demo.git

# Day len GitHub
git branch -M main
git push -u origin main
```

### Buoc 3: Bat GitHub Pages (giong Cach 1, Buoc 4)

---

## Cach 3: GitHub Desktop (Giao dien do hoa)

1. Tai GitHub Desktop: https://desktop.github.com
2. Dang nhap tai khoan GitHub
3. File → New Repository → chon thu muc chua file
4. Nhan "Publish repository"
5. Bat GitHub Pages trong Settings

---

## Luu y quan trong

### Bao mat
- Repo **Public** = ai cung xem duoc (can thiet de doi tac truy cap)
- Neu can han che: dung **Private** repo + moi doi tac lam Collaborator
  (Settings → Collaborators → Add people → nhap email doi tac)

### Ten mien rieng (tuy chon)
- Neu muon dung ten mien rieng (vd: demo.congty.com):
  1. Mua ten mien
  2. Tro CNAME ve `<username>.github.io`
  3. Trong repo: Settings → Pages → Custom domain → nhap ten mien

### Cap nhat noi dung
- Moi khi sua file va push len GitHub, trang web tu dong cap nhat sau 1-2 phut
- Khong can lam gi them

### Gioi han GitHub Pages
- Mien phi, khong gioi han luot xem
- Dung luong repo: toi da 1GB (du cho project nay)
- Bandwidth: 100GB/thang (thua du)
- Chi ho tro static files (HTML/CSS/JS) — phu hop voi project nay

---

## Xu ly loi thuong gap

| Loi | Nguyen nhan | Cach sua |
|-----|-------------|----------|
| Trang trang khi truy cap | Chua co `index.html` | Dam bao file ten dung `index.html` (chu thuong) |
| 404 Not Found | Chua bat Pages | Kiem tra Settings → Pages |
| CSS/JS khong load | Duong dan sai | Dam bao tat ca file nam cung thu muc |
| Doi lau khong thay | Cache trinh duyet | Ctrl+Shift+R de reload |

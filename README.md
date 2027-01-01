# PENALTY ARENA V2 — Firebase config connected

`index.html` da duoc dien cau hinh Firebase cua project `penalty-a7288`.

## Da cau hinh
- Firebase Web SDK 10.12.2
- Realtime Database: Singapore (`asia-southeast1`)
- Firebase Authentication: Anonymous (da bat trong Firebase Console)

## Chay thu
1. Mo `index.html` tren hosting HTTPS (GitHub Pages hoac Firebase Hosting).
2. Neu mo truc tiep bang `file://` va trinh duyet chan module/network, hay dung hosting HTTPS.
3. Kiem tra nhan tren dau trang: `ONLINE` neu Firebase Auth ket noi thanh cong.

## Can biet truoc khi cong bo
Day van la ban starter/prototype, chua phai game multiplayer hoan chinh. Dong bo luot sut/thu mon/ket qua tran chua duoc lam day du. Logic MMR, xu, bang xep hang va hang doi hien con chay o client, nen nguoi dung co the gian lan neu mo cong khai.

`database.rules.json` la rules mau cua ban starter, khong nen publish cho game cong khai: quyen ghi phong con rong va diem/xu chua duoc bao ve phia server. Hien Firebase dang o locked mode, nen thao tac Realtime Database se bi tu choi cho den khi co rules phu hop. Khong mo read/write cong khai (`.read: true`, `.write: true`).

Truoc khi mo cong khai can bo sung Cloud Functions/server-authoritative match results, rules gioi han host/guest, chong gian lan, queue transaction va quy trinh season/reward phia server.

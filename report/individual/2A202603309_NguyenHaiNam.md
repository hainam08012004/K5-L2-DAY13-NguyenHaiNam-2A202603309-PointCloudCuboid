# Báo cáo Day 13 — Nguyen Hai Nam, 2A202603309

## 1. Kết luận trước
- Mã số: 2A202603309 · Task: `D13-2A202603309`
- 10 frame: s01f28, s01f54, s02f17, s02f45, s03f06, s03f59, s04f02, s04f43, s05f03, s05f19
- Hệ điều hành: Windows 10 Pro · Trình duyệt: Chrome · CVAT: Server 2.74.1 (UI version: 2.17, chưa nhớ chính xác)
- MSSV bạn ngồi cạnh: không có

Tôi gán tổng cộng 56 cuboid: 53 Car, 1 Truck, 1 Bus, 1 Cyclist. Frame ít nhất là s02f45 (4 cuboid: tôi đã quét quanh xe và chỉ nhìn thấy được 4 vật đủ cơ sở để vẽ, không có thêm vật nào). `selfcheck` cờ 7/56 cuboid, toàn bộ là cờ kích thước (6 cuboid có width ngoài 1,4–2,3 m, 1 cuboid có height 1,00 m ngoài 1,2–2,3 m). Tôi tin nhất là yaw: 53 xe con đều có yaw trong 86–93° hoặc 258–278°, tức song song với làn. Yếu nhất là các xe xa (≥ 25 m, chỉ 87–386 điểm) và đáy cuboid ở nơi mặt đường dốc xuống (z đáy tới −2,4 m).

Cách dùng CVAT:
- Đổi góc nhìn: dùng chuột trái kết hợp chuột phải để xoay và dời khung 3D.
- Vẽ và chỉnh cuboid: căn hộp theo chuột, rồi chỉnh lại bằng cách nhìn ở khung Top và Side.
- Mũi tên hướng: bật ở mục Appearance phía dưới danh sách nhãn, chỉ cần tích vào ô Cuboid orientation.

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ. Ảnh: `t1-<frame>-3d`, `t1-<frame>-top`.

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| s01f28 | Phía trước ở cạnh trên của ảnh; +x chỉ sang trái, +y chỉ xuống dưới | Phẳng | ~30 m | 6 xe con, 1 xe tải | Phía sau có 1 xe con; hai bên không có vật nào | Không có |
| s01f54 | Phía trước ở cạnh trên của ảnh; +x chỉ sang trái, +y chỉ xuống dưới | Phẳng | ~10 m | 7 xe con | Phía sau có 1 xe con; hai bên không có vật nào | Không có |

Chỉ camera cho biết (từ hai frame trên):
1. Màu xe: thấy chắc chắn trên ảnh, point cloud không có màu.
2. Loại xe và đầu, đuôi xe: nhiều trường hợp rõ hơn hẳn so với cụm điểm.
3. Vạch kẻ đường, biển báo, đèn giao thông (đèn hiếm gặp nhưng vẫn có): rõ ràng trên ảnh.

Chỉ LiDAR cho biết:
1. Kích thước thật của xe (dài, rộng, cao theo mét).
2. Dữ liệu 3D nên xoay được nhiều góc nhìn, xem vật từ trên xuống, từ bên cạnh.
3. Khoảng cách tới xe theo mét (camera chỉ thấy xa hay gần), và thấy được cả xe phía sau xe mình như chiếc xe con phía sau ở cả hai frame, trong khi camera phía trước không chụp tới.

Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| s02f17 | Cạnh trên | Không |
| s02f45 | Cạnh trên | Không (chỉ thấy 4 vật đủ cơ sở để vẽ) |
| s03f06 | Cạnh trên | Không |
| s03f59 | Cạnh trên | Không |
| s04f02 | Cạnh trên | Không |
| s04f43 | Cạnh trên | Không |
| s05f03 | Cạnh trên | Không |
| s05f19 | Cạnh trên | Không |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: `t2-a-car`, `t2-b-bus-truck`, `t2-c-ped-cyclist`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | s05f03, 1 | Car | Có | Có: ground_gap −0,05 m | Có | Có: 4,553 × 2,060 × 1,810 m, không bị cờ |
| (b) xe buýt | s03f59, 4 | Bus | Có | Có: ground_gap −0,09 m | Có | Có: 12,558 × 3,011 × 3,585 m, không bị cờ |
| (c) xe hai bánh | s04f43, 4 | Cyclist | Có | Có: ground_gap 0,22 m, trong ngưỡng 0,3 m | Có | Không bị cờ: 1,622 × 0,727 × 1,384 m |

Vòng hiệu chuẩn: chưa tham gia.

Vật bỏ qua vì không đủ cơ sở: ở hầu hết các frame có nhiều cụm điểm, chấm lưa thưa, hình dạng không rõ ràng. Tôi không nhận ra được đó là vật gì nên bỏ qua, không vẽ cuboid (LOW_VISIBILITY). Tôi không ghi lại vị trí cụ thể của từng cụm.

## 4. Bốn hiện tượng chất lượng (Bước 4)
Nguyên nhân ghi là giả thuyết. Frame mượn thì ghi rõ nguồn.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | s05f19, `t4-1-bong-che` | LiDAR đặt một chỗ trên nóc xe nên tia không tới được mặt khuất của xe | Không thấy vật nào bị vật khác che rõ ràng; ảnh s05f19 là hai xe đứng song song. Mỗi xe chỉ có điểm ở mặt hướng về LiDAR, tức chỉ bị che khuất ở một góc nhìn | Hộp vẫn bao cả phần xe suy luận được, không chỉ phần có điểm; bật Occluded khi xe bị vật khác che |
| 2. Thưa ở xa | s03f59, idx 5 (37,4 m, 87 điểm), `t4-2-thua-o-xa` | Tia LiDAR toả ra nên càng xa càng thưa | Xe chỉ còn vài chục điểm, hình dạng mờ | Vẫn đủ cơ sở (thấy khoảng 15–20% thể tích) nên tôi vẫn vẽ cuboid, đặt kích thước theo bảng 4.3 |
| 3. Phản xạ thấp / ít điểm bất thường | s04f02, `t4-3-phan-xa-thap` | Có thể do xe màu tối hoặc phần kính phản xạ kém | Hầu hết các xe này chỉ ít điểm hơn một chút so với xe cùng tầm, không chênh nhiều | Ghi là giả thuyết, không khẳng định; vẫn vẽ cuboid theo kích thước hợp lý |
| 4. Điểm lạ | s02f17, `t4-4-diem-la` | Có thể là nhiễu hoặc phản xạ từ lề đường, bụi cây | Vài điểm lẻ ở ven đường, không đáng kể | Không gán các điểm này thành vật, không vẽ cuboid |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy từ `submission/D13-2A202603309-bangA.csv`; số điểm lấy từ cột `points_in` của `-tukiem.csv`. Mặt đường khoảng −1,7 m: z đáy lệch hơn 0,3 m là lơ lửng hoặc chìm.

| Cuboid (frame, idx, class) | z | h | z đáy = z − h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét |
|---|---|---|---|---|---|---|---|
| s05f03, 1, Car (gần nhất) | −0,932 m | 1,810 m | −1,84 m | 3,39 m | 3,51 m | 271,2° | Chạm đường (lệch 0,14 m so với −1,7 m; ground_gap −0,05 m) |
| s03f59, 5, Car (xa nhất) | −1,134 m | 1,741 m | −2,00 m | 37,37 m | 37,38 m | 273,4° | Lệch 0,30 m so với −1,7 m, nhưng ground_gap chỉ −0,15 m so với mặt đường cục bộ: mặt đường ở xa thấp hơn |
| s04f43, 5, Car | −1,111 m | 1,000 m | −1,61 m | 26,20 m | 26,24 m | 266,5° | Bị cờ height 1,00 m; ground_gap 0,32 m > 0,3 m: đáy lơ lửng, hợp lý với một cuboid quá thấp. Tôi giữ nguyên cuboid này. |

(a) Cuboid gần nhất là s05f03 idx 1: dist_m 3,39 m, r 3,51 m. Xa nhất là s03f59 idx 5: dist_m 37,37 m, r 37,38 m. r lớn hơn dist_m vì tính thêm z (z lệch khoảng −1 m so với LiDAR; gần thì chênh lớn, xa thì gần như bằng nhau).

(b) Cyclist (s04f43, 4): l 1,622 m, w 0,727 m, h 1,384 m. Đây là xe máy có người; bảng 4.3 ghi 1,8–2,3 × 0,70–0,95 × 1,40–1,80 m. Chiều rộng nằm trong khoảng; chiều dài ngắn hơn khoảng khoảng 0,18 m và chiều cao thấp hơn một chút (0,016 m). Với xe con (53 xe), trung bình l 4,56 m, w 1,97 m, h 1,64 m. Các chiều ngoài khoảng Car: width 6 xe (2,30–2,54 m, nặng nhất s03f06 idx 4 là 2,54 m, có thể do gộp cả gương hoặc lấy dư mép) và height 1 xe (s04f43 idx 5, 1,00 m, có thể do vật bị che nên chỉ thấy phần thấp).

(c) Xe cùng chiều phía trước: s01f54 idx 6 (y = −9,78 m), yaw 268,4°. Xe ngược chiều: s01f28 idx 4, yaw 90,2°. Cả hai gần 270° và 90° như kỳ vọng. Toàn bộ: 40 xe con có yaw 257,9–278,3° (trung bình 270,4°) và 13 xe có yaw 86,2–92,9° (trung bình 89,6°). Xe ngược chiều nằm ở x dương (3,7–16,8 m). Chiều phía trước đã đối chiếu với ảnh `t1-*-top`: phía trước ở cạnh trên của ảnh.

Mật độ theo khoảng cách (4 cuboid ở các `dist_m` khác nhau):

| Cuboid (frame, idx, class) | dist_m | Số điểm (`points_in`) |
|---|---|---|
| s05f03, 1, Car | 3,4 m | 5056 |
| s01f54, 5, Car | 9,4 m | 1275 |
| s02f45, 2, Car | 21,7 m | 256 |
| s03f59, 5, Car | 37,4 m | 87 |

Quy luật: xa gấp đôi thì số điểm còn khoảng 1/3 (hồi quy log–log trên 53 xe con cho số mũ ≈ −1,6). Theo bin trung bình trên xe con của tôi: 0–10 m có 2186 điểm (18 xe), 10–20 m có 765 (24 xe), 20–30 m có 279 (8 xe), 30–40 m có 103 (3 xe, mẫu nhỏ). So với slide (1968 / 718 / 214 / 72 điểm), số của tôi cao hơn khoảng 7–43% ở từng bin nhưng cùng quy luật, mỗi bin xa hơn thì giảm khoảng 2,7–2,9 lần. Tôi không có xe con ở 60–80 m nên không so được bin 19 điểm.

Tự kiểm: hai cuboid đã sửa sau `selfcheck`: s04f43 idx 3 (thu hẹp chiều rộng cho sát cụm điểm) và s02f17 idx 5, 6 (kéo hộp lên cho đáy chạm đường, trước đó bị cờ chìm). Cảnh báo giữ nguyên: 6 xe con có width 2,30–2,54 m, vì điểm sát kín hai bên hộp, có thể là SUV hoặc van; s04f43 idx 5 (height 1,00 m) cũng giữ nguyên.

Đổi kiểm: không có (không đối chiếu chéo với bạn nào).

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
(a) Model điều khiển xe cần biết vật cách bao nhiêu mét và to bao nhiêu để phanh hoặc đánh lái, nên nhãn 3D đo bằng mét trong hệ toạ độ xe chứ không bằng pixel (pixel đổi theo tiêu cự và khoảng cách). Vật thưa điểm (87 điểm ở 37 m so với 5056 điểm ở 3 m) cần quy tắc riêng vì nếu mọi người tự đoán kích thước và hướng thì nhãn sẽ nhiễu đúng ở những vật model khó học nhất.

(b) Dùng AI: có.
- Công cụ: Claude Code.
- Câu hỏi chính: cài môi trường, chạy các lệnh `lab.py`, cách dùng CVAT, hệ trục VF và yaw. Ở phần cuối, Claude hỏi tôi từng mục rồi ghi lại câu trả lời của tôi vào báo cáo.
- Cách dùng kết quả: tôi tự vẽ toàn bộ cuboid; các nội dung quan sát trong báo cáo là câu trả lời của tôi.

(c) Điều còn chưa chắc: class của một số xe to; kích thước các xe ở xa; tôi không tìm được ca bóng che điển hình trong frame của mình.

# Hệ Thống Server (HX) – Chức năng & Hướng dẫn sử dụng

Bản ghi lại toàn bộ chức năng của addon *He Thong Server* (Behavior Pack 3.1.12, Resource Pack 3.0.1), gồm danh sách lệnh, cách dùng từng module và các lưu ý khi vận hành.

# Download:
https://link-hub.net/11304559/QHxT4KIihQSM
or
Find ServerSystem | @Zaft
https://overlix.net/app?s=decoration_shop&nav=1&sec=addons

## 1. Cài đặt & quy ước chung

* Addon gồm 2 gói: **HeThong-B** (Behavior Pack, chứa toàn bộ script) và **HeThong-R** (Resource Pack, chứa giao diện chest/HUD và texture). Cần bật **cả hai** cho cùng một world.
* Gói dùng Script API bản **beta**, nên world phải bật thử nghiệm *Beta APIs*. Yêu cầu phiên bản game từ 1.26.0 trở lên.
* Mọi lệnh có dạng `/hx:<tên>`.
* **Admin** là người chơi thoả một trong các điều kiện: là op, có tag `admin`, hoặc có tag `zone_admin`. Cấp quyền bằng `/tag <tên> add admin`.
* Các lệnh admin chỉ hiện với op (quyền GameDirectors) và bên trong còn kiểm tra lại quyền admin.
* Dữ liệu (tiền, rank, crew, shop, zone...) lưu trong dữ liệu world (Dynamic Property) và tự ghi định kỳ, nên vẫn còn sau khi khởi động lại.

## 2. Lệnh dành cho người chơi

| Lệnh | Chức năng |
| :--- | :--- |
| `/hx:menu` | Mở menu chính |
| `/hx:stats` | Xem chỉ số của bạn (máu, giáp, sát thương...) |
| `/hx:panel` | Bật/tắt bảng thông tin bên phải màn hình |
| `/hx:bal` | Xem số dư |
| `/hx:wallet` | Mở ví tiền |
| `/hx:pay <người> <số> [tiền tệ]` | Chuyển tiền cho người khác |
| `/hx:withdraw <số> [tiền tệ]` | Rút tiền thành séc (vật phẩm) |
| `/hx:shop` | Mở cửa hàng |
| `/hx:ah` | Mở Chợ Đấu Giá |
| `/hx:crew` | Mở menu Crew |
| `/hx:cc` | Bật/tắt chat riêng của Crew |
| `/hx:warp [tên]` | Dịch chuyển tới warp (không nhập tên = mở menu) |
| `/hx:warps` | Danh sách warp |
| `/hx:mv [id]` | Mở menu Multiverse hoặc đi tới thế giới theo id/tên |
| `/hx:mvback` | Quay về vị trí trước lần dịch chuyển cuối |
| `/hx:multi [block\|kill\|list\|reset] [giá trị] [người chơi]` | Xem hệ số nhân của bạn (đặt thì cần admin) |
| `/hx:tuchetao [list]` | Bật/tắt tự chế tạo, `list` xem công thức đã học |
| `/hx:placeholder [tên]` | Xem danh sách placeholder và giá trị của bạn |
| `/hx:var <get\|list> ...` | Xem biến (xem mục 5) |
| `/hx:vget <tên biến> [người chơi]` | Xem một biến |
| `/hx:vmenu` | Mở menu nhập biến bằng form |

## 3. Lệnh dành cho admin

| Lệnh | Chức năng |
| :--- | :--- |
| `/hx:admin` | Bảng quản trị tổng |
| `/hx:eco` | Quản lý tiền tệ |
| `/hx:rank`, `/hx:setrank <người> <id\|none>` | Quản lý rank, gán rank |
| `/hx:crewconfig` | Cấu hình Crew |
| `/hx:paneledit` | Chỉnh bảng thông tin |
| `/hx:float` | Chữ lơ lửng và bảng xếp hạng |
| `/hx:shopedit`, `/hx:shopui [form\|chest]` | Chỉnh shop, chọn giao diện /shop |
| `/hx:manager` | Quản lý tất cả shop NPC (Shopkeeper) |
| `/hx:setwarp <tên>`, `/hx:delwarp <tên>`, `/hx:warpadmin` | Tạo, xoá, quản lý warp |
| `/hx:mvadmin` | Quản lý Multiverse |
| `/hx:zone`, `/hx:zonetool [clear\|menu\|info]` | Quản lý Zone, nhận Rìu Chọn Vùng |
| `/hx:mine` | Quản lý khu Mine |
| `/hx:cm` | Quản lý rule Custom Mining |
| `/hx:itemedit` | Chỉnh vật phẩm đang cầm |
| `/hx:enchant <id> <cấp>` | Thêm custom enchant lên vật phẩm đang cầm |
| `/hx:attr` | Quản lý thuộc tính |
| `/hx:congthuc`, `/hx:sachct <tên>` | Quản lý công thức tự chế tạo, lấy Sách Công Thức |
| `/hx:vset`, `/hx:vadd`, `/hx:vdel` | Đặt, cộng, xoá biến |
| `/hx:makechest` (hoặc `/hx:mk`, `/hx:makerchest`) | Mở menu quản lý Chest Form |
| `/hx:chestfix scan\|report\|shift <số\|auto\|default>\|reset` | Quét và sửa lỗi icon trong Chest UI |

## 4. Chức năng chi tiết từng module

### 4.1 Tiền tệ (Economy)
* Hỗ trợ **nhiều loại tiền tệ**. Mỗi loại có tên, ký hiệu, màu, số dư khởi đầu, giới hạn tối đa và số chữ số thập phân (1 đến 4).
* Số dư lưu theo ID người chơi nên xem được cả khi họ offline. Mỗi loại tiền được phản chiếu vào scoreboard `hx_<id>`.
* Nhập số tiền có thể dùng hậu tố `K`, `M`, `B`, `T`, ví dụ `5K`, `1.5M`.
* Admin quản lý bằng `/hx:eco`: thêm, sửa, xoá tiền tệ, đặt tiền mặc định.

### 4.2 Rank
* Rank có chữ, màu, vị trí hiển thị (trên đầu, trước tên hoặc sau tên) và định dạng chat riêng.
* Người chơi nhận rank qua tag `rank_<id>`. Nếu có nhiều rank thì dùng rank ưu tiên cao nhất.

### 4.3 Crew (nhóm / bang hội)
* Tạo crew, mời thành viên, phân vai trò, quỹ chung, home của crew.
* Bật/tắt đánh nhau nội bộ, chat riêng (`/hx:cc`) và bảng xếp hạng crew.

### 4.4 Bảng thông tin (HUD) & Placeholder
* Bảng hiển thị bên phải màn hình, admin sửa tiêu đề và từng dòng bằng `/hx:paneledit`; người chơi tự bật/tắt bằng `/hx:panel`.
* Placeholder dùng được trong bảng, lệnh ItemUse, chữ lơ lửng:
  * Thông tin người chơi: `{name}` `{rank}` `{crew}` `{hp}` `{maxhp}` `{armor}` `{kills}` `{deaths}` `{playtime}`
  * Tiền: `{bal}` (tiền mặc định), `{bal:id}` (tiền theo id)
  * Vị trí & thời gian: `{x}` `{y}` `{z}` `{dim}` `{time}` `{online}`
  * Scoreboard: `{score:tên_objective}`
  * Hệ số nhân: `{multi_block}` `{multi_kill}`
  * Biến: `{var:tên}` (biến world), `{pvar:tên}` (biến của người đang xem)
* Dùng `/hx:placeholder` để xem toàn bộ placeholder và thử văn bản, ví dụ `/hx:placeholder "Xin chào {name}"`.

### 4.5 Chữ lơ lửng & Leaderboard (Float)
* Đặt chữ tại tọa độ bất kỳ, tự cập nhật. Có hai loại: **text** (chữ tĩnh) và **top** (bảng xếp hạng).
* Với text có placeholder, giá trị lấy theo người gần nhất, nên khuyên dùng chữ tĩnh.

### 4.6 Shop
* Có danh mục và vật phẩm, giá **mua** và **bán** theo tiền tệ tuỳ chọn; admin chỉnh ngay trong game (`/hx:shopedit`).
* Giao diện `/shop` chuyển được giữa **Form UI** (mặc định) và **Chest UI** bằng `/hx:shopui form|chest`.

### 4.7 Shopkeeper (shop NPC dạng rương)
* Cửa hàng NPC, hộp thư, **Balo di động** (vật phẩm mở một kho chứa mang theo người) và quản lý kho.
* `/hx:manager` xem và quản lý mọi shop đã tạo. `/hx:migrate_entities` gộp các entity kho cũ để tối ưu 255 ô.
* Icon vật phẩm trong Chest UI bị lệch thì dùng `/hx:chestfix` hoặc `/scriptevent shop:shift <số|auto|default>`.

### 4.8 Chợ Đấu Giá (Auction House)
* Người chơi đăng bán vật phẩm, người khác duyệt chợ nhiều trang, tìm theo tên, đổi cách sắp xếp (mới nhất, cũ nhất, giá cao nhất, giá thấp nhất).
* **Quản lý kho hàng** gồm: huỷ vật phẩm đang bán, nhận lại vật phẩm hết hạn, **nhận tiền** từ đơn đã bán. Người bán được báo khi có người mua; ai còn tiền chưa nhận sẽ được nhắc khi vào game.
* Giá nhập theo ô nhập giá, hiểu các đơn vị như `500`, `5K`, `1.5M`.
* Cấm bán: Shulker Box, Bundle, Banner và vật phẩm có cấp phù phép bất hợp pháp.
* Có **6 ngôn ngữ**: Tiếng Việt, English, Español, Bahasa Indonesia, Português, Filipino. Ngôn ngữ lưu bằng tag `lang_<mã>`; lần đầu mở sẽ hỏi chọn ngôn ngữ.
* Có giao diện sáng và giao diện đen (tag `black_theme`).
* Admin có thể cấm một người chơi, hoặc tắt toàn bộ Chợ Đấu Giá.
* `/hx:makechest` mở trình tạo Chest Form tuỳ chỉnh.

### 4.9 Multiverse
* Nhiều "thế giới" (điểm đến) trong một server. Mỗi thế giới có tên, chiều không gian (`overworld`, `nether`, `the_end` hoặc chiều tuỳ chỉnh) và tọa độ đến.
* Tuỳ chọn: tag yêu cầu, chỉ admin, ẩn khỏi menu, phí dịch chuyển, ép chế độ chơi khi vào.
* Người chơi dùng `/hx:mv`, `/hx:mv <id>`, `/hx:mvback`. Admin dùng `/hx:mvadmin`.

### 4.10 Warp
* Điểm dịch chuyển công khai. Admin tạo bằng `/hx:setwarp <tên>` tại chỗ đang đứng, xoá bằng `/hx:delwarp`.
* `/hx:warpadmin` cho phép đặt warp chỉ-admin, yêu cầu tag, đặt lại vị trí và xoá.

### 4.11 Zone (khu vực) & Khu Mine
* **Khu an toàn**: vùng hình hộp 3D; mỗi vùng có nhiều công tắc "cho phép" như đặt/phá block, PvP, đánh mob, kỹ năng, sinh quái, bàn chế tạo, kho chứa, cửa, item frame, vụ nổ, lửa lan...
* **Zone cha / con**: zone con ghi đè zone cha, quyền tính theo zone nhỏ nhất chứa vị trí đó. **Global Area** phủ cả một chiều không gian.
* **Block ngoại lệ**: mỗi zone có danh sách block luôn được ĐẶT / PHÁ / DÙNG.
* **Khối tạm**: block người chơi đặt trong zone tự biến mất sau N giây (mặc định 300 giây).
* **Khu Mine**: mỏ tự làm mới theo chu kỳ hoặc khi đã đào quá X%, đẩy người chơi lên mặt mỏ trước khi làm mới và báo đếm ngược.
* **Rìu Chọn Vùng** (`/hx:zonetool`, chỉ admin): đào một block để đặt Pos1, chuột phải vào block để đặt Pos2, ngồi + chuột phải để mở menu tạo Zone hoặc Mine. `clear` xoá vùng chọn, `info` xem toạ độ.

### 4.12 Custom Mining
* Admin tạo **rule** gồm: tên, regex khớp block, và phần thưởng sau khi đào (cộng tiền, thêm vật phẩm vào túi, thêm vật phẩm rơi, xoá đồ rơi gốc, đổi block).
* Công cụ khai báo khả năng đào bằng lore, ví dụ:
  ```text
  Có Thể Đào:
   <Tên rule> <Số lượng nhận được>
  ```
* Trong Item Edit có mục "Thêm rule Custom Mining có sẵn" để gắn rule vào công cụ nhanh.
* Enchant **Fortune Block** và **Multi** nhân số lượng nhận được.

### 4.13 Multi (hệ số nhân)
* **block**: nhân số lượng nhận khi đào Custom Mining. **kill**: nhân vật phẩm rơi khi giết quái.
* Có giá trị **mặc định server** và giá trị **riêng** từng người chơi. Cho phép số thập phân (`1.5` nhân 1.5 lần, phần lẻ làm tròn ngẫu nhiên theo xác suất), giới hạn từ `0` đến `100`.
* Ví dụ: `/hx:multi block 2` (đặt mặc định), `/hx:multi block 2 Zaft` (riêng Zaft), `/hx:multi block reset Zaft` (gỡ riêng).

### 4.14 Tự chế tạo (nén vật phẩm)
* Công thức dạng `64 Đá -> 1 Đá 2`, có thể nối nhiều bậc liên hoàn.
* Người chơi phải **học** công thức bằng **Sách Công Thức** (admin lấy bằng `/hx:sachct <tên>`), rồi bật/tắt bằng `/hx:tuchetao`. Khi nhận vật phẩm từ Custom Mining, đủ số lượng sẽ tự đổi sang bậc cao hơn.
* Vật phẩm khớp nhau theo loại, tên và lore.

### 4.15 Máu ảo, Giáp, Sát thương, Thuộc tính
* Máu thật luôn là 20; máu hiển thị tính theo tỉ lệ nhân với **Máu tối đa**.
* Thuộc tính: Máu, Giáp, Sát thương, Sát thương %, Bạo kích, Sát thương bạo kích, Hút máu, Hồi máu, Tốc độ, Né tránh.
* Cộng từ giá trị gốc (admin chỉnh), dòng lore trên tay và 4 món giáp, cùng custom enchant. Lore viết dạng `Sát thương: +10`, `Giáp: +5`, `Bạo kích: +15%`.

### 4.16 Custom Enchant
* Lưu dưới dạng dòng lore `✦ Tên Cấp`. Thêm bằng Item Edit hoặc `/hx:enchant <id> <cấp>`.
* **Vũ khí**: Khát Máu, Chí Mạng, Độc Tố, Héo Úa, Đóng Băng, Sấm Sét, Hỏa Ngục, Hất Tung.
* **Giáp**: Máu Trâu, Thép Cứng, Nhanh Nhẹn, Né Tránh, Hồi Phục, Dạ Nhãn, Chống Cháy.
* **Công cụ**: Đào Hầm, Thần Tốc, Fortune Block, Tài Lộc.

### 4.17 Item Edit & ItemUse
Mở bằng `/hx:itemedit` khi đang cầm vật phẩm. Các mục chính: đổi tên; sửa lore (toàn bộ hoặc từng dòng); enchant vanilla (cấp tự giới hạn theo tối đa của loại) và enchant tuỳ chỉnh; thuộc tính; số lượng và độ bền; khoá ô, giữ khi chết, giới hạn block được đặt/phá; thêm rule Custom Mining; **ItemUse**; lưu và lấy vật phẩm từ **thư viện mẫu**, tặng người chơi; tạo vật phẩm theo ID.

**ItemUse** — chạy hành động khi người chơi dùng vật phẩm (chuột phải):
* **Lệnh**: nhiều lệnh cách nhau `&`, không cần dấu `/`, người dùng là `@s`, dùng được placeholder.
* **Biến nhận khi dùng**: dạng `set|add <tên biến> <giá trị>`, nhiều mục cách nhau `&`. Ví dụ: `add player.bal.coin 10 & set player.multi.block 2`.
* Công tắc **-1 vật phẩm** sau khi dùng (chỉ trừ khi có ít nhất một lệnh hoặc biến chạy thành công).
* Cấu hình lưu trong world; trên vật phẩm chỉ có một dòng lore xám `[U:mã]`. **Đừng xoá dòng này** nếu muốn giữ ItemUse. Các vật phẩm cùng mã dùng chung cấu hình.

## 5. Hệ thống Biến (Var)

Biến có hai phạm vi: **world** (dùng chung) và **player** (riêng từng người).

**Biến có sẵn**
* `world.multi.block`, `world.multi.kill`: Multi mặc định của server.
* `player.bal` và `player.bal.<id tiền tệ>`: số dư (cho phép số thập phân).
* `player.multi.block`, `player.multi.kill`: Multi riêng của người chơi (`set ... reset` để về mặc định).

**Biến tự tạo**: `world.<tên>` và `player.<tên>`, tên gồm `a-z`, `0-9`, `_`, tối đa 24 ký tự; giá trị là số hoặc chữ (tối đa 64 ký tự). Giới hạn 100 biến world và 50 biến mỗi người chơi.

**Cách dùng**

| Mục đích | Lệnh |
| :--- | :--- |
| Đặt giá trị | `/hx:vset player.multi.block 1` hoặc `/hx:vset player.bal.coin 100 Zaft` |
| Cộng (số âm = trừ) | `/hx:vadd player.bal.coin 10.25` |
| Xem | `/hx:vget world.multi.block` |
| Xoá biến tự tạo / gỡ Multi riêng | `/hx:vdel world.event` |
| Nhập bằng form | `/hx:vmenu` hoặc `/hx:var menu` |
| Dạng một lệnh | `/hx:var set "player.multi.block 1 @s"` |

* Ai cũng xem được biến của mình và biến world. Đặt, cộng, xoá, hay xem của người khác chỉ dành cho **admin**.
* Người chơi có thể ghi `@s`, `@me` hoặc `me` thay cho tên của chính mình.
* Dùng biến trong chữ: `{var:tên}` (biến world tự tạo) và `{pvar:tên}` (biến player của người đang xem).

## 6. Hướng dẫn nhanh: dựng server từ đầu

1. Bật cả BP và RP, bật Beta APIs, vào world.
2. Tự cấp quyền admin: `/tag @s add admin` (hoặc dùng tài khoản op).
3. `/hx:eco` để chọn tiền tệ, số dư khởi đầu. `/hx:rank` để tạo rank, `/hx:setrank <người> <id>` để gán.
4. `/hx:zonetool` lấy rìu, chọn Pos1/Pos2, ngồi + chuột phải để tạo **khu an toàn** quanh spawn.
5. Tạo khu đào: chọn vùng mỏ, tạo **Khu Mine** làm zone con của khu an toàn; tạo rule bằng `/hx:cm` rồi gắn lore "Có Thể Đào" lên cúp qua `/hx:itemedit`.
6. `/hx:setwarp spawn` và các warp khác; `/hx:mvadmin` nếu có nhiều thế giới.
7. `/hx:shopedit` dựng cửa hàng; `/hx:paneledit` chỉnh bảng thông tin; `/hx:float` đặt bảng xếp hạng.
8. Mở `/hx:ah` lần đầu để chọn ngôn ngữ, thử đăng bán một vật phẩm.

## 7. Lưu ý & xử lý sự cố

* **Lệnh báo "Syntax error: Unexpected ..."**: game từ chối lệnh có quá nhiều tham số tuỳ chọn. Hãy dùng các lệnh ngắn (`/hx:vset`, `/hx:vadd`, ...) hoặc form `/hx:vmenu`.
* **Menu không hiện khi vừa gõ lệnh**: đóng khung chat, form sẽ hiện ra ngay sau đó.
* **ItemUse không lưu được trên vật phẩm xếp chồng**: đã xử lý bằng cách lưu cấu hình trong world, chỉ cần giữ dòng lore `[U:mã]`.
* **Texture/icon không hiện**: gỡ gói RP cũ khỏi world rồi thêm lại; kiểm tra RP đang là 3.0.1 và BP là 3.1.12.
* **Cờ Philippines** (`textures/flag/ph.png`) là hình vẽ đơn giản; có thể thay bằng ảnh cờ chuẩn cùng tên.
* Sau mỗi lần cập nhật addon, nên khởi động lại world/server để đảm bảo dữ liệu được ghi đầy đủ.

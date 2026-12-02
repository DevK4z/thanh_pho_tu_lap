# Thành Phố Tự Thân

Mini app cho CLB rèn luyện kỷ luật tự thân và khả năng tập trung sâu, trình bày như một game xây thành phố đẳng cự.

## Tính năng

- Đăng nhập bằng Google, Facebook hoặc tài khoản khách (chỉ cần nhập tên).
- Chọn lập nhóm mới hoặc tham gia nhóm có sẵn (nút tham gia bị khóa khi chưa có nhóm nào). Người lập nhóm là trưởng nhóm, có tab Quản trị. Đổi nhóm bất kỳ lúc nào; tiến độ ở mỗi nhóm được giữ lại.
- Đăng ký phiên tập trung (đọc sách giấy, học sâu trên máy, viết, vận động, chăm cây) với thời gian tối thiểu 5–180 phút.
- **Chống gian lận (phiên trên máy: học sâu, viết):** phiên chạy ở chế độ toàn màn hình. Đổi tab, thu nhỏ trình duyệt, click ra ngoài cửa sổ hoặc thoát toàn màn hình (kể cả bấm Escape) quá 3 giây là phiên thất bại và chuỗi về 0; quay lại kịp thì chỉ ghi cảnh báo. Có câu hỏi kiểm tra hiện diện ngẫu nhiên và câu hỏi xác nhận sau phiên. Hoạt động ngoài màn hình (đọc sách giấy, vận động, chăm cây) không giám sát rời màn hình vì người dùng cất máy đi; cuối phiên phải trả lời câu hỏi và xác nhận đã làm đủ thời gian. Dừng giữa chừng ở bất kỳ hoạt động nào cũng là thất bại và mất chuỗi.
- **Phần thưởng:** mỗi phiên hoàn thành nhận một công trình (cam kết càng lâu công trình càng hiếm), mạ vàng nếu điểm tập trung từ 85. Chuỗi phiên thành công liên tiếp được theo dõi làm thành tích.
- **Tài khoản khách vào thẳng nhóm riêng:** đăng nhập khách là vào ngay thành phố trong nhóm riêng của mình, không cần mã mời, không bắt buộc mã cá nhân. Nhóm riêng không nhận thành viên, không hiện trong xếp hạng của người khác, danh sách nhóm của quản trị viên và báo cáo nghiên cứu. Có mã mời của lớp thì bấm “Đổi nhóm” để vào nhóm lớp; màn chọn nhóm có nút quay lại nhóm riêng.
- **Vào nhóm bằng mã mời:** mặc định chỉ quản trị viên ứng dụng lập nhóm (`GROUP_CREATION=admin`), học sinh vào bằng mã mời 6 ký tự do trưởng nhóm gửi; người thường không thấy danh sách nhóm, bảng xếp hạng ẩn tên nhóm khác. Đặt `GROUP_CREATION=open` nếu muốn ai cũng lập được nhóm.
- **Mã cá nhân:** bắt buộc khi tạo nhà trong nhóm (ví dụ `T0-015`), không trùng trong một nhóm, trưởng nhóm sửa được; đi kèm mọi bản xuất dữ liệu để ghép với phiếu khảo sát.
- **Chấm kết quả thay vì chấm thời gian (phiên trên máy):** đăng ký phiên phải ghi mục tiêu; cuối phiên bắt buộc nộp kết quả (ảnh chụp, ảnh màn hình dán bằng Ctrl+V, hoặc đoạn đã viết). Gemini đối chiếu với mục tiêu và xem lượng việc có tương xứng với số phút (ví dụ 45 phút viết luận mà chỉ 2 câu thì đánh dấu đáng ngờ), nộp lại tối đa 3 lần. Kết quả đạt thì phiên được xác minh; đáng ngờ hoặc chưa chấm được thì trưởng nhóm duyệt. Câu hỏi nhớ lại hôm sau dựa cả vào kết quả đã nộp.
- **Hai chế độ học trên máy:** "Học trên máy" được mở tài liệu, Word, PDF, có câu kiểm tra hiện diện ngẫu nhiên (máy kêu, tab nhấp nháy, thông báo hệ thống, trả lời trong 90 giây); "Tập trung tuyệt đối" chạy toàn màn hình, chỉ dùng khi học ngay trong web.
- **Sao lưu tự động:** workflow `backup.yml` chạy mỗi đêm, tải dữ liệu bằng khóa `BACKUP_KEY`, nén và mã hóa AES-256 bằng `BACKUP_PASSPHRASE`, lưu làm artifact 30 ngày. Cần đặt `BACKUP_KEY` (từ 24 ký tự) ở Render và cùng giá trị trong GitHub Secrets, thêm secret `BACKUP_PASSPHRASE`. Giải mã: `openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 -pass pass:'MẬT_KHẨU' -in sao-luu-NGAY.json.gz.enc | gunzip > du-lieu.json`. Ảnh hiện trường không nằm trong bản sao lưu.
- **Sao lưu thủ công:** trang Báo cáo có nút "Tải toàn bộ dữ liệu (JSON)". Gói miễn phí của Neon không xóa dữ liệu nhưng chỉ giữ lịch sử khôi phục 6 giờ, nên tải về định kỳ và lưu ở nơi riêng tư (không đưa lên repo công khai). API tự gọi `/health` qua địa chỉ công khai mỗi 10 phút để server Render miễn phí không ngủ ([apps/api/src/keepalive.ts](apps/api/src/keepalive.ts)); tự bật khi chạy trên Render nhờ biến `RENDER_EXTERNAL_URL`, đặt `KEEPALIVE_URL=off` để tắt. Workflow `keepalive.yml` chỉ là lớp dự phòng vì GitHub thực tế chỉ chạy lịch vài tiếng một lần.
- **Ảnh hiện trường (vận động, chăm cây):** ảnh lúc bắt đầu (5 phút đầu) và lúc kết thúc: hết giờ, mã xác thực tự hiện ra và phải chụp ảnh có mã trong 3 phút (tính theo giờ máy chủ), giờ do máy chủ ghi, vị trí làm tròn khoảng 100 m nếu được phép. Có ảnh bắt đầu và Gemini xác nhận mã trong ảnh kết thúc thì xác minh tự động; còn lại trưởng nhóm duyệt Đạt/Không đạt trong tab Quản trị. Ảnh tự xóa sau 45 ngày. Khi mở camera, giám sát giữ ứng dụng mở tạm ngưng tối đa 2 phút.
- **Bắt buộc mã cá nhân trước khi bắt đầu phiên**, để không có phiên nào thiếu mã ghép với phiếu khảo sát.
- **Giám sát phiên đọc sách, chăm cây:** giữ ứng dụng mở và màn hình sáng; thoát ứng dụng, đổi tab, tắt màn hình quá 3 giây hoặc đóng trang là thất bại. Cách này không cần toàn màn hình nên chạy được trên iPhone. Vận động không giám sát (cất máy), chỉ dựa vào ảnh bằng chứng.
- **Ba lớp bằng chứng:** (1) cuối phiên nhận mã thử thách ngẫu nhiên (đọc sách kèm số trang), viết ra giấy và chụp trong 2 phút, Gemini kiểm tra ảnh, ứng dụng không lưu ảnh; (2) hôm sau Gemini hỏi lại một chi tiết về điều đã khai, phải trả lời trước khi bắt đầu phiên mới; (3) trưởng nhóm bốc thăm 1–2 phiên mỗi tuần của mỗi người để hỏi trực tiếp tại buổi sinh hoạt.
- **Chưa xác minh** (phiên ngoài màn hình không có ảnh khớp, phiên trên máy dưới 70 điểm tập trung): vẫn nhận công trình, nhưng số phút không tính vào giai đoạn nhà và không có điểm nhóm. Độ tin cậy = 40% phiên có xác minh + 30% nhớ lại khớp + 30% kiểm tra trực tiếp khớp, trừ 15 điểm mỗi lần không khớp.
- **Nhiệm vụ trong ngày** (tab Nhiệm vụ): danh sách việc đột xuất theo ngày với phân loại, độ ưu tiên, ghi chú; chuyển nhanh hôm qua, hôm nay, ngày mai hoặc chọn ngày; vòng tiến độ, phân bổ độ ưu tiên, thống kê 7 ngày và chuỗi ngày làm xong hết việc. Linh vật (mèo, cây anh đào, gà con, hũ sao) lớn qua 6 giai đoạn theo tỷ lệ việc đã xong. Dời việc chưa xong sang ngày khác, xóa có hoàn tác. Việc gắn với tài khoản, không theo nhóm, không tính vào thành phố hay điểm nhóm.
- Mỗi thành viên có thành phố riêng; theo dõi chuỗi hiện tại, chuỗi dài nhất, số phiên thành công/thất bại.
- Bảng cá nhân, bảng cả nhóm (đánh giá hiệu quả chương trình), quản trị nhóm (từng thành viên, nhật ký, ngân hàng câu hỏi, xuất CSV).
- **Báo cáo cho quản trị viên ứng dụng** (trang `#bao-cao`): tỷ lệ hoàn thành, tỷ lệ bỏ cuộc và tỷ lệ thời gian hoàn thành trên thời gian đăng ký của từng người ở mọi nhóm; lọc theo 7/30/90 ngày, theo nhóm, xuất CSV. Quản trị viên là người đăng nhập **Google** bằng email nằm trong biến `ADMIN_EMAILS` của API (đăng nhập Facebook chỉ lấy tên và ảnh nên không có email, và không thể là quản trị viên). Quản trị viên có quyền trưởng nhóm ở mọi nhóm, và có thêm **công cụ thử nghiệm** trong tab Quản trị để cấp phần thưởng công trình (chọn hạng, số lượng, mạ vàng) cho bất kỳ thành viên nào.

## Kiến trúc

```text
apps/web         React 19 + Vite + TypeScript + Tailwind CSS 4 + TanStack Query
apps/api         Node.js REST API: Fastify 5 + Drizzle ORM + PostgreSQL (PGlite khi phát triển)
packages/shared  Hằng số game, kiểu dữ liệu API, công thức tính điểm (dùng chung web và API)
legacy/          Bản cũ một file HTML (tham khảo, có thể xóa)
```

**Máy chủ là nơi quyết định điểm số.** Trình duyệt chỉ báo những gì nó đo được (thời gian rời trang, số lần rời trang, câu trả lời, tự đánh giá). Máy chủ:

- giữ giờ bắt đầu phiên và từ chối hoàn thành trước khi hết thời gian cam kết;
- phát câu hỏi đã xáo phương án và **không bao giờ gửi đáp án** xuống trình duyệt, tự chấm đúng/sai;
- tự tính điểm tập trung, phần thưởng, hạng công trình; kiểm tra công trình được đặt có đúng hạng phần thưởng;
- tự tính chuỗi và phần thưởng; phiên thất bại đưa chuỗi về 0;
- mỗi người chỉ có một phiên đang chạy (ràng buộc trong database);
- mỗi khi phiên kết thúc, ghi một dòng `admin_report` vào log máy chủ (tỷ lệ hoàn thành, số lần thất bại, chuỗi, tài nguyên). Phía trình duyệt, `sendDataToAdmin` trong [apps/web/src/lib/adminReport.ts](apps/web/src/lib/adminReport.ts) in cùng bản tổng hợp ra console.

### Cấu trúc mã

```text
apps/api/src
  app.ts              tạo Fastify app: CORS, giới hạn tần suất, xác thực Bearer token, xử lý lỗi
  db/schema.ts        bảng: users, auth_sessions, groups, players, day_stats, focus_sessions, questions
  db/client.ts        kết nối PostgreSQL hoặc PGlite, tự chạy migration
  auth/identity.ts    xác minh Google ID token và Facebook access token
  questions.ts        ngân hàng câu hỏi mặc định, phát câu hỏi cho phiên
  routes/             auth, groups, sessions, admin
apps/api/drizzle      migration SQL (sinh bằng npm run db:generate)
apps/api/test         test tích hợp chạy trên PGlite trong bộ nhớ

apps/web/src
  App.tsx             đăng nhập → chọn nhóm → vào nhóm
  screens/            Login, GroupPicker, GroupApp (tab và luồng phiên), Town, FocusSetup, FocusRun,
                      FocusVerify, Reward, Mine, GroupBoard, Admin
  focus/useAntiCheat  toàn màn hình; giám sát visibilitychange, blur/focus, fullscreenchange; ân hạn 3 giây
  focus/useFocusRun   đếm ngược, câu kiểm tra hiện diện, giữ màn hình sáng
  game/iso.ts         vẽ thành phố đẳng cự thành SVG (sprite nhúng trong index.html)
  components/         ui.tsx (nút, thẻ, chip, modal, thông báo…), Charts, Svg, Who, Layout
  lib/                api.ts (fetch + token), queries.ts (hook dữ liệu), social.ts (SDK Google/Facebook)
  styles/             index.css (Tailwind + theme), tokens.css (màu sáng/tối), game.css (đồ họa game)
apps/web/test         test end-to-end: giao diện React thật gọi API thật
```

## Chạy trên máy

Cần Node.js 20 trở lên.

```bash
npm install
npm run dev          # API ở http://localhost:8787, web ở http://localhost:5173
```

Luôn chạy lệnh này ở **thư mục gốc** để bật cả API lẫn web. Mở http://localhost:5173; khi phát triển, Vite chuyển tiếp `/api` sang API nên mở bằng `127.0.0.1` hay IP mạng LAN (thử trên điện thoại cùng Wi‑Fi) cũng được.

Không cần cài PostgreSQL: khi `DATABASE_URL` để trống, API dùng PGlite (PostgreSQL nhúng) lưu ở `apps/api/.data/pglite`. Muốn dùng PostgreSQL thật: `docker compose up -d` rồi đặt `DATABASE_URL=postgres://tptl:tptl@localhost:5432/tptl` trong `apps/api/.env`.

Chỉ đăng nhập khách hoạt động cho tới khi cấu hình Google/Facebook (xem bên dưới). Biến môi trường mẫu: [apps/api/.env.example](apps/api/.env.example), [apps/web/.env.example](apps/web/.env.example).

```bash
npm test             # shared + API (PGlite) + end-to-end giao diện
npm run typecheck
npm run build
```

## REST API

Tất cả dưới `/api`, dữ liệu JSON, xác thực bằng header `Authorization: Bearer <token>`. Lỗi trả về `{ "error": { "code", "message" } }`, `message` hiển thị được cho người dùng. Kiểu dữ liệu chi tiết: [packages/shared/src/types.ts](packages/shared/src/types.ts).

| Phương thức | Đường dẫn | Việc |
| --- | --- | --- |
| GET | `/config` | Cách đăng nhập đang bật (Google client ID, Facebook app ID) |
| POST | `/auth/guest` `{ name }` | Tạo tài khoản khách, trả `{ token, me }` |
| POST | `/auth/google` `{ credential }` | Đăng nhập bằng Google ID token |
| POST | `/auth/facebook` `{ accessToken }` | Đăng nhập bằng Facebook access token |
| POST | `/auth/logout` | Hủy token hiện tại |
| GET / PATCH | `/me` | Hồ sơ; đổi tên hiển thị |
| GET | `/groups` | Danh sách nhóm |
| POST | `/groups` `{ name }` | Lập nhóm và vào nhóm (tên không trùng, không phân biệt hoa thường) |
| POST | `/groups/:gid/join` | Tham gia nhóm |
| POST | `/me/leave-group` | Rời nhóm (bị chặn khi đang có phiên) |
| GET | `/groups/:gid` | Nhóm, thành viên, số liệu theo ngày, phiên đang chạy của mình |
| POST | `/groups/:gid/players` `{ name, style, dailyGoal }` | Tạo nhà trong nhóm |
| POST | `/groups/:gid/sessions` `{ act, minutes, goal, day }` | Bắt đầu phiên, nhận câu hỏi (không kèm đáp án) |
| POST | `/sessions/:sid/checks` `{ index, choice }` | Trả lời câu kiểm tra hiện diện (`-1` là bỏ lỡ) |
| POST | `/sessions/:sid/complete` `{ awaySec, dist, self, note, confirmed, verify }` | Hoàn thành phiên: máy chủ chấm điểm, tăng chuỗi, cấp phần thưởng công trình |
| POST | `/sessions/:sid/quit` `{ reason, awaySec, dist }` | Thất bại (bỏ cuộc, `violation` khi rời màn hình): chuỗi về 0 |
| POST | `/groups/:gid/plot` `{ item, slot }` | Đặt phần thưởng lên bản đồ |
| GET | `/groups/:gid/players/:pid/sessions` | Nhật ký phiên (chủ nhân hoặc trưởng nhóm) |
| GET / POST / DELETE | `/groups/:gid/questions[/:qid]` | Ngân hàng câu hỏi của nhóm (trưởng nhóm) |
| GET | `/admin/report[?days=30]` | Báo cáo tỷ lệ hoàn thành và bỏ cuộc của từng người ở mọi nhóm (quản trị viên ứng dụng) |
| POST | `/groups/:gid/players/:pid/grant` `{ rewards: { tier, count, shiny } }` | Công cụ thử nghiệm: cấp phần thưởng công trình (quản trị viên ứng dụng) |

## Triển khai

Giao diện là trang tĩnh (GitHub Pages); API cần một máy chủ Node.js và PostgreSQL.

1. **API + database trên Render**: Dashboard > New > Blueprint > chọn repo này ([render.yaml](render.yaml) tạo dịch vụ `tptl-api` từ [apps/api/Dockerfile](apps/api/Dockerfile) và database `tptl-db`). Điền biến:
   - `WEB_ORIGIN`: địa chỉ trang web, ví dụ `https://ten-ban.github.io` (nhiều địa chỉ cách nhau bằng dấu phẩy).
   - `GOOGLE_CLIENT_ID`, `FACEBOOK_APP_ID`, `FACEBOOK_APP_SECRET` (xem bên dưới; bỏ trống thì nút tương ứng bị khóa).
   - `GEMINI_API_KEY`: khóa Gemini API để kiểm tra ảnh và câu hỏi nhớ lại (bỏ trống thì phiên ngoài màn hình ở trạng thái chưa xác minh). `AI_MODEL` đổi mô hình, mặc định `gemini-3.5-flash-lite`. Điều khoản Gemini API yêu cầu người dùng từ 18 tuổi; gói miễn phí dùng nội dung gửi lên để cải thiện sản phẩm và không nhận thông tin cá nhân, nên cần xem lại trước khi bật cho học sinh.
   - `ADMIN_EMAILS`: email quản trị viên ứng dụng, cách nhau bằng dấu phẩy. Đặt ở biến môi trường thay vì trong code để không lộ email trên repo công khai.

   **Tự deploy API:** Render > `tptl-api` > Settings > Deploy Hook, sao chép URL vào GitHub secret `RENDER_DEPLOY_HOOK`. Từ đó mỗi lần `main` có thay đổi ở `apps/api`, `packages/shared`, `package-lock.json` hoặc `render.yaml`, [deploy-api.yml](.github/workflows/deploy-api.yml) gọi hook và chờ `/health` báo đúng commit mới.

   Gói miễn phí của Render sẽ ngủ khi không có ai dùng, lần mở đầu tiên chậm vài chục giây; database miễn phí có thời hạn. Có thể dùng nơi khác chạy được Docker (Railway, Fly.io, VPS) với cùng các biến.
2. **Web trên GitHub Pages**: Settings > Pages > Source: GitHub Actions. Settings > Secrets and variables > Actions > Variables: tạo `API_URL` = địa chỉ API (ví dụ `https://tptl-api.onrender.com`). Mỗi lần push lên `main`, [pages.yml](.github/workflows/pages.yml) build và triển khai; [ci.yml](.github/workflows/ci.yml) chạy kiểm tra kiểu, test và build.

### Đăng nhập Google

1. [Google Cloud Console](https://console.cloud.google.com) > APIs & Services > Credentials > Create credentials > OAuth client ID > loại **Web application**.
2. **Authorized JavaScript origins**: `http://localhost:5173` và `https://ten-ban.github.io`. Không cần redirect URI.
3. Đặt Client ID vào biến `GOOGLE_CLIENT_ID` của API. Giao diện tự lấy qua `/api/config`.

### Đăng nhập Facebook

1. [developers.facebook.com](https://developers.facebook.com) > My Apps > Create App, thêm sản phẩm **Facebook Login**.
2. Settings > Basic: thêm **App Domains** và **Site URL** (địa chỉ GitHub Pages). Facebook Login > Settings: bật **Login with the JavaScript SDK**, thêm tên miền vào **Allowed Domains for the JavaScript SDK**.
3. Đặt App ID và App Secret vào `FACEBOOK_APP_ID`, `FACEBOOK_APP_SECRET` của API. Chuyển app sang chế độ **Live** để người ngoài danh sách tester đăng nhập được.

## Thêm tính năng mới

- **Thay đổi database**: sửa [apps/api/src/db/schema.ts](apps/api/src/db/schema.ts), chạy `npm run db:generate -w @tptl/api` để sinh migration mới trong `apps/api/drizzle`. Migration tự chạy khi API khởi động.
- **Endpoint mới**: thêm vào file trong `apps/api/src/routes`, kiểm tra dữ liệu bằng `zod` qua `parse()`, khai báo kiểu phản hồi trong `packages/shared/src/types.ts` để web dùng chung.
- **Màn hình mới**: thêm component trong `apps/web/src/screens`, đọc dữ liệu qua hook trong `lib/queries.ts`, dựng giao diện bằng thành phần trong `components/ui.tsx` và lớp Tailwind (màu theo token: `bg-surface`, `text-muted`, `border-line`, `bg-pine`…).
- **Công thức điểm**: [packages/shared/src/metrics.ts](packages/shared/src/metrics.ts) (có test).

## Lưu ý

- Tài khoản khách gắn với trình duyệt (token trong localStorage). Đăng xuất hoặc xóa dữ liệu trình duyệt sẽ mất tài khoản; app hỏi xác nhận trước khi đăng xuất khách.
- Việc rời màn hình do trình duyệt phát hiện nên người rành kỹ thuật vẫn có thể chặn báo cáo này; thời gian phiên, câu hỏi, đáp án, điểm, chuỗi và phần thưởng thì do máy chủ quyết định.
- iPhone và iPad (Safari) không hỗ trợ Fullscreen API cho trang web, nên không bắt đầu được phiên trên máy ở các thiết bị này; vẫn dùng được các hoạt động ngoài màn hình.
- Phím Escape khi đang toàn màn hình do trình duyệt xử lý và không tới được trang, nên được phát hiện qua sự kiện `fullscreenchange`.
- Không đo chuyển động mắt/đầu; độ tập trung ước tính qua rời trang, câu hỏi kiểm tra và tự đánh giá.

## Trang web trên Vercel

Repo có sẵn [vercel.json](vercel.json) (cài bằng `npm ci`, build `npm run build -w @tptl/web`, xuất `apps/web/dist`) và [apps/web/.env.production](apps/web/.env.production) chứa địa chỉ API, nên không cần nhập gì thêm khi tạo dự án:

1. Vào [vercel.com](https://vercel.com), đăng nhập bằng GitHub > **Add New… > Project** > chọn repo này > **Import** (giữ nguyên Root Directory là thư mục gốc) > **Deploy**. Địa chỉ trang có dạng `https://ten-du-an.vercel.app`; đổi tên ở Settings > Domains.
2. Trên Render, thêm địa chỉ Vercel vào `WEB_ORIGIN` (cách nhau bằng dấu phẩy với địa chỉ cũ), ví dụ `https://devk4z.github.io,https://ten-du-an.vercel.app`, rồi lưu (Render tự khởi động lại API).
3. Nếu dùng đăng nhập Google/Facebook: thêm địa chỉ Vercel vào Authorized JavaScript origins (Google Cloud Console) và App Domains (Facebook).
4. Mỗi lần push lên `main`, Vercel tự build lại. Khi đã dùng ổn trên Vercel, có thể tắt GitHub Pages (Settings > Pages) và workflow `pages.yml`.

## Đưa mã nguồn về riêng tư

GitHub Pages miễn phí không chạy từ repo riêng tư, nên phải chuyển trang web sang nơi khác trước khi đổi repo sang Private:

1. Cloudflare Pages (miễn phí): Workers & Pages > Create > Pages > Connect to Git > chọn repo này.
   Build command `npm ci && npm run build -w apps/web`, output `apps/web/dist`, biến môi trường `VITE_API_URL` = địa chỉ API (như biến `API_URL` hiện tại).
2. Thêm địa chỉ mới (ví dụ `https://ten-du-an.pages.dev`) vào `WEB_ORIGIN` trên Render (cách nhau bằng dấu phẩy) và vào Google/Facebook (Authorized JavaScript origins, App Domains).
3. Mở thử trang mới, đăng nhập được rồi mới vào Settings > General > Change visibility > Private. Workflow `pages.yml` có thể tắt sau đó.

Lưu ý: dù repo riêng tư, mã giao diện vẫn xem được trong trình duyệt; mọi kiểm tra chống gian lận quan trọng đều nằm ở máy chủ.

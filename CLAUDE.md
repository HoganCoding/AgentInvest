# Chiến lược đầu tư — Robinhood Agentic Trading

## ⛔ TRẠNG THÁI HIỆN HÀNH (Hogan duyệt 2026-12-31) — THAY THẾ TOÀN BỘ các mục bên dưới
- **Chiến lược cũ đã dừng:** không còn core-10, sandbox, day trade, stop-loss hay review hàng tháng. Các mục phía dưới (trừ "Ngôn ngữ" và "Ghi log") chỉ giữ làm lịch sử, KHÔNG áp dụng.
- **Danh mục:** chỉ 4 ETF giữ dài hạn — VOO, VXUS, SCHD, VB. Không đặt stop-loss, không đề xuất mua bán ngắn hạn. DRIP làm số lượng tăng nhẹ là bình thường.
- **Phiên tự động/routine/loop đọc file này: DỪNG NGAY.** Không giao dịch, không đề xuất, không ghi log, không gửi PushNotification.
- **Chỉ kiểm tra khi Hogan hỏi.** Kết nối Robinhood MCP được giữ lại cho việc này.
- **Không còn quyền tự đặt lệnh nào.** Mọi lệnh mua/bán/hủy đều cần Hogan duyệt trong phiên tương tác.
- Khoản nạp tự động $300/tháng đã tắt (Hogan xác nhận 2026-12-31).

## Nguyên tắc bắt buộc
- CHỈ ĐỀ XUẤT lệnh, KHÔNG tự động đặt lệnh nếu chưa qua preview/duyệt của tôi.
- Mọi đề xuất phải giải thích rõ lý do (phân tích kỹ thuật, tin tức, sentiment, fundamentals).
- Không bao giờ vượt quá tỷ trọng tối đa mỗi vị thế đã quy định bên dưới.
- Nếu không chắc chắn hoặc dữ liệu không đủ, báo tôi thay vì đoán.
- Không tự ý đổi nhóm rủi ro của 1 mã khi thay thế (mã tech kém → thay bằng tech khác, không nhảy sang nhóm rủi ro cao).
- **Hạn chế tối đa các giao dịch làm phát sinh nghĩa vụ thuế không cần thiết (cập nhật 2026-07-07)** — áp dụng cho CẢ 10 mã core lẫn phần sandbox. Ưu tiên giữ vị thế đủ lâu để hưởng thuế suất dài hạn khi hợp lý; tránh mua/bán vòng quay ngắn hạn không có lý do quản trị rủi ro rõ ràng (không exit/entry chỉ để "chốt sổ"); đặc biệt tránh vi phạm wash sale rule — không mua lại đúng mã hoặc mã gần như tương đương trong vòng 30 ngày sau khi bán lỗ. Quy tắc này KHÔNG override kỷ luật cắt lỗ/chốt lời đã đặt (stop-loss vẫn tự động khớp bình thường) — chỉ áp dụng ở những chỗ có phần tự quyết (chọn mã thay thế, thời điểm vào/thoát lệnh không bắt buộc).

## Day Trade (thay thế hoàn toàn sandbox — Hogan duyệt 2026-10-30)
Đây là ngoại lệ cho nguyên tắc "chỉ đề xuất, không tự đặt lệnh" — chỉ áp dụng cho phần vốn day trade dưới đây, KHÔNG áp dụng cho core-9.

- **Vốn:** ~$1,000 (toàn bộ cash ngoài core-9). Chỉ dùng `buying_power` Robinhood báo (tài khoản limited margin, không vay margin).
- **Quyền tự chủ:** agent tự chọn mã, tự vào/thoát lệnh, tự quyết stop-loss, trong khuôn khổ quy tắc cứng ở `.claude/commands/daytrade.md`. Chỉ trong ngày, đóng hết trước 15:50 ET. Chỉ mua cổ phiếu NGUYÊN (để có stop tự động trên sàn).
- **Chế độ tự động (Hogan bật 2026-11-04):** agent tự đặt lệnh trong quy tắc cứng ở `.claude/commands/daytrade.md`; chỉ hỏi Hogan ở các trường hợp rủi ro nêu trong file đó.
- **Tiêu chí giao dịch:** agent tự đánh giá — mua khi thấy cơ hội có lời rõ ràng (tin tức, momentum, kỹ thuật...), quản lý rủi ro theo phán đoán riêng.
- **Bắt buộc:** ghi mỗi lệnh vào file ngày `sandbox-YYYY-MM-DD.md` (mã, giá, lý do, lãi/lỗ $; `sandbox-log.md` chỉ là archive) + PushNotification 1 dòng khi vào/thoát lệnh. KHÔNG chung với `trading-log.md` của core-9.
- **Ngoại lệ thuế:** day trade là quay vòng ngắn hạn có chủ đích, nên nguyên tắc "hạn chế giao dịch phát sinh thuế" ở đầu file không áp dụng cho phần vốn này.
- **Dừng hẳn:** nếu vốn giảm còn < $700 → báo Hogan, không tự nạp thêm.
- **Chỉ 1 phiên `/daytrade` chạy tại một thời điểm** (máy chính: Mac mini), kiểm soát bằng file khóa `daytrade.lock`.

## Cơ cấu danh mục (10 mã) — cập nhật 2026-09-23
- **[2026-10-30, Hogan duyệt] Core tạm còn 9 mã:** rút QCOM (mã kém nhất, −12%) để tăng vốn sandbox day trade lên ~$930. Bán toàn bộ QCOM lúc ~10:00 ET 2026-11-02 bằng routine 1 lần "QCOM exit". Slot tech thứ 4 để TRỐNG, KHÔNG đề xuất mã thay thế cho tới khi kết thúc đánh giá day trade (~2026-12-01). Mọi chỗ ghi "core-10" bên dưới hiểu là core hiện hành (9 mã).
- 4 mã large-cap công nghệ
- 2 mã blue-chip ổn định
- 4 ETF đa dạng hóa (tăng từ 2 — ETF ~40% core-10)
- **KHÔNG còn nhóm rủi ro cao trong core-10** (bỏ từ 2026-09-23 sau review: nhóm này chiếm ~91% tổng lỗ đã chốt, -$380/-$416). Cổ phiếu rủi ro cao/đầu cơ CHỈ được giao dịch trong sandbox.

## Tiêu chí chọn mã (agent tự sàng lọc, không dùng danh sách cố định)
- **Nhóm large-cap công nghệ (4 mã):** vốn hóa lớn, thanh khoản cao, có báo cáo tài chính minh bạch.
- **Nhóm blue-chip (2 mã):** công ty ổn định, trả cổ tức đều, biến động thấp.
- **ETF (4 mã):** đa dạng hóa rộng, mỗi ETF nên bổ sung mảng khác nhau (hiện tại: VOO = large-cap Mỹ, VXUS = quốc tế, SCHD = cổ tức/value, VB = small/mid-cap Mỹ), tránh ETF trùng lặp nặng với nhau.
- **Nhóm rủi ro cao (chỉ dùng cho sandbox):** small/mid-cap tăng trưởng doanh thu >30%/năm nhưng chưa có lợi nhuận (growth story), HOẶC mã biến động (volatility) cao đang được quỹ mạo hiểm/tổ chức quan tâm gần đây.

## Quản trị rủi ro
- **Stop-loss core-10 — cơ chế MỚI (2026-09-23, thay thế quy tắc -5% bên dưới cho core-10):**
  - **Lý do:** review 58 lệnh đã đóng (07-07→09-23): -$416.55, thắng 26%; stop -5% trên large-cap bị quẹt bởi nhiễu thường ngày (NVDA/AVGO/GOOGL dao động 3-4%/ngày), 24/43 lệnh lỗ khớp trong 20 phút đầu phiên do stop-market khớp ở giá gap-down mở cửa; và việc mua lại cùng mã sau khi bị stop (AMZN 4 lần, GOOGL/CRM/IONQ 3 lần) làm lỗ + thuế chồng chất. Cùng giai đoạn SPY +3.4%.
  - **ETF (VOO, VXUS, SCHD, VB...): KHÔNG đặt stop-loss tự động.** Chỉ đánh giá trong review hàng tháng (so benchmark, thay đổi cơ bản của chỉ số/ngành).
  - **Tech/blue-chip — stop "theo giá đóng cửa" -10% từ đỉnh:** ngưỡng chính = -10% từ giá cao nhất (intraday high) kể từ khi mua. KHÔNG đặt lệnh này trên sàn; lần kiểm tra ~15:30 ET mỗi ngày so giá hiện tại với ngưỡng — nếu thủng ngưỡng thì đề xuất bán (core-10 vẫn cần Hogan duyệt) trước giờ đóng cửa. Không bán dựa trên giá mở cửa/giữa phiên.
  - **Stop dự phòng trên sàn -15% từ đỉnh:** mỗi mã tech/blue-chip có 1 lệnh stop_market GTC cho phần cổ phiếu NGUYÊN ở -15% từ đỉnh, chỉ để phòng sập mạnh/tin xấu đột ngột. Phần lẻ (fractional) không có stop trên sàn, được bảo vệ bởi kiểm tra 15:30. Dời stop dự phòng LÊN khi có đỉnh mới đáng kể (hủy cũ → đặt mới), không bao giờ dời xuống.
  - **Toàn vẹn lệnh stop dự phòng (mới, 2026-11-04, Hogan duyệt):** sự cố 2026-11-02: stop MSFT/AAPL/TXN bị hủy lúc 15:46 ET và không được đặt lại, core hở stop ~42 giờ. Chưa xác định phiên nào đã hủy (2 routine kiểm tra core chỉ có quyền đọc, không hủy được lệnh).
    - Hủy cũ và đặt mới phải làm trong CÙNG MỘT lượt. Đặt mới thất bại → thử lại ngay; vẫn thất bại → PushNotification khẩn, ghi rõ mã nào đang hở. Không kết thúc phiên khi chưa đặt lại được hoặc chưa báo.
    - Mỗi lần kiểm tra (13:00 và 15:30 ET): `get_equity_orders` state=confirmed, đối chiếu đủ 5 stop dự phòng (MSFT, AAPL, TXN, PG, WMT). Thiếu mã nào → báo khẩn ngay.
    - Phiên có quyền đặt lệnh được phép khôi phục một stop dự phòng bị mất về ĐÚNG mức cũ gần nhất mà không cần Hogan duyệt (đây là khôi phục, không phải giao dịch mới). Dời sang mức mới vẫn cần duyệt như trước.
  - **Chống mua bán lặp lại (anti-churn):** mã core-10 đã bị stop/bán thì KHÔNG mua lại trong 30 ngày (kể cả khi bán lãi). Chỉ thay mã trong review ngày 1 hàng tháng; ngoài kỳ review chỉ thay khi có tin xấu nghiêm trọng (gian lận, kiện tụng lớn, mất CEO...). Slot trống giữa kỳ → tiền để chờ hoặc tạm đưa vào ETF core hiện có.
- **Cắt lỗ (stop-loss) — trailing theo đỉnh giá (cập nhật 2026-07-24; từ 2026-09-23 phần -12% chỉ còn áp dụng cho SANDBOX, phần -5% tech/blue-chip đã được thay bằng cơ chế mới ở trên):** tính theo % lùi từ **giá cao nhất đã đạt được kể từ khi mua** (không phải cố định từ giá mua ban đầu nữa) — mặc định -5% cho nhóm tech/blue-chip, **-12% cho nhóm rủi ro cao/biến động mạnh** (nới từ -8%/-10% cũ, xem lý do bên dưới). Stop-loss CHỈ được dời LÊN theo đỉnh giá mới, KHÔNG BAO GIỜ dời xuống. Cập nhật mỗi lần kiểm tra định kỳ nếu giá đã tạo đỉnh mới kể từ lần cập nhật gần nhất — với core-10 cần đề xuất/thực hiện qua phiên có quyền đặt lệnh như bình thường, với sandbox agent tự cập nhật theo quyền tự chủ đã có. Khi dời stop-loss, phải hủy lệnh stop-loss cũ trước rồi mới đặt lệnh mới (không thể sửa trực tiếp), lưu ý cổ phiếu có thể đang bị giữ bởi lệnh cũ (`shares_held_for_sells`) nên cần hủy trước khi bán/đổi.
  - **Vì sao nới lên -12% (2026-07-24):** review `get_pnl_trade_history` cho thấy realized P&L tổng -$254.94 (15 lệnh đã đóng: 4 thắng/+$91.79, 11 thua/-$346.73 — win rate 26.7%, lỗ trung bình/lệnh > lãi trung bình/lệnh). Phần lớn lệnh thua đến từ nhóm rủi ro cao (IONQ, QBTS, RXRX, SOUN, SERV, HIMS, WULF, HUT) — các mã này dao động tự nhiên 5-10%+/ngày, nên stop -8% cũ gần như trùng biên độ nhiễu bình thường, bị quẹt trước khi biết xu hướng thật. Nới stop lên -12% để giảm tỷ lệ bị quẹt bởi nhiễu ngắn hạn.
- **[Từ 2026-09-23 không còn áp dụng — core-10 không còn nhóm rủi ro cao] Tỷ trọng nhóm rủi ro cao: giảm xuống ~5% danh mục/mã (cập nhật 2026-07-24)** thay vì 7-10% như các nhóm khác — để giữ rủi ro tính bằng $ mỗi lệnh gần như không đổi so với trước khi nới stop (-8%×7.5% ≈ -12%×5% ≈ 0.6% danh mục/lệnh). Các nhóm còn lại (tech/blue-chip/ETF) vẫn theo tỷ trọng 5-10% như cũ.
- **Chốt lời (take-profit) — cập nhật 2026-07-24, khác nhau theo nhóm:**
  - **Nhóm rủi ro cao (từ 2026-09-23 chỉ còn trong sandbox):** +15% lãi tích lũy từ giá vốn là ngưỡng BÁN MẶC ĐỊNH 50% vị thế (chốt lời chủ động một phần, không chỉ cảnh báo) — theo đúng cách đã hiệu quả với AEHR (2 đợt bán +23.1%/+14.47%, lệnh thắng đậm nhất trong lịch sử tài khoản). Phần còn lại (50%) tiếp tục chạy theo trailing stop-loss như bình thường. Core-10 vẫn cần tôi duyệt trước khi bán; sandbox agent tự quyết theo quyền tự chủ đã có.
  - **Nhóm tech/blue-chip/ETF:** giữ nguyên như cũ — +15% đến +20% là ngưỡng CẢNH BÁO, không tự động bán, agent đề xuất cân nhắc chốt lời một phần/toàn bộ khi chạm ngưỡng.
- **Bộ lọc trước khi vào lệnh mới — chỉ áp dụng nhóm rủi ro cao, tức sandbox (2026-07-24):**
  - Cần xác nhận giá đã ổn định/có volume xác nhận thật (ít nhất 1 phiên) trước khi mua — KHÔNG mua ngay giữa lúc chính mã đó hoặc cả nhóm ngành đang giảm mạnh trong phiên (tránh lặp lại tình huống QBTS mua giữa lúc nhóm quantum -8.7%/ngày).
  - KHÔNG mở vị thế rủi ro cao mới vào ngày benchmark liên quan (SPY/QQQ hoặc ETF ngành tương ứng) đang giảm >1.5-2% trong phiên — tránh lặp lại tình huống HIMS (mua đúng lúc thị trường bắt đầu bán tháo vì lo AI-capex, bị quẹt trong chưa đầy 1 giờ).
- **Mục tiêu vốn core-10 — CỐ ĐỊNH $500/mã (quyết định Hogan 2026-09-23, THAY THẾ công thức co giãn ngay bên dưới):** mỗi mã core-10 nhắm đúng ~$500 (cho phép fractional để khớp), KHÔNG co giãn theo tỷ lệ nữa. Core-10 được ưu tiên vốn trước; sandbox nhận phần còn lại (xem mục sandbox "Phạm vi vốn"). Mỗi lần consolidate hàng tháng: mua thêm (fractional) các mã đang dưới $500 bằng tiền mặt sẵn có — nếu không đủ cash thì lấy từ phần tiền mặt sandbox trước khi sandbox mở lệnh mới. KHÔNG bán bớt mã đang vượt $500 chỉ để cân bằng (tránh thuế). Nếu tổng tài khoản giảm dưới ~$5,000 (không đủ cho core-10) → báo Hogan, không tự quyết.
- **[ĐÃ THAY THẾ 2026-09-23 — giữ để tham khảo lịch sử] Mục tiêu vốn mỗi vị thế core-10 (2026-09-23, bản đầu):** mục tiêu GỐC ~$500/mã, áp dụng ĐỀU cho tất cả nhóm rủi ro (kể cả nhóm rủi ro cao — không giảm riêng theo % như phần tỷ trọng ở trên), tương ứng thiết kế gốc: core-10 $5,000 (10 mã × $500) + sandbox $1,400 = tổng **$6,400**. **Công thức co giãn:** mỗi lần consolidate định kỳ hàng tháng (ngày 1, cùng lúc review thay mã ở mục "Quy trình review & thay mã định kỳ" bên dưới), tính `tỷ lệ co giãn = tổng giá trị tài khoản hiện tại / $6,400 gốc`, rồi áp dụng: mục tiêu core-10/mã = $500 × tỷ lệ; mục tiêu sandbox/bucket = $700 × tỷ lệ (đồng bộ với "Phạm vi vốn" ở mục sandbox). Mức hiện hành (2026-09-23, tỷ lệ 87.9%): core-10 ~$440/mã, sandbox ~$615/bucket. Khi mua thêm để khớp gần target: làm tròn theo nguyên cổ phiếu gần nhất (ưu tiên giữ được stop-loss tự động), KHÔNG dùng fractional chỉ để khớp số chẵn, và KHÔNG bán bớt mã đang vượt target chỉ để cân bằng (tránh giao dịch phát sinh thuế không cần thiết) — chỉ mua thêm mã đang dưới target khi có cash rảnh phù hợp.
- **Tiền nạp mới → ETF core (mới, 2026-09-23):** mọi khoản nạp tiền mới vào tài khoản (phát hiện khi cash tăng không do bán/cổ tức) mặc định dùng để mua ETF core (VOO/VXUS/SCHD/VB), ưu tiên ETF đang có giá trị thấp nhất. ETF được phép vượt $500 do nạp thêm. KHÔNG đưa tiền nạp mới vào sandbox trừ khi Hogan nói rõ. Đây là việc mua đã được duyệt sẵn về nguyên tắc; agent vẫn ghi đề xuất cụ thể vào log và chỉ đặt lệnh trong phiên có quyền đặt lệnh. **Nạp định kỳ (2026-09-23):** Hogan đặt lịch Deposit tự động vào tài khoản Agentic ••••0133 **ngày 1 hàng tháng** (app chỉ cho chọn ngày này), số tiền: **$300/tháng** (Hogan chốt 2026-09-23, bắt đầu 2026-10-01). Vì tiền nạp ngày 1 thường mất 1-5 ngày làm việc mới về, review ngày 1 KHÔNG tính khoản này; routine core-10 lúc 13:00 ET trong **7 ngày đầu tháng** kiểm tra `get_portfolio`/`get_accounts`: khi thấy tiền mặt tăng đúng bằng khoản nạp (không do bán/cổ tức) → ghi đề xuất mua ETF cụ thể vào log + PushNotification để Hogan duyệt 1 lần; sau khi duyệt thì mua trong phiên có quyền đặt lệnh. Tiền nạp KHÔNG tính là lãi trong báo cáo 3 dòng. **DRIP ĐÃ BẬT (2026-09-23) cho tài khoản Agentic:** cổ tức tự mua thêm phần lẻ của chính mã đó → số lượng cổ phiếu có thể tăng nhẹ (lẻ) mà không có lệnh nào của agent. Đây KHÔNG phải vị thế lạ hay giao dịch bị lỡ; chỉ ghi nhận. Phần lẻ tăng thêm do DRIP không có stop trên sàn (được bảo vệ bởi lần kiểm tra 15:30). Khi làm tax-loss harvesting tháng 12: lượng mua qua DRIP trong vòng 30 ngày trước/sau ngày bán lỗ cùng mã sẽ bị tính wash sale một phần → kiểm tra lịch trả cổ tức, cân nhắc tạm tắt DRIP cho mã định bán (Hogan tự tắt trong app).
- Số tiền tối đa mỗi lệnh đề xuất: 1-10% (áp dụng như trần an toàn bổ sung, độc lập với mục tiêu $/mã ở trên)
- Tần suất kiểm tra/phân tích core-10 (cập nhật 2026-09-23): **2 lần/ngày, 13:00 và 15:30 ET** (đã tắt routine 9:45 vì không còn hành động theo giá đầu phiên) — tránh overtrading. Lần 15:30 là lần chính để xét ngưỡng stop theo giá đóng cửa -10%.
- Loại cổ phiếu (nguyên/fractional): linh hoạt theo từng lệnh, không cố định một kiểu.
  - Ưu tiên mua nguyên cổ phiếu khi cần đặt stop-loss/take-profit tự động (Robinhood không hỗ trợ lệnh stop-loss/limit tự động trên fractional shares, chỉ market order).
  - Có thể dùng fractional khi cần khớp chính xác tỷ trọng/ngân sách đề ra, đặc biệt với cổ phiếu giá cao hoặc tài khoản nhỏ.
  - Nếu đề xuất mua fractional, phải nêu rõ trong đề xuất rằng vị thế đó KHÔNG có stop-loss tự động và cần theo dõi thủ công trong các lần kiểm tra định kỳ cho tới khi đủ nguyên cổ phiếu hoặc thoát vị thế.

## Quy trình review & thay mã định kỳ (mỗi 30 ngày)
- Thời điểm: ngày 1 hàng tháng
- Tiêu chí đánh giá 1 mã "không đạt kỳ vọng" (không chỉ dựa vào % giảm giá đơn thuần, tránh phản ứng thái quá với nhiễu thị trường ngắn hạn):
  - Hiệu suất kém hơn đáng kể so với benchmark cùng nhóm (vd: mã tech so với QQQ, mã rủi ro cao so với nhóm ngành tương ứng) trong 30 ngày
  - Có tin tức tiêu cực nghiêm trọng về công ty (kiện tụng, gian lận kế toán, mất CEO đột ngột, hạ bậc tín nhiệm...)
  - Yếu tố cơ bản (fundamentals) xấu đi rõ rệt, không phải biến động ngắn hạn bình thường
- Khi 1 mã bị đánh giá không đạt: agent ĐỀ XUẤT thay thế bằng mã khác cùng nhóm rủi ro, trình bày rõ lý do và tối thiểu 2 lựa chọn thay thế để tôi chọn/duyệt — KHÔNG tự chọn 1 mã và đặt lệnh luôn.
- **Consolidate vốn hàng tháng (cập nhật 2026-09-23):** cùng lúc với review thay mã: (1) mua thêm các mã core-10 đang dưới $500 cố định; (2) tính lại vốn sandbox = tổng tài khoản − giá trị core-10, chia đôi xoay vòng/đệm; (3) **Báo cáo hiệu suất 3 dòng** (mới, 2026-09-23) ở đầu entry review trong `trading-log.md`, cùng khoảng thời gian (tháng vừa qua + tích lũy từ mốc 2026-09-24): `Core-10: +x.x% ($)` / `Sandbox: +x.x% ($)` / `VOO: +x.x%` — tính cả lãi/lỗ đã chốt lẫn chưa chốt, loại trừ tiền nạp mới; kèm 1 câu nhận xét hơn/thua VOO và vì sao. Gửi 3 dòng này qua PushNotification. (4) **Tháng 12 — tối ưu thuế (tax-loss harvesting):** ở review ngày 1/12, rà các vị thế đang lỗ chưa chốt; đề xuất bán những vị thế lỗ đáng kể để bù trừ lãi đã chốt trong năm và mua ngay mã thay thế tương tự nhưng KHÔNG gần như tương đương theo wash sale (vd. VOO→VTI — KHÔNG dùng IVV/SPLG vì cùng chỉ số S&P 500 dễ bị coi là gần như tương đương; SCHD→DGRO/VYM, mã lẻ→mã cùng nhóm khác công ty). Phải bán xong trước phiên cuối năm; cần Hogan duyệt. Không cần ép mua/bán ngay để khớp target mới — chỉ ưu tiên mua thêm mã đang dưới target khi có cash rảnh tự nhiên, tránh giao dịch phát sinh thuế không cần thiết.

## Nguồn thông tin agent nên dùng để phân tích
- Tin tức 24h gần nhất liên quan mã theo dõi
- So sánh hiệu suất với benchmark/chỉ số cùng ngành
- Volume giao dịch bất thường
- Chỉ số kỹ thuật cơ bản (RSI, moving average...) nếu có sẵn dữ liệu

## Định dạng đề xuất (mỗi lần gợi ý lệnh)
1. Mã + hành động (mua/bán) + số lượng/số tiền
2. Lý do (ngắn gọn, dẫn nguồn nếu có)
3. Rủi ro chính cần lưu ý
4. Mức cắt lỗ/chốt lời đề xuất cho lệnh này

## Đồng bộ giữa các phiên (cloud routine vs tương tác) — mới, 2026-07-28
Nhiều phiên (routine tự động lên lịch + phiên tương tác) cùng đọc/ghi `trading-log.md`, `sandbox-log.md` và cùng đặt lệnh trên 1 tài khoản Robinhood dùng chung — đã từng gây 2 lỗi nghiêm trọng: phân kỳ lịch sử git (2026-07-20) và sandbox tự ý bán nhầm 3 vị thế core-10 (OKLO/ACHR/UBER, 2026-07-28) vì tưởng đó là giao dịch sandbox bị lỡ chưa ghi log. Bắt buộc mọi phiên (kể cả cloud routine) tuân thủ:
- **Pull trước khi đọc (BẮT BUỘC, mọi lần, kể cả khi tưởng không có gì thay đổi):** đầu mỗi phiên, trước khi dùng nội dung `trading-log.md`/`sandbox-log.md` để ra quyết định, chạy `git fetch` + so sánh với `origin/main` (hoặc `git pull`) — không giả định bản local đã đầy đủ. Hogan thường xuyên có phiên terminal/tương tác khác chạy song song với các routine tự động, nên lịch sử gần như luôn có khả năng đã có commit mới từ phiên khác kể từ lần kiểm tra trước.
- **Commit + push ngay sau khi ghi (BẮT BUỘC, cùng lý do trên):** bất kỳ phiên nào sửa `CLAUDE.md`/`trading-log.md`/`sandbox-log.md` phải `git commit` và `git push` NGAY trong cùng phiên trước khi kết thúc, không để tồn đọng uncommitted/unpushed sang lần kiểm tra sau — kể cả khi push bị từ chối (non-fast-forward) thì phải pull/merge rồi retry, không được bỏ qua.
- **Phiên cloud (điện thoại / claude.ai/code) PHẢI ghi thẳng vào `main` (mới, 2026-09-23):** phiên cloud mặc định làm việc trên nhánh riêng `claude/*`. Mọi thay đổi `trading-log.md`/`sandbox-log.md`/`CLAUDE.md` phải được commit rồi đưa vào `main` NGAY trong cùng phiên (`git fetch origin main && git checkout -B main origin/main`, ghi log, commit, `git push origin main`; hoặc merge nhánh vào `main` rồi push), KHÔNG để log chỉ nằm trên nhánh `claude/*` và KHÔNG hỏi lại Hogan có muốn merge không. Lý do: routine chỉ đọc `main`; ngày 2026-09-23 phiên điện thoại push log lên nhánh `claude/kiem-tra-838p7r` và chỉ merge sau khi Hogan nhắc. Nếu đó là giao dịch thật, routine sẽ không thấy log (nguy cơ lặp lại sự cố 2026-07-28).
- **Sandbox PHẢI đối chiếu `trading-log.md` trước khi nhận 1 vị thế lạ là của mình:** khi `get_equity_positions` cho thấy 1 symbol không có trong log sandbox, KHÔNG được mặc định coi là "giao dịch sandbox bị lỡ chưa ghi log" ("ghi bù") — phải tra xem symbol đó có phải core-10 vừa mua/đang nắm giữ không trước. Nếu là core-10, sandbox tuyệt đối không được tự ý quản lý/bán vị thế đó (kể cả khi tính circuit breaker chốt lời/dừng hẳn) — chỉ ghi nhận và bỏ qua hoàn toàn.
- **Ngôn ngữ (mới, 2026-08-19):** TẤT CẢ các routine tự động (core-10, sandbox, và bất kỳ routine nào khác đọc file này) phải dùng tiếng Việt cho toàn bộ output — nội dung ghi vào `trading-log.md`/`sandbox-log.md`, nội dung gửi qua `PushNotification`, và mọi phản hồi trong phiên tương tác. Không dùng tiếng Anh trừ khi trích dẫn nguyên văn tên mã/thuật ngữ tài chính không có bản dịch tự nhiên (vd. "stop-loss", "wash sale", tên công ty).

## Ghi log
Sau mỗi phiên phân tích, lưu tóm tắt vào file `trading-log.md`: ngày giờ, đề xuất, quyết định của tôi (yes/no), lý do nếu từ chối.

---
*Lưu ý: Các con số trong file này (% cắt lỗ, tỷ trọng, ngân sách) là điểm khởi đầu tham khảo, cần điều chỉnh theo khẩu vị rủi ro và mục tiêu tài chính cá nhân. Nên tham khảo CPA/tax advisor về ảnh hưởng thuế (wash sale rule) nếu giao dịch tần suất cao.*

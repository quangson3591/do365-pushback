# DO365 — Phản biện độc lập về bản PRD

> **Vai trò**: Tư vấn độc lập (independent consultant)
> **Đối tượng**: Bản `DO365_PRD.md` (v1.0 — 2026-06-06)
> **Mục đích**: Một PRD tốt phải sống sót khi có người cố tình "đánh chìm" sản phẩm. Tài liệu này nêu những điểm yếu mà bản PRD đang né tránh. Cố tình viết cho khó chịu — vì đó là việc của tư vấn.

---

## Tóm tắt một câu
Bản PRD viết rất chỉn chu và mạch lạc, nhưng nó đang trả lời **"xây như thế nào"** trước khi chứng minh được **"có nên xây hay không"**. Phần lớn rủi ro sống-còn nằm ở chiến lược và thị trường, không nằm ở kỹ thuật.

---

## 1. Ba vấn đề sống còn (PRD đang né)

### 1.1 Đang xây trên sân của Microsoft — và cạnh tranh với chính Microsoft
Mọi khách hàng mục tiêu **đã trả tiền** cho **Power Apps + Power Automate + Dataverse + Copilot** trong gói M365 của họ. PRD không trả lời câu hỏi đầu tiên của khách hàng:

> *"Tại sao mua DO365 thay vì tự dựng bằng Power Platform tôi đã có sẵn?"*

Câu "chúng tôi tích hợp với M365 chứ không cạnh tranh" (§3.2) là **ngược**: phần lõi của DO365 (objects + workflow + AI trong Teams) **chính là** phần lõi của Power Platform. Đây là lỗ hổng số 1.

### 1.2 Có đối thủ nội địa làm đúng định vị này: Base.vn
"Nền tảng vận hành cho SME Việt" là toàn bộ pitch của Base.vn — cộng thêm MISA, Lark, Bitrix24, KiotViet ở các lằn ranh kế bên. Một PRD cho sản phẩm vận hành/CRM SME Việt mà **không có một dòng phân tích cạnh tranh** thì chưa thể gọi là "comprehensive"; nó đang thuyết phục những người vốn đã đồng ý.

### 1.3 Đây là câu hỏi "có nên làm không" nhưng được ngụy trang thành "làm thế nào"
Không có bằng chứng nhu cầu ở bất kỳ đâu — không có design partner cụ thể, không có LOI (thư cam kết), không có mức giá đã được kiểm chứng. Các chỉ tiêu KPI (§11) là số tự đặt, không có baseline. Giả định rủi ro nhất ("SME Việt sẽ trả tiền theo seat cho một lớp vận hành trong Teams kèm AI") chưa bao giờ được nêu ra như một **giả định cần kiểm chứng**, càng chưa được test rẻ.

---

## 2. Phạm vi & năng lực đội ngũ

### 2.1 Đây là 4–5 sản phẩm gộp lại
Meta-model engine + workflow/trigger engine + multi-tenant SaaS + Teams app + lớp AI + tích hợp M365. Mỗi cái là một quý công việc. "P0+P1 buildable" trung thực về mặt phân kỳ, nhưng **không** trung thực về **mức độ senior** cần có: tenant isolation, OBO auth, job engine bền vững — đây là việc của kỹ sư nền tảng/bảo mật senior, không phải CRUD junior. PRD không đánh giá liệu đội Đặng Đạt có đủ người làm việc này. **Đây là kịch bản thất bại khả dĩ nhất.**

### 2.2 Tự phản biện lời khuyên trước đó: "multi-tenant từ P0" có thể SAI về mặt thương mại
Về kiến trúc thì sạch. Nhưng nó buộc **admin IT của mỗi khách hàng phải cấp Graph consent rộng ngay ngày đầu** — mà phần lớn SME Việt **không có** IT admin thực thụ. Bức tường consent này sẽ giết onboarding nhanh hơn bất kỳ thiếu sót tính năng nào. "Pilot single-tenant trước, schema sẵn sàng cho multi-tenant" có thể đưa bạn tới doanh thu sớm hơn 3 tháng. PRD đang coi multi-tenant là chuyện đã chốt (D1), trong khi thực ra đó là một **canh bạc go-to-market**, không chỉ là kiến trúc.

---

## 3. Chiến lược & kinh tế

### 3.1 "Mũi nhọn AI" mỏng và không có rào chắn
Hai skill ở P1 (soạn báo giá, tóm tắt khách hàng) đúng là thứ Copilot/ChatGPT đã làm được. "AI làm việc lặt vặt" không phải là lợi thế phòng thủ khi chính kẻ-làm-việc-lặt-vặt được ship miễn phí ngay trong Teams ở quý sau.

### 3.2 Bài toán kinh tế đơn vị chưa được mổ xẻ
Mức sẵn-lòng-trả của SME Việt theo seat là thấp; trong khi đó bạn gánh chi phí hạ tầng SaaS + chi phí Claude theo mức dùng + **một khoản "thuế bảo trì" vĩnh viễn** để chạy theo thay đổi của Graph/Teams/Fluent (Microsoft liên tục đổi và khai tử API). §12 có định hướng giá nhưng không có mô hình chứng minh bài toán "đóng" được. Với đội nhỏ, riêng cái máy chạy bảo trì này đã ngốn phần lớn năng lực.

### 3.3 Phụ thuộc hoàn toàn vào hai nhà cung cấp ngoài tầm kiểm soát
Microsoft (có thể tự ship tính năng, đổi điều khoản API) và Anthropic. Không có xử lý rủi ro chiến lược nào ngoài "trừu tượng hóa provider".

---

## 4. Một điểm kỹ thuật sắc

### 4.1 Archival ở trạng thái TERMINAL là một sự "đảo ngược niềm tin" trong SaaS
Kéo tài liệu của khách hàng **ra khỏi SharePoint của họ**, đưa vào **kho của bạn**, rồi xóa reference (FR-39, kế thừa từ technical guide) là điều ngược với mong muốn của tenant — họ muốn tài liệu nằm trong **M365 của chính họ**, dưới chính sách retention/DLP của họ. Với multi-tenant, đây không chỉ là bug kỹ thuật mà là rủi ro pháp lý/niềm tin kiểu "tại sao nhà cung cấp giữ file của chúng tôi". **Nên bỏ.**

---

## 5. Nếu là tôi, tôi sẽ làm gì

1. **Khoan viết thêm PRD.** Viết một **trang 1 mặt "đặt cược"**: giả định rủi ro nhất, phép thử rẻ nhất, và tiêu chí dừng (kill criterion). Dành 2 tuần tìm **một** SME chịu cam kết pilot **có trả tiền** *trước khi* bắt đầu P0.
2. **Thêm phần phân tích cạnh tranh** (đặc biệt Power Platform + Base.vn). Nếu không nói rõ được vì sao khách chọn DO365 thay vì Power Apps, thì dự án không nên khởi động.
3. **Cân nhắc lại multi-tenant-từ-ngày-0** như một quyết định go-to-market, không chỉ kiến trúc.
4. **Định vị lại mũi nhọn** khỏi "AI + meta-model" (gây ấn tượng, nhưng không phải thứ khách khao khát) sang **một công việc đau, cụ thể, có người trả tiền** — nhiều khả năng là "đội sales thôi để rơi deal" — và chứng minh bằng tay trước.

---

## 6. Lưu ý cân bằng
Tất cả những điều trên **không** có nghĩa là đừng làm. Nó có nghĩa: PRD hiện tại đang lập luận **"làm thế nào"** trước khi giành được **"có nên không"**. Phần ý tưởng và kiến trúc là đáng tin và stack là đúng. Vấn đề là thứ tự: phải kiểm chứng nhu cầu, đối thủ, và kinh tế đơn vị **trước**, rồi mới đổ công sức xây.

> Đã được phản ánh vào PRD: **§2A — Bối cảnh cạnh tranh & vì sao chúng ta thắng** và **§14A — Giả định rủi ro nhất, tiêu chí dừng & các cổng quyết định (gates)**.

---

*Lập ngày 2026-06-06 bởi tư vấn độc lập. Tài liệu phản biện đi kèm `DO365_PRD.md`.*

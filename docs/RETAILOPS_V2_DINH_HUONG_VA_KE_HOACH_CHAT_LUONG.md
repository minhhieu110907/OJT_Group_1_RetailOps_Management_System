# RETAILOPS V2.0 — ĐỊNH HƯỚNG PHÁT TRIỂN VÀ KẾ HOẠCH NÂNG CAO CHẤT LƯỢNG

> **Thông điệp phát triển:** RetailOps V2.0 chuyển từ việc chỉ ghi nhận
> hàng nhập, hàng bán và số lượng tồn sang giúp cửa hàng theo dõi được
> giá vốn, giá trị hàng tồn và lợi nhuận gộp theo từng sản phẩm — trên
> nền dữ liệu có thể kiểm tra và truy vết.
>
> **Trạng thái tài liệu:** Đề xuất phạm vi V2.0 để nhóm thống nhất trước
> khi triển khai. Đây chưa phải đặc tả kỹ thuật cuối cùng.
>
> **Ngày cập nhật:** 06/12/2026  
> **Phạm vi:** Cải tiến nghiệp vụ, giao diện liên quan và chất lượng kỹ
> thuật có chọn lọc.

------------------------------------------------------------------------

## 1. Tóm tắt định hướng

RetailOps V1.0 đã có những luồng vận hành cốt lõi: quản lý sản phẩm,
nhập hàng, tồn kho, bán hàng tại quầy, hủy đơn, báo cáo vận hành và một
số chức năng hỗ trợ. Báo cáo review mã nguồn ngày 02/12/2026 cũng đánh
giá backend có tổ chức theo nghiệp vụ và xử lý khá kỹ các thao tác ảnh
hưởng đến doanh thu, tồn kho, giao dịch và yêu cầu gửi lặp.

Tuy nhiên, V1.0 chưa nối được dữ liệu giá mua từ phiếu nhập với giá vốn
của hàng bán ra và giá trị của hàng còn trong kho. Vì vậy, hệ thống chưa
đủ cơ sở để tính lợi nhuận gộp theo từng sản phẩm một cách nhất quán.
Báo cáo review đồng thời chỉ ra hai vấn đề hiển thị Dashboard và một số
điểm cần cải thiện ở kiểm thử, tải mã và khả năng bảo trì frontend.

V2.0 đề xuất hai luồng công việc:

| Luồng                               | Mục tiêu                                                                                                                                           | Kết quả mong muốn                                                                                                                            |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| **A. Nâng cấp nghiệp vụ cốt lõi**   | Hoàn thiện cách tính và theo dõi giá vốn từ lúc nhập, trong kho, đến lúc bán.                                                                      | Có giá trị hàng tồn, giá vốn hàng bán và lợi nhuận gộp theo sản phẩm; các con số có nguồn để kiểm tra.                                       |
| **B. Nâng cao chất lượng hệ thống** | Khắc phục các lỗi và điểm yếu đã được ghi nhận trong review V1.0, ưu tiên phần ảnh hưởng tới độ tin cậy dữ liệu và trải nghiệm đang được nâng cấp. | Dashboard không diễn giải sai dữ liệu; test frontend không bị bỏ sót; màn hình và bundle được tổ chức hợp lý hơn; thay đổi V2.0 an toàn hơn. |

Hai luồng này cần được quản lý riêng trong kế hoạch và tiêu chí nghiệm
thu. Không nên biến V2.0 thành đợt viết lại toàn bộ hệ thống.

## 2. Bối cảnh thị trường và vấn đề đặt ra

Các hộ kinh doanh nhỏ chịu áp lực từ doanh thu, biên lợi nhuận và chi
phí đầu vào. Khi lợi nhuận mỏng, người quản lý cần hiểu tiền đang nằm
trong hàng tồn và sản phẩm nào đang tạo ra lợi nhuận, thay vì chỉ nhìn
doanh thu hoặc số lượng còn lại.

Một số nguồn nghiên cứu cung cấp bối cảnh:

| Nguồn                                                                              | Kết quả được công bố                                                                                                                                                           | Ý nghĩa đối với định hướng                                               |
|------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| **VCCI – Khảo sát hộ kinh doanh năm 2026**                                         | Khảo sát thu thập phản hồi của 1.001 hộ kinh doanh tại 34 tỉnh, thành từ tháng 02 đến tháng 04/2026. Trong năm 2025, 81,5% hộ ghi nhận doanh thu giảm; 73,7% ở mức “lãi ít”; 59,3% đánh giá khó khăn đầu vào ở mức “ảnh hưởng lớn/nghiêm trọng”.              | Cho thấy áp lực về doanh thu, lợi nhuận và chi phí hàng hóa đầu vào.     |
| **CARE – Nghiên cứu hành vi tài chính của cơ sở kinh doanh siêu nhỏ tại Việt Nam** | Nghiên cứu nêu tình trạng vùng đệm tiền mặt mỏng, lập kế hoạch tài chính mang tính phản ứng và dữ liệu ghi chép phân tán giữa sổ giấy, điện thoại, trí nhớ hoặc nhiều công cụ. | Gợi ý giá trị của dữ liệu kinh doanh tập trung, nhất quán và dễ tra cứu. |

**Giới hạn của bằng chứng:** Các nghiên cứu trên phản ánh bối cảnh kinh
doanh chung. Chúng không trực tiếp chứng minh rằng các hộ kinh doanh
đang tìm mua phần mềm tính giá vốn bình quân hoặc báo cáo lợi nhuận theo
SKU. Lý do trực tiếp để RetailOps chọn hướng này đến từ việc rà soát dữ
liệu và chức năng hiện có của chính V1.0.

## 3. V1.0 đang có gì và review đã phát hiện gì?

### 3.1. Nền tảng nghiệp vụ đã có

Theo báo cáo review mã nguồn ngày 02/12/2026, tại commit
`11c295b64216b41411596b641c1fab22de368eda` trên `develop`, hệ thống có
các nhóm chức năng chính:

- Tài khoản, đăng nhập, phân quyền và quy trình quản lý nhân viên.
- Quản lý sản phẩm, danh mục và nhà cung cấp.
- Lập, sửa, hủy phiếu nhập nháp; xác nhận nhập kho và chống xử lý lặp.
- Tra cứu tồn kho, cảnh báo tồn thấp, điều chỉnh tồn và lịch sử biến
  động số lượng.
- POS, tạo đơn hàng, kiểm tra giá và tồn khi thanh toán; hủy đơn theo
  quyền và hoàn tồn kho trong giao dịch.
- Dashboard quản trị, API báo cáo doanh thu/đơn hàng và các chức năng hỗ
  trợ AI, thông báo.

Backend được tổ chức theo module nghiệp vụ. Review ghi nhận checkout và
hủy đơn có transaction rõ ràng, sử dụng cơ chế idempotency; xác nhận
phiếu nhập có khóa bản ghi. Đây là nền tảng cần kế thừa, không phải lý
do để thay đổi kiến trúc tổng thể.

### 3.2. Khoảng trống về giá vốn và lợi nhuận

| Dữ liệu hiện có ở V1.0                                                         | Khoảng trống                                                                   | Hệ quả                                                                                 |
|--------------------------------------------------------------------------------|--------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| Chi tiết phiếu nhập lưu giá mua của sản phẩm trong lần nhập đó.                | Chưa có một cơ chế giá vốn bình quân xuyên suốt các lần nhập.                  | Không có cơ sở thống nhất để định giá lượng hàng còn trong kho khi giá mua thay đổi.   |
| Chi tiết đơn bán lưu mã hàng, tên hàng, số lượng và giá bán tại thời điểm bán. | Chưa lưu giá vốn của lượng hàng đã bán tại thời điểm giao dịch.                | Không thể tính giá vốn hàng bán và lợi nhuận gộp theo sản phẩm một cách đáng tin cậy.  |
| Tồn kho theo dõi số lượng và lịch sử biến động số lượng.                       | Chưa theo dõi đầy đủ giá trị tiền của hàng tồn và biến động giá trị tương ứng. | Biết còn bao nhiêu hàng nhưng chưa biết lượng hàng đó đang đại diện cho bao nhiêu vốn. |
| Có dữ liệu đơn hàng và các API báo cáo vận hành.                               | Giá vốn chưa được nối vào luồng báo cáo.                                       | Báo cáo doanh thu không đồng nghĩa với báo cáo lợi nhuận.                              |

### 3.3. Những phát hiện kỹ thuật từ báo cáo review

Báo cáo review ghi nhận các vấn đề sau:

| Phát hiện                                                                                                                                                                                        | Mức ảnh hưởng được review đánh giá | Điều cần khắc phục                                                                                                                                |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Dashboard có thể giữ kỳ báo cáo cũ nếu trang được mở qua nửa đêm; nút làm mới vẫn có thể dùng khoảng ngày cũ.                                                                                    | Cao                                | Tính lại kỳ báo cáo tại thời điểm làm mới và kiểm thử ranh giới ngày theo giờ Việt Nam.                                                           |
| Lỗi tải danh sách đơn có thể bị chuyển thành danh sách rỗng, khiến người quản lý hiểu nhầm là chưa có giao dịch.                                                                                 | Cao                                | Phân biệt lỗi tải dữ liệu với trạng thái tải thành công nhưng không có dữ liệu; có thao tác thử lại.                                              |
| `PurchaseList.jsx` dài khoảng 2.369 dòng và `PosPage.jsx` dài khoảng 1.705 dòng.                                                                                                                 | Trung bình                         | Tách dần theo luồng nghiệp vụ, có kiểm thử hành vi bảo vệ trước khi thay đổi cấu trúc.                                                            |
| Bundle JavaScript được ghi nhận khoảng 1,96 MB, tương đương 543 KB gzip; nhiều màn hình và ExcelJS được nạp sớm.                                                                                 | Trung bình                         | Tải mã theo màn hình và chỉ tải thư viện xuất Excel khi người dùng thực sự xuất file.                                                             |
| Lệnh `npm test` liệt kê test thủ công, bỏ qua một số file test; một số test chỉ kiểm tra chuỗi trong JSX.                                                                                        | Trung bình                         | Tự động phát hiện test và tăng kiểm thử hành vi người dùng ở các luồng quan trọng.                                                                |
| Trạng thái tài liệu chưa khớp hoàn toàn với giao diện: API Dashboard/Analytics đã có, nhưng route `/analytics` được review ghi nhận vẫn là trang giữ chỗ; README cũng còn mô tả API đang review. | Cần xác minh và đồng bộ            | Khi lập kế hoạch giao diện V2.0, phải phân biệt API đã có với màn hình người dùng đã sử dụng được; cập nhật tài liệu trạng thái sau khi xác minh. |

### 3.4. Giới hạn của kết quả review

Báo cáo review ghi nhận 438 ca test frontend pass khi chạy toàn bộ các
file `src/__tests__/*.test.js`; lint và production build thành công,
nhưng lint có 28 cảnh báo. Backend lint/format pass; 761 ca unit/API
pass sau khi chạy lại hai ca Gemini với biến proxy được loại khỏi tiến
trình test. Hai workflow tích hợp MySQL, Redis và RabbitMQ trên GitHub
Actions thành công.

Tuy nhiên, báo cáo nêu rõ stack tích hợp và UAT trình duyệt chưa được
chạy lại riêng trong phiên review. Vì vậy, không được diễn giải kết quả
này thành bằng chứng rằng mọi luồng đã được nghiệm thu E2E ở thời điểm
review.

**Nguồn baseline review:** `RetailOps_Bao_cao_review_source.md`, ngày
02/12/2026, commit `11c295b64216b41411596b641c1fab22de368eda`.

## 4. Thông điệp và cách V2.0 giải quyết vấn đề

**RetailOps V2.0 tập trung giải quyết một bài toán nghiệp vụ xuyên suốt:
xây dựng cơ sở giá vốn có thể kiểm tra từ nhập hàng đến bán hàng, để xác
định giá trị hàng tồn và lợi nhuận gộp theo từng sản phẩm.**

Quy trình dự kiến:

1.  **Khi nhập hàng:** Ghi nhận giá mua của lần nhập và cập nhật giá vốn
    bình quân theo quy tắc đã thống nhất.
2.  **Khi lưu kho:** Theo dõi đồng thời số lượng và giá trị tiền của
    hàng còn lại.
3.  **Khi bán hàng:** Ghi nhận giá vốn của hàng đã bán ngay tại thời
    điểm giao dịch; không tính lại đơn cũ theo giá nhập mới.
4.  **Khi điều chỉnh hoặc hủy đơn:** Ghi nhận nguồn phát sinh và thay
    đổi tương ứng; bảo đảm số lượng và giá trị được cập nhật nhất quán.
5.  **Khi xem báo cáo:** Tổng hợp doanh thu, giá vốn hàng bán, lợi nhuận
    gộp và tỷ lệ lợi nhuận gộp theo sản phẩm; cho phép tra cứu nguồn
    hình thành số liệu.

Phương pháp dự kiến là **giá vốn bình quân di động (Moving Weighted
Average – MWA)**. Sau mỗi lần nhập kho hợp lệ, hệ thống tính lại giá vốn
bình quân của lượng hàng còn trong kho dựa trên giá trị và số lượng
trước nhập cùng giá trị và số lượng nhập thêm.

Đây là phương pháp quản trị trong phạm vi dự án. Không mặc nhiên xem báo
cáo V2.0 là báo cáo kế toán hoặc kết luận rằng hệ thống đáp ứng một chế
độ kế toán/pháp lý cụ thể.

## 5. Các hạng mục nghiệp vụ V2.0

| Hạng mục                              | Nền tảng V1.0                                                                                                | Vì sao cần cải tiến                                                                                    | Mức cải tiến V2.0                                                                                                                  |
|---------------------------------------|--------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| **1. Tính giá vốn bình quân**         | Phiếu nhập lưu giá mua theo từng lần nhập.                                                                   | Giá mua có thể thay đổi; chỉ lưu từng giá mua chưa đủ để định giá thống nhất lượng hàng còn trong kho. | Bổ sung cách tính MWA và quy tắc cập nhật sau mỗi lần nhập được xác nhận.                                                          |
| **2. Ghi nhận giá vốn khi bán**       | Chi tiết đơn bán lưu thông tin sản phẩm, số lượng và giá bán tại thời điểm bán.                              | Thiếu giá vốn tại thời điểm bán nên chưa xác định được giá vốn hàng bán và lợi nhuận gộp.              | Lưu giá vốn đơn vị và tổng giá vốn trên dòng đơn bán tại thời điểm checkout; không viết lại số liệu lịch sử khi giá nhập thay đổi. |
| **3. Tính giá trị hàng tồn kho**      | Đã theo dõi số lượng tồn và biến động số lượng.                                                              | Số lượng tồn không cho biết số vốn đang nằm trong hàng hóa.                                            | Tính giá trị tồn kho theo sản phẩm và tổng kho dựa trên số lượng cùng giá vốn tương ứng.                                           |
| **4. Đối chiếu số lượng và giá trị**  | Đã có phiếu nhập, đơn bán, điều chỉnh và lịch sử biến động số lượng.                                         | Chưa đối chiếu đầy đủ giá trị tiền trước/sau các giao dịch kho.                                        | Mở rộng đối chiếu số lượng – giá trị; phát hiện sai lệch và truy về giao dịch nguồn.                                               |
| **5. Báo cáo hiệu quả theo sản phẩm** | Đã có dữ liệu sản phẩm, đơn hàng và doanh thu.                                                               | Doanh thu cao không đồng nghĩa lợi nhuận gộp cao; thiếu giá vốn làm kết quả lợi nhuận không đáng tin.  | Hiển thị doanh thu, giá vốn hàng bán, lợi nhuận gộp và tỷ lệ lợi nhuận gộp theo sản phẩm.                                          |
| **6. Lịch sử giá vốn và tồn kho**     | Đã có lịch sử phiếu nhập, đơn hàng và biến động tồn.                                                         | Người quản lý cần biết vì sao giá vốn hoặc giá trị tồn thay đổi.                                       | Bổ sung tra cứu lịch sử, liên kết về phiếu nhập, đơn bán hoặc điều chỉnh liên quan.                                                |
| **7. Bảng tổng quan quản lý**         | Đã có Dashboard và API báo cáo vận hành; route Analytics cần được xác minh tình trạng giao diện theo review. | Chưa có đầy đủ chỉ số giá vốn, giá trị tồn và lợi nhuận; hai lỗi Dashboard mức cao đã được review nêu. | Mở rộng phần báo cáo liên quan, xử lý hai lỗi Dashboard và hiển thị rõ mức độ đầy đủ của dữ liệu giá vốn.                          |

**Cách hiểu chỉ số:** Lợi nhuận gộp = doanh thu bán hàng − giá vốn hàng
bán. Tỷ lệ lợi nhuận gộp = lợi nhuận gộp / doanh thu bán hàng (có xử lý
trường hợp doanh thu bằng 0). Đây không phải lợi nhuận ròng vì chưa trừ
tiền thuê, lương, điện nước, phí vận hành, thuế và các chi phí khác.

## 6. Các phát hiện review và kế hoạch xử lý trong V2.0

Đây là bảng nối trực tiếp từ review V1.0 sang yêu cầu triển khai và điều
kiện kiểm chứng của V2.0.

| Phát hiện từ review                                                                         | Hướng xử lý trong V2.0                                                                                                           | Điều kiện nghiệm thu                                                                                                            | Mức ưu tiên đề xuất                |
|---------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Dashboard giữ kỳ báo cáo cũ qua nửa đêm.                                                    | Tính lại khoảng ngày ở thời điểm người dùng làm mới hoặc tải lại dữ liệu; thống nhất múi giờ `Asia/Ho_Chi_Minh`.                 | Có test mô phỏng thời điểm trước và sau 00:00; kỳ báo cáo và dữ liệu truy vấn phải khớp ngày mới.                               | **Bắt buộc**                       |
| Lỗi API danh sách đơn bị hiển thị như không có giao dịch.                                   | Có trạng thái tải, tải thành công không có dữ liệu và tải thất bại riêng; cung cấp nút thử lại.                                  | Khi API lỗi, giao diện hiển thị lỗi; chỉ hiển thị “chưa có giao dịch” khi API trả về thành công với danh sách rỗng.             | **Bắt buộc**                       |
| `npm test` bỏ sót test do danh sách file viết thủ công.                                     | Chuyển sang cơ chế tự phát hiện toàn bộ file test theo quy ước của dự án; bảo đảm CI chạy cùng tập test.                         | Thêm một file test mới không cần sửa script thủ công mà vẫn được chạy; CI thể hiện kết quả của toàn bộ test frontend.           | **Bắt buộc**                       |
| Một số test chỉ kiểm tra chuỗi JSX.                                                         | Ưu tiên kiểm thử hành vi người dùng cho các luồng Dashboard, nhập hàng và POS quan trọng.                                        | Test xác nhận thao tác, trạng thái tải/lỗi và kết quả hiển thị; không chỉ xác nhận một chuỗi có xuất hiện trong source.         | **Bắt buộc với luồng bị thay đổi** |
| Bundle frontend lớn và ExcelJS tải sớm.                                                     | Lazy-load theo màn hình/route; chỉ import ExcelJS khi thao tác xuất Excel được gọi.                                              | Production build tạo các chunk theo màn hình; báo cáo kích thước build trước/sau và xác nhận chức năng xuất file vẫn hoạt động. | **Nên làm**                        |
| Hai màn hình nhập hàng và POS quá dài, khó bảo trì.                                         | Tách dần các phần có ranh giới nghiệp vụ rõ, ưu tiên phần phải sửa để phục vụ V2.0.                                              | Test hành vi hiện tại vẫn pass; không đổi luồng nghiệp vụ ngoài phạm vi; không gom thành một đợt viết lại lớn.                  | **Làm có chọn lọc**                |
| API báo cáo có nhưng route Analytics còn là trang giữ chỗ theo review; README chưa đồng bộ. | Xác minh lại route và API trên `develop`; nối các màn hình báo cáo V2.0 vào API đã có khi phù hợp; cập nhật tài liệu trạng thái. | Có bằng chứng route hiển thị dữ liệu thật, không dùng mock/silent fallback; README và tài liệu không ghi sai trạng thái.        | **Bắt buộc xác minh**              |

### Nguyên tắc ưu tiên

- Hai lỗi Dashboard mức cao và việc bảo đảm test không bị bỏ sót phải
  được xử lý trong phạm vi V2.0.
- Tối ưu tải mã nên thực hiện vì tương đối độc lập và giảm chi phí tải
  ban đầu, nhưng cần đo build trước/sau thay vì đặt mục tiêu tùy ý.
- Không bắt buộc tách toàn bộ `PurchaseList.jsx` và `PosPage.jsx` nếu
  phần đó không bị V2.0 tác động. Ưu tiên tách đúng phần đang sửa và có
  test bảo vệ.
- Không đặt mục tiêu “xóa sạch 28 cảnh báo lint” một cách máy móc. Cần
  rà soát cảnh báo trong khu vực được sửa, xử lý cảnh báo có rủi ro hành
  vi hoặc chất lượng thực tế.

## 7. Phạm vi giao diện V2.0

V2.0 không thiết kế lại toàn bộ frontend. Phạm vi giao diện tập trung ở
khu vực Dashboard, báo cáo và tồn kho:

| Màn hình                       | Nội dung dự kiến                                                                                                                                              |
|--------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Bảng tổng quan**             | Tối đa bốn nhóm chỉ số chính: doanh thu, lợi nhuận gộp kèm độ bao phủ giá vốn, số đơn và giá trị hàng tồn. Bộ lọc thời gian phải thống nhất múi giờ Việt Nam. |
| **Hiệu quả theo sản phẩm**     | Danh sách sản phẩm với doanh thu, giá vốn hàng bán, lợi nhuận gộp và tỷ lệ lợi nhuận gộp. Có thể sắp xếp để nhận biết sản phẩm đóng góp nhiều hoặc ít.        |
| **Giá trị hàng tồn kho**       | Số lượng tồn, giá vốn bình quân và giá trị tiền của lượng hàng còn lại theo sản phẩm.                                                                         |
| **Lịch sử giá vốn và tồn kho** | Các lần nhập, bán, hủy đơn và điều chỉnh làm thay đổi số lượng hoặc giá trị; có liên kết về giao dịch nguồn.                                                  |

### Quy tắc hiển thị dữ liệu

- Không được tự động xem giá vốn chưa có là 0. Giá trị chưa biết khác
  với giá vốn bằng 0.
- Cần thể hiện trạng thái độ bao phủ giá vốn: **đã xác định**, **ước
  tính** hoặc **chưa xác định**; chỉ tính tỷ lệ/lợi nhuận trên phạm vi
  dữ liệu phù hợp và phải giải thích rõ.
- Không đặt tên chỉ số là “doanh thu thuần” nếu hệ thống chưa xử lý đầy
  đủ các khoản giảm trừ, thuế và hoàn tiền tương ứng.
- Không gọi lợi nhuận gộp là lợi nhuận ròng.
- Tái sử dụng bố cục, component, điều hướng và API client hiện có; chỉ
  thay đổi khu vực cần thiết.

## 8. Nguyên tắc dữ liệu và kỹ thuật cần giữ

Các nguyên tắc dưới đây là rào chắn để tính giá vốn không làm sai dữ
liệu bán hàng hoặc tồn kho. Chi tiết tên cột, migration và hợp đồng API
sẽ được chốt trong tài liệu thiết kế kỹ thuật trước khi triển khai.

### 8.1. Một nguồn giá vốn nhất quán

- MWA được tính từ số lượng và giá trị hàng tồn trước/sau lần nhập được
  xác nhận.
- Giá vốn và số lượng tồn phải được cập nhật trong cùng transaction, với
  cơ chế khóa/kiểm soát phiên bản phù hợp.
- Định hướng thiết kế là lưu trạng thái giá trị hiện tại cùng bản ghi
  tồn kho của sản phẩm, tránh tạo một số dư giá trị độc lập có thể lệch
  với số lượng. Cấu trúc cuối cùng phải được xác nhận bằng thiết kế DB
  và kiểm thử MySQL.
- Lịch sử biến động kho cần truy vết được cả thay đổi số lượng và thay
  đổi giá trị; không sửa/xóa lịch sử giao dịch đã ghi nhận chỉ để khớp
  con số cuối.

### 8.2. Giá vốn tại thời điểm bán phải bất biến

- Mỗi dòng đơn hàng cần lưu giá vốn được áp dụng tại thời điểm checkout.
- Khi giá nhập mới làm thay đổi MWA hiện tại, đơn hàng cũ vẫn giữ nguyên
  giá vốn đã ghi nhận.
- Hủy đơn phải hoàn tồn đúng một lần và phần giá trị được hoàn cần dựa
  trên giá vốn đã chụp của đơn, không lấy giá vốn bình quân mới để tính
  lại giao dịch cũ.
- Chức năng trả hàng sau bán là nghiệp vụ riêng; không tự động coi việc
  hủy đơn hiện có là đã hỗ trợ đầy đủ quy trình trả hàng.

### 8.3. Không biến dữ liệu thiếu thành số 0

- `NULL`/chưa xác định phải khác với giá trị 0 có ý nghĩa nghiệp vụ.
- V1.0 có thể có đơn giá nhập bằng 0; cần xác định đó là giá vốn 0 hợp
  lệ hay dữ liệu chưa đủ, không suy diễn chỉ từ con số.
- Báo cáo phải tính và hiển thị độ bao phủ giá vốn; không cộng các dòng
  chưa xác định vào giá vốn bằng 0 để làm tăng lợi nhuận giả tạo.

### 8.4. Các quy tắc cần chốt trước khi code

- Cách tính MWA khi xác nhận phiếu nhập và khi có nhiều dòng cùng một
  sản phẩm.
- Chi phí vận chuyển/chi phí mua hàng phụ có được phân bổ vào giá vốn
  hay không.
- Cách xử lý hủy đơn hiện có, hàng tặng kèm và điều chỉnh tăng/giảm tồn.
- Quy tắc định giá khi kiểm kê phát hiện thừa/thiếu.
- Cách xử lý dữ liệu giá vốn cũ chưa đủ căn cứ để tái dựng.
- Chính sách làm tròn tiền và độ chính xác của giá vốn bình quân.

Không đưa vào V2.0 chức năng sửa lại hàng loạt toàn bộ lịch sử giá vốn
đã phát sinh. Các giao dịch lịch sử không đủ căn cứ phải được đánh dấu
rõ, không tự động bịa ra giá vốn.

### 8.5. Kiểm soát giao dịch đồng thời

Nhập hàng, bán hàng và điều chỉnh có thể cùng tác động đến một sản phẩm.
V2.0 phải cập nhật số lượng và giá trị một cách nguyên tử, tuân thủ thứ
tự khóa nhất quán và giữ cơ chế idempotency ở các thao tác có thể được
gửi lại.

Các tình huống cạnh tranh phải được kiểm thử trên MySQL thật, không chỉ
dùng SQLite hoặc mock để kết luận tính đúng đắn của khóa và transaction.

## 9. Những gì V2.0 kế thừa từ V1.0

- Quản lý sản phẩm, danh mục, nhà cung cấp, phiếu nhập, đơn bán và tồn
  kho.
- Dữ liệu giá mua trên chi tiết phiếu nhập và thông tin giá bán trên chi
  tiết đơn hàng.
- Luồng xác nhận phiếu nhập, checkout, hủy đơn và điều chỉnh tồn kho
  đang có.
- Lịch sử biến động kho, cơ chế transaction, khóa dữ liệu, stock version
  và idempotency đã được xây dựng.
- Đăng nhập, phân quyền, bảo vệ API và ghi nhận hoạt động.
- Hạ tầng Docker, MySQL, Redis, RabbitMQ/Celery và các thành phần xử lý
  nền hiện có.
- API client, component dùng chung, hệ thống điều hướng và các màn hình
  vận hành hiện tại.

V2.0 cần kiểm tra lại từng điểm tại mã nguồn `develop` khi bắt đầu triển
khai. Tài liệu review là ảnh chụp tại một commit, không thay thế việc
xác minh runtime hoặc migration hiện hành.

## 10. Ngoài phạm vi V2.0

Để giữ mục tiêu trong khung thời gian ngắn, các hạng mục sau không phải
trọng tâm của giai đoạn này:

- Dự báo nhu cầu, tự động đề xuất nhập hàng nâng cao hoặc trợ lý AI mới.
- Phân tích lợi nhuận theo nhân viên hoặc ca làm.
- Quản lý nhiều chi nhánh/nhiều kho.
- Quản lý theo số sê-ri, lô hàng hoặc hạn sử dụng.
- Quy trình trả hàng/hoàn tiền đầy đủ nếu chưa được đưa vào yêu cầu
  riêng.
- Thuế, hóa đơn điện tử hoặc tuyên bố tuân thủ kế toán/pháp lý.
- Viết lại POS, nhập hàng hoặc toàn bộ frontend.
- Chuyển kiến trúc Modular Monolith sang Microservices.
- Dashboard nhiều biểu đồ không trực tiếp phục vụ câu hỏi quản lý đã xác
  định.

## 11. Điều kiện nghiệm thu V2.0

V2.0 không được nghiệm thu chỉ vì các màn hình đã hiển thị hoặc CI xanh.
Các nhóm điều kiện tối thiểu:

### 11.1. Nghiệp vụ và dữ liệu

- Kiểm chứng MWA qua nhiều lần nhập với đơn giá khác nhau.
- Giá vốn của đơn hàng cũ không thay đổi sau khi có lần nhập mới.
- Giá trị tồn kho khớp với số lượng và giá vốn theo quy tắc đã chốt.
- Hủy đơn không hoàn tồn hoặc hoàn giá trị lặp khi gửi lại request.
- Điều chỉnh tồn có nguyên nhân, người thực hiện và ảnh hưởng giá trị có
  thể truy vết.
- Dữ liệu giá vốn thiếu/ước tính/đã xác định được phân biệt; không mặc
  định dữ liệu thiếu bằng 0.

### 11.2. Tính đồng thời và tính toàn vẹn

- Có kiểm thử MySQL cho nhập hàng và bán hàng đồng thời trên cùng sản
  phẩm.
- Có kiểm thử rollback khi một bước trong transaction thất bại.
- Có kiểm thử idempotency khi request bị gửi lại.
- Đối chiếu được tổng số lượng và giá trị giữa trạng thái tồn kho hiện
  tại với các biến động phát sinh trong phạm vi dữ liệu có thể kiểm
  chứng.

### 11.3. Dashboard và frontend

- Test ranh giới ngày qua 00:00 theo `Asia/Ho_Chi_Minh`.
- Test phân biệt API lỗi với danh sách rỗng thực sự.
- `npm test` và CI chạy toàn bộ test frontend theo cơ chế tự phát hiện.
- Các luồng quan trọng được kiểm thử hành vi, đặc biệt nơi có thay đổi
  trong V2.0.
- Có bằng chứng build trước/sau cho lazy-load và tải ExcelJS theo nhu
  cầu.
- Các phần POS/nhập hàng được tách phải giữ nguyên hành vi đã có.

### 11.4. Kiểm chứng và tài liệu

- Alembic clean upgrade thành công trên MySQL.
- Các test unit/API và integration phù hợp với phạm vi đều có kết quả
  được ghi lại.
- Kiểm thử browser/UAT cho các luồng V2.0 được thực hiện riêng; không
  dùng kết quả CI làm bằng chứng thay thế.
- API contract, migration, hướng dẫn chạy và trạng thái triển khai được
  cập nhật để không mâu thuẫn với mã nguồn.

## 12. Khung thời gian và nguyên tắc triển khai

Khung kế hoạch đã thống nhất trước đó là **17 ngày triển khai chính và 3
ngày dự phòng**, với mục tiêu hoàn thành phần chính trước mốc 19/12/2026
và dùng phần dự phòng đến 22/12/2026 khi cần. Do thời điểm cập nhật tài
liệu là 06/12/2026, nhóm cần cập nhật lại số ngày thực tế còn lại trong
bảng công việc; không mặc định toàn bộ 17 ngày vẫn còn nguyên.

Nguyên tắc triển khai:

1.  Chốt quy tắc giá vốn và các trường hợp ngoại lệ trước khi migration.
2.  Chốt hợp đồng API và cấu trúc dữ liệu trước khi frontend tích hợp
    thật.
3.  Làm giá vốn, giá trị tồn và snapshot COGS trước báo cáo lợi nhuận.
4.  Sửa hai lỗi Dashboard mức cao và bảo đảm test frontend không bị bỏ
    sót.
5.  Làm UI theo dữ liệu thật; không dùng dữ liệu mock làm bằng chứng
    nghiệm thu.
6.  Dùng thời gian dự phòng để xử lý lỗi, không mở rộng thêm tính năng
    mới.

## 13. Kết luận

RetailOps V2.0 không hướng tới việc bổ sung thật nhiều màn hình. Trọng
tâm là hoàn thiện dữ liệu giá vốn từ nhập hàng đến bán hàng để người
quản lý biết hàng tồn đang có giá trị bao nhiêu và từng sản phẩm tạo ra
bao nhiêu lợi nhuận gộp.

Song song, V2.0 cần khắc phục những lỗi Dashboard mức cao, bảo đảm test
frontend không bị bỏ sót và cải thiện có chọn lọc hiệu năng/khả năng bảo
trì. Như vậy, phiên bản mới không chỉ có thêm năng lực nghiệp vụ mà còn
đáng tin cậy hơn ở những phần được nâng cấp — mà không phải viết lại
toàn bộ V1.0.

------------------------------------------------------------------------

## Tài liệu tham khảo

1.  **VCCI**, [“Sức khỏe” hộ kinh doanh suy giảm, phần lớn chỉ lãi mỏng
    hoặc hòa
    vốn](https://vcci.com.vn/news/suc-khoe-ho-kinh-doanh-suy-giam-phan-lon-chi-lai-mong-hoac-hoa-von),
    công bố kết quả khảo sát hộ kinh doanh năm 2026.
2.  **VCCI**, [Báo cáo Kinh tế tư nhân Việt Nam 2025 và kết quả khảo sát
    hộ kinh
    doanh](https://api.vcci.com.vn/storage/filesvcci/6a06e39373a14.pdf),
    xem mục 3.2.2 (trang báo cáo 82) về kết quả lãi/lỗ và biến động doanh thu; mục 3.2.3 (trang báo cáo 84) về khó khăn đầu vào.
3.  **CARE in Vietnam**, [Small Book, Big Change: A Study of Financial
    Behaviors among Microbusinesses in
    Vietnam](https://www.care.org.vn/en/microbusinesses-manage-finance/),
    nghiên cứu về quản lý dòng tiền, ghi chép tài chính và việc sử dụng
    công cụ số của cơ sở kinh doanh siêu nhỏ.
4.  **Nguồn review nội bộ:** `RetailOps_Bao_cao_review_source.md`, ngày
    02/12/2026, review tại commit
    `11c295b64216b41411596b641c1fab22de368eda`.
5.  **Repository:** [RetailOps Management
    System](https://github.com/minhhieu110907/OJT_Group_1_RetailOps_Management_System),
    nhánh `develop`.
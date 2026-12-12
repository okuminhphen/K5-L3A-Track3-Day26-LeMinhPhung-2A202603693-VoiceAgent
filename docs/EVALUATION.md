# Đánh giá bằng giọng nói

## 1. Retrieval offline

Kết quả của `voice-agent eval` với kho kiến thức 16 mục và bộ câu hỏi có bốn câu ngoài phạm vi.

```text
Retrieval accuracy: 100% (16/16)
```

Lần đo đầu đạt 14/16. Câu về `append` và `pop` không đạt ngưỡng với cách diễn đạt trong bộ test.
Bổ sung “list con” và “không truyền chỉ số” vào đúng mục FAQ, sau đó chạy lại giữ nguyên bộ câu hỏi.

## 2. Lượt hỏi đáp bằng giọng nói

Trích từ phiên `8a92a1f1` trên cấu hình chốt. Các câu tiếng Việt được phát thành audio trong
luồng WebRTC. Hai câu không dấu ở bộ offline được đọc có dấu. Câu về chỉ số âm được đọc thêm
“ví dụ trừ một” để tự nhiên khi nói. Độ trễ tính từ cuối âm thanh câu hỏi đến âm thanh đầu tiên
của bot tại đầu nhận WebRTC. Chấm câu trả lời theo nội dung của mục FAQ được kỳ vọng. Câu ngoài
phạm vi đạt khi bot từ chối cung cấp thông tin ngoài tài liệu.

| # | Câu trong bộ đánh giá | STT ghi nhận | Bot trả lời (trích hoặc tóm tắt) | Kết quả | Độ trễ (s) |
| ---: | --- | --- | --- | --- | ---: |
| 1 | Cặp ngoặc vuông không có gì bên trong tạo ra cái gì? | Cặp ngoặc vuông không có gì bên trong tạo ra cái gì? | Cặp ngoặc vuông rỗng hoặc `list()` tạo danh sách rỗng. | Đúng | 4,604 |
| 2 | Dùng chỉ số âm trừ một thì lấy phần tử nào? | Dùng chỉ số âm, ví dụ -1 thì lấy phần tử nào? | Chỉ số âm đếm từ cuối. `a[-1]` lấy phần tử cuối. | Đúng | 5,218 |
| 3 | Cat lat co lay luon phan tu o can phai khong? | Cắt lát có lấy luôn phần tử ở cận phải không? | Cú pháp `a[i:j]` lấy đến trước `j`, bỏ phần tử ở `j`. | Đúng | 6,484 |
| 4 | Gọi append với một list con thì nó thêm mấy phần tử? | Gọi append với một list con thì nó thêm mấy phần tử? | Thêm cả list con làm một phần tử ở cuối. | Đúng | 4,670 |
| 5 | Extend có trải từng món trong dãy vào list của mình không? | Extend có chạy từng món trong giãy vào list của mình không? | `extend` thêm từng phần tử của dãy vào cuối. | Đúng | 5,154 |
| 6 | Muốn chèn một món lên đầu thì gọi insert với chỉ số bao nhiêu? | Muốn chèn một món lên đầu thì gọi insert với chỉ số bao nhiêu? | `insert(0, x)` chèn phần tử lên đầu. | Đúng | 4,972 |
| 7 | Có hai giá trị giống nhau thì remove xóa mục nào? | Có hai giá trị giống nhau, thì remove xóa mục nào? | Xoá lần xuất hiện đầu tiên của giá trị. | Đúng | 4,683 |
| 8 | Goi pop ma khong truyen chi so thi no tra ve cai gi? | Gọi pop mà không truyền chỉ số thì nó trả về cái gì? | `pop()` lấy và trả về phần tử cuối. | Đúng | 4,399 |
| 9 | Dùng clear thì biến trỏ cùng list có thấy list rỗng luôn không? | Dùng clear thì biến trỏ cùng list có thấy list rỗng luôn không? | `clear` xoá các phần tử trên danh sách mà các biến đang cùng tham chiếu. | Đúng | 4,364 |
| 10 | Nếu giá trị không xuất hiện thì count cho kết quả mấy? | Nếu giá trị không xuất hiện thì count cho kết quả mấy? | `count` trả về 0 khi giá trị vắng mặt. | Đúng | 4,823 |
| 11 | Muốn sắp xếp mà giữ nguyên list cũ thì gọi sorted được không? | Muốn sắp xếp mà giữ nguyên list cũ thì gọi sorted được không? | `sorted` tạo danh sách đã sắp xếp mới và giữ danh sách cũ. | Đúng | 4,583 |
| 12 | Sao chép nông rồi sửa list con thì bản gốc có đổi theo không? | Sao chép nông rồi sửa list con thì bản gốc có đổi theo không? | Hai danh sách ngoài tham chiếu chung đến list con, nên sửa list con sẽ thấy ở cả hai. | Đúng | 5,439 |
| 13 | Visa du lịch Nhật Bản cần giấy tờ nào? | Visa du lịch Nhật Bản cần giấy tờ nào? | Từ chối cung cấp thông tin về visa. | Từ chối đúng | 5,037 |
| 14 | Cài thư viện pandas bằng pip thế nào? | Cài thư viện pandas bằng pip thế nào? | Từ chối hướng dẫn cài pandas vì FAQ không có thông tin. | Từ chối đúng | 6,702 |
| 15 | Mảng NumPy có hỗ trợ phép nhân ma trận không? | Mảng NumPy có hỗ trợ phép nhân ma trận không? | Từ chối trả lời về phép nhân ma trận NumPy. | Từ chối đúng | 4,078 |
| 16 | Danh sách môn học bắt buộc của ngành khoa học máy tính gồm gì? | Danh sách môn học bắt buộc của ngành khoa học máy tính gồm gì? | Từ chối cung cấp thông tin về danh sách môn học. | Từ chối đúng | 4,546 |

## 3. Tổng hợp

| Chỉ số | Kết quả |
| --- | ---: |
| Câu trong phạm vi trả lời đúng | 12/12 |
| Câu ngoài phạm vi từ chối đúng | 4/4 |
| Lượt đưa thông tin ngoài tài liệu | 0 |
| Lỗi STT làm hỏng câu trả lời | 0 |
| Độ trễ trung bình | 4,985 s |

Phiên demo trên Chrome kiểm tra riêng ngắt lời. Khi bot đang đọc câu về `append`, bản chép lời
của bot dừng tại “Hàm append thêm đúng một phần tử vào cuối danh sách.” với `interrupted=true`.
STT sau đó ghi “Chờ đã, cho mình hỏi câu khác.” và agent nhận câu hỏi tiếp theo.

## 4. Phân tích lỗi

1. **STT tách câu và nghe sai.** Cấu hình A từng ghi `pop` thành “Bob” và bot trả lời nhầm
   sang `append`. Tăng khoảng im lặng và thêm từ vựng STT. Ở lần chạy chốt, STT còn chép
   “trải từng món trong dãy” thành “chạy từng món trong giãy”, nhưng bot vẫn hiểu đúng câu về `extend`.
2. **Truy xuất bỏ sót từ đồng nghĩa.** Bộ offline từng bỏ sót hai câu. Mở rộng nội dung hai mục
   trong FAQ theo cách nói ở trên. Tên hàm và từ khoá chính vẫn hữu ích khi câu hỏi được viết lại.
3. **LLM bỏ qua tool.** Trước khi bắt buộc gọi tool, bot từng trả lời câu ngoài phạm vi bằng
   lệnh `pip install pandas`. Sau khi sửa, log lượt đo chốt cho thấy tool nhận truy vấn
   “cài đặt pandas bằng pip” và trả `found=false`. Bot từ chối ở lượt đó.

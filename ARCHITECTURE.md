# Kiến trúc trợ lý Python List

## 1. Luồng xử lý

Trợ lý hỗ trợ người mới học Python 3.12 hỏi bằng tiếng Việt về `list`, từ tạo danh sách
đến sửa, sao chép và sắp xếp. Câu hỏi ngoài kho kiến thức được từ chối.

```mermaid
flowchart LR
  Input[Micro trình duyệt] --> WebRTC[SmallWebRTC]
  WebRTC --> STT[OpenAI STT]
  WebRTC --> VAD[Silero VAD]
  VAD --> Turn[Phân lượt người dùng]
  VAD -. báo đầu và cuối đoạn nói .-> STT
  STT --> Turn
  Turn --> LLM[OpenAI LLM]
  LLM <-->|search_knowledge| KB[FAQ Markdown]
  LLM --> TTS[OpenAI Realtime TTS]
  TTS --> Output[SmallWebRTC và loa]
  Turn -.-> Log[Transcript JSONL]
  Output -.-> Log
```

## 2. Thành phần

| Thành phần | Cấu hình | Vai trò |
| --- | --- | --- |
| Transport | SmallWebRTC, trang `/client` của Pipecat | Truyền và phát âm thanh trên trình duyệt. |
| STT | OpenAI `gpt-4o-transcribe`, `AGENT_LANGUAGE=vi` | Chép lời người dùng. `STT_PROMPT` gợi ý cách viết tên hàm và thuật ngữ Python. |
| LLM | OpenAI `gpt-4.1-mini`, temperature `0.3`, tối đa `300` token | Gọi tool truy xuất và diễn đạt câu trả lời ngắn bằng tiếng Việt. |
| TTS | OpenAI `gpt-realtime-2.1-mini`, giọng `marin`, tốc độ `1.0` | Đọc câu trả lời. Câu chào thông báo giọng do AI tạo. |
| VAD / phân lượt | Silero, confidence `0.7`, `VAD_STOP_SECS=0.55`, `TURN_STOP_MODE=timeout`, `ALLOW_INTERRUPTIONS=true` | Xác định đầu và cuối đoạn có tiếng nói. Kết thúc lượt sau khoảng nghỉ và bản chép lời STT. |
| Kho kiến thức | 16 mục, `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Xếp hạng từ khoá có trọng số IDF, chuẩn hoá dấu tiếng Việt và biến thể `đ`. |

Nguồn của kho kiến thức gồm [Python Tutorial — Data Structures](https://docs.python.org/3.12/tutorial/datastructures.html#more-on-lists) và [Python 3.12 — Sequence Types](https://docs.python.org/3.12/library/stdtypes.html#sequence-types-list-tuple-range).

## 3. Grounding và nhật ký

Với cấu hình OpenAI mặc định, Pipecat buộc LLM gọi `search_knowledge` ở lượt suy luận đầu tiên
sau khi người dùng nói. Sau khi có kết quả tool, LLM có thể diễn đạt câu trả lời hoặc truy xuất
thêm. System prompt yêu cầu dùng đúng tài liệu và từ chối lịch sự nếu không có mục liên quan.
Tool truy xuất từ `knowledge/faq.md` và chỉ gửi các mục đạt ngưỡng. Phép đo bằng giọng nói
kiểm tra cả nội dung bot trả lời sau STT và truy xuất.

Transcript ghi văn bản theo lượt, dấu thời gian, mã phiên và cờ `interrupted`. Lời chào tĩnh có
cờ `greeting`. Nhật ký transcript không lưu audio hoặc API key.

## 4. Baseline và thí nghiệm tuning

### CP1 với FAQ gốc

Chạy năm câu về voice agent, pipeline cascade, VAD, giảm độ trễ và giá vàng.
Bốn câu có nội dung phù hợp, gồm một lượt từ chối. Câu về VAD thất bại vì STT ghi “bhé adé”.
Câu trả lời về giảm độ trễ có `interrupted=true`. Độ trễ ghi nhận lần lượt là 10,554 s,
4,431 s, 8,802 s, 5,032 s và 9,592 s, trung bình 7,682 s.

### CP4 với FAQ Python

Dùng năm đoạn giọng tổng hợp tiếng Việt hỏi về chỉ số âm, cắt lát, `append`, `pop` và cài pandas.
Ứng dụng đo gửi âm thanh vào WebRTC theo thời gian thực. Độ trễ tính từ mẫu cuối đoạn hỏi đến
âm thanh phản hồi đầu tiên tại đầu nhận WebRTC. Mỗi cấu hình dùng một phiên mới với cùng thứ tự.

| Cấu hình | Độ trễ từng lượt (s) | Trung bình (s) | Bot bị ngắt | Đúng / tổng |
| --- | --- | ---: | ---: | ---: |
| A · Smart Turn, VAD 0,20 s | 7,124 · 2,937 · 4,452 · 3,852 · 3,827 | 4,438 | 0 | 2/5 |
| B · Smart Turn, VAD 0,45 s | 7,359 · 7,093 · 5,296 · 5,696 · 4,405 | 5,970 | 0 | 5/5 |
| C · Timeout, VAD 0,55 s, gợi ý từ vựng STT | 6,108 · 4,813 · 4,921 · 4,634 · 4,123 | 4,920 | 0 | 4/5 |

A tách một số câu thành nhiều đoạn ngắn và chép sai nhiều tên hàm. B giữ đủ ý để trả lời đúng
cả năm câu. C trả lời đúng cả bốn câu trong phạm vi và nhanh hơn B khoảng 1,05 giây trong phép
đo này. Lượt hỏi pandas ở C lần đầu bị trả lời ngoài tài liệu vì LLM bỏ qua tool. Bài làm chọn
C và thêm yêu cầu gọi tool ở lượt đầu để xử lý lỗi đã quan sát. C thay cả chiến lược dừng lượt
và từ vựng STT, nên phép so sánh này không tách được tác động riêng của từng tham số.

Trong lần kiểm tra lại cấu hình chốt, cả năm câu của CP4 đạt, không có lượt bị ngắt.
Độ trễ trung bình của năm lượt này là 5,495 giây. Lần kiểm tra lại phát câu pandas trước
để kiểm tra lỗi bỏ qua tool ngay đầu phiên.

## 5. Hành vi khi gặp lỗi

| Tình huống | Hành vi |
| --- | --- |
| Vượt phạm vi tài liệu | Tool trả `found=false` nếu không có mục phù hợp. Prompt yêu cầu bot từ chối bằng tiếng Việt. |
| STT sai hoặc câu hỏi quá mơ hồ | Prompt yêu cầu một câu hỏi làm rõ. STT có thể nghe sai tên hàm khi chia câu nói thành nhiều đoạn. |
| Người dùng chen ngang | Với `ALLOW_INTERRUPTIONS=true`, Pipecat dừng phát câu trả lời khi phát hiện lượt người dùng mới. |
| Provider báo 401, 429 hoặc timeout | Dùng `voice-agent check --online` và xem log terminal. Lỗi quota hoặc kết nối có thể làm lượt trả lời gián đoạn. |
| Người dùng im lặng | Agent chờ lượt mới. |

## 6. Tái lập

Môi trường đo là Windows, Intel Core i7-11800H, Python 3.12.2, Pipecat 1.18.0, trình duyệt
Chromium trên cùng máy và kết nối Internet đến OpenAI. Cài `.[dev]`, sao chép
`.env.example` thành `.env` và thêm key có quota. Chạy `voice-agent check --online`,
`voice-agent run` và mở `http://localhost:7860/client`. Dùng `voice-agent eval` để tái lập
điểm truy xuất. Khi đo thủ công, giữ nguyên bộ câu hỏi giữa các cấu hình.

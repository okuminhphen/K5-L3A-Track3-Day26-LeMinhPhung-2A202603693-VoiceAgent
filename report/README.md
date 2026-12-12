# Báo cáo nộp bài Day 26

## Người nộp

- Lê Minh Phụng · 2A202603693 · L3A
- Bài cá nhân về trợ lý tiếng Việt cho người mới học `list` trong Python 3.12

## Video demo

[Xem video demo trên Google Drive](https://drive.google.com/file/d/1ASx1Lk9xEFPeN5CC3vkD_llDsRKtIWF4/view) · 1 phút 49 giây

Câu hỏi trong demo dùng giọng tổng hợp tiếng Việt phát qua micro ảo. Giọng trả lời
phát từ pipeline Pipecat qua WebRTC. Video ghi lại câu trả lời về cắt lát, lời từ chối
cài pandas, và một lần ngắt lời khi bot đang giải thích `append`. Video được quay
trong thí nghiệm C. [Báo cáo đánh giá](../docs/EVALUATION.md) ghi kết quả chạy lại
sau khi bật gọi tool bắt buộc.

## Khai báo sử dụng AI

| Công cụ | Dùng cho phần nào |
| --- | --- |
| ChatGPT (Codex) | Diễn giải tài liệu Python cho kho kiến thức, soạn câu hỏi, sửa cấu hình và pipeline, hỗ trợ chạy phép đo, ghi báo cáo và quay demo. |
| OpenAI API | Chạy STT, LLM và TTS của agent. Dùng OpenAI TTS để tạo âm thanh đầu vào tiếng Việt cho phép đo và demo. |

Số liệu đo lấy từ các lượt WebRTC đã chạy. Nội dung bot nghe và trả lời dùng trong báo cáo
lấy từ transcript của Pipecat.

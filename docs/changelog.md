# Changelog

## Changelogs
- [x] Viết một hàm quét thư mục để tự động lấy danh sách file .mp4, .mkv, .avi...

- [x] Thay thế component gr.Textbox bằng gr.Dropdown trong mã nguồn UI.

- [x] Thêm một hàm làm mới (Refresh) nhằm cập nhật lại danh sách video mỗi khi bạn tải một video mới lên mà không cần phải khởi động lại giao diện Gradio.

- [x] 2 bước làm việc: Crop - extract (2 cell)

- [x] Chuẩn hóa tên file , bỏ "/"

- [x] Dropdown chọn file SRT cần dịch

- [x] Translate `agy`

- [x] `tmux` + `google.colab.output` tunnel: Engine + Watchdog

- [ ] Dùng nhiều port `ttyd` + `tmux` để chạy nhiều chương trình VSF để xử lý nhiều video một lúc, tận dùng CPU, RAM (bash proccess)

- [x] Trong Cell 2: Engine Setup, bạn chỉ cần đổi libasound2 thành libasound2t64 (và libgtk-3-0 thành libgtk-3-0t64):
---

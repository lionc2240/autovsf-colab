# Nguyên lý chạy agy với tmux, ttyd và google.colab.output

Nguyên lý:
* `tmux`: chạy `agy` ở YOLO mode + `prompt.md`.
* Agent `agy` tự chạy dịch phụ đề đến khi xong.
* `ttyd` + `google.colab.output`: Chia sẻ Terminal hiển thị lên Web qua URL
---
Công cụ được sử dụng:
* `tmux` (giữ luồng chạy ngầm)
*   `ttyd` (một công cụ Linux chuyên dụng để chia sẻ Terminal thẳng lên nền Web).
* `google.colab.output` (tạo mở port ra ngoài colab, tạo URL proxy)
---
Lệnh Terminal:
  + `tmux attach` để hiển thị tiến trình `agy` đang chạy.
  + `agy -i "$(cat prompt.md)" --dangerously-skip-permissions` để vào chế độ Interactive của `agy` (bắt buộc để có output tốt nhất)
  + Trong `agy`, chạy `/goal` để Agent chạy liên tục đến khi có output (Xác nhận thêm nếu muốn)

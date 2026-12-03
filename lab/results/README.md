# Bằng chứng chạy bài — Lab 19

Log và manifest được tạo từ các lượt chạy thực tế trên mã nguồn commit `8e49199`, theo [hướng dẫn nộp bài](../../docs/SUBMISSION.md). Xem [báo cáo của Chu Nguyễn Tùng Dương, MSSV 2A202604016](../../report/individual/2A202604016_ChuNguyenTungDuong.md) để đọc cách làm và lệnh tái lập. Codex thực hiện terminal và kiểm thử theo yêu cầu học viên, như khai báo trong báo cáo.

- `pytest-core.txt`: 8 test core đạt, 2 test stretch được deselect.
- `pytest-edge.txt`: 20 test biên và FROZEN đạt.
- `run_manifest.json`: file do M1 tạo, ghim snapshot, model, dimension, prompt và index; sao chép nguyên trạng bằng lệnh trong hướng dẫn.
- `pytest-stretch.txt`: 2 test stretch đạt, 8 test core được deselect.
- `pytest-content.txt`: 5 test nội dung repo đạt.
- `frozen.txt`: 17/17 file khóa khớp bản phát hành.
- `drill-results.json`: giá trị quan sát thực tế của M1 đến M5 và S1. Đường dẫn manifest trong bản tổng hợp trỏ đến bản sao được giữ trong results.
- `environment.json`: phiên bản môi trường, thời điểm UTC+07:00, người vận hành công cụ và checksum của mã nguồn, manifest.
- `manual-checks.txt`: assertion bổ sung cho cache vector, chuyển model, chuyển chiều và manifest.
- `artifact-checks.txt`: xác minh liên kết báo cáo, checksum và tổng số test trong log.
- `reproduce.txt`: xác nhận đoạn mã tái lập trong phụ lục báo cáo đã chạy thành công trên commit mã nguồn cuối.
- `report-style.txt`: kết quả kiểm tra cơ học văn phong bằng skill humanizer-viet-academic.
- `setup.txt`, `smoke.txt`: output cài dependency và chạy các drill.
- `pytest-before.txt`, `smoke-before.txt`: trạng thái starter trước khi triển khai.
- `manual-checks-before.txt`: giữ nguyên log lượt thu metadata lỗi do Windows thiếu tzdata. Lượt chạy lại thành công dùng UTC+07:00 của thư viện chuẩn.

Các file log và manifest không được sửa tay. Warehouse tạm đã được dọn và có thể tạo lại từ code cùng raw-data. Mẫu báo cáo ban đầu được giữ trong report/individual để liên kết của hướng dẫn HTML được cấp vẫn hoạt động, còn báo cáo đã hoàn thiện dùng tên theo MSSV và họ tên ở trên.

## Lịch sử commit theo milestone

Lịch sử được tổ chức lại từ bản remote mới nhất, giữ nguyên code và báo cáo. Log và metadata gốc phía trên giữ nguyên tham chiếu commit của lượt chạy ban đầu. [history-rewrite.json](history-rewrite.json) ghi ánh xạ sang các commit CP0, M1 đến M5 và S1, cùng checksum chứng minh mã nguồn cuối không đổi. Các log kiểm thử mới theo từng milestone và các nhóm kiểm tra cuối nằm trong [milestones/](milestones/). Các commit được tạo tại thời điểm tổ chức lại lịch sử, không đặt lại ngày giờ thành thời điểm thực hiện ban đầu.

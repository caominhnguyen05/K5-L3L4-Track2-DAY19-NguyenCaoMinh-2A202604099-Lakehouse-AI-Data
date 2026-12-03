# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyễn Cao Minh
- MSSV: 2A202604099
- Lớp: Track 2 - H202
- Repo bài nộp: https://github.com/caominhnguyen05/K5-L3L4-Track2-DAY19-NguyenCaoMinh-2A202604099-Lakehouse-AI-Data
- Commit được nộp: `07e1c81`.
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.12.5, Windows 11, NumPy 2.0.2, pytest 8.4.2.

## 2. Tóm tắt cách làm

Đầu vào của bài là bộ tài liệu nội bộ giả lập của LogiX-VN, gồm 8 đoạn văn bản (*chunk*) từ 4 tài liệu. Mỗi chunk có mã riêng, mã bưu cục và vùng. Năm bước thực hành mô phỏng cách quản lý bộ dữ liệu này khi trợ lý vận hành cần truy lại một câu trả lời cũ, nhận chính sách mới hoặc loại bỏ tài liệu bị thu hồi.

**M1 — Ghi lại dữ liệu của một lượt chạy.** Nạp corpus v1 vào bảng `logix.policy_chunks` và tính mã băm nội dung cho từng chunk. Sau lần ghi đầu tiên, lưu mã snapshot cùng thông tin model, số chiều vector, prompt và index vào `run_manifest.json`. Tiếp theo, dùng `chunk_id` để cập nhật bảng từ corpus v2. Để điều tra câu trả lời về phí COD, đọc lại mã snapshot từ file manifest rồi truyền mã đó vào `read_rows()`. Đọc bảng lần nữa với cấu hình mặc định để đối chiếu chính sách mới và kiểm tra snapshot hiện tại vẫn là bản v2.

**M2 — Ghi dữ liệu qua Catalog.** Mở bảng theo đường dẫn file metadata bằng `DirectPathTableReader`, đọc dữ liệu và thử thêm một chunk để quan sát lỗi quyền ghi. Sau đó mở cùng bảng theo tên qua `LocalIcebergCatalog` và thực hiện lại thao tác thêm chunk. Đối chiếu số dòng và mã snapshot trước, sau thao tác để quan sát cách Catalog công bố một phiên bản bảng mới.

**M3 — Theo dõi quá trình xóa tài liệu thu hồi.** Ghi `CHUNK-RECALL-01` trong một commit riêng để có thể theo dõi chính xác file chứa đoạn đó. Sau khi xóa logic, đọc cả bản hiện tại lẫn snapshot trước khi xóa. Tiếp theo, giữ lại snapshot mới nhất bằng `expire_snapshots(keep_last=1)` và thử đọc lại snapshot cũ. Kiểm tra file bằng `Path.exists()` sau từng bước, kể cả sau `remove_orphan_files()`, để xác định thời điểm file thực sự bị xóa khỏi đĩa.

**M4 — Tính embedding cho phần cần cập nhật.** Tạo tập khóa `(chunk_hash, model_id, dimension)` từ các bản ghi vector đã có. Với mỗi chunk, dùng mã băm được cung cấp hoặc tính từ văn bản. Chỉ gọi embedder khi chưa có vector cho khóa tương ứng, rồi thêm ngay khóa mới vào tập để tránh tính lặp. Thử lần lượt với corpus v1 ở 64 chiều, corpus v2 ở 64 chiều và corpus v2 ở 128 chiều. Giữ các bản ghi cũ để hai cấu hình có thể cùng tồn tại trong lúc chuyển đổi.

**M5 — Bỏ qua file ngoài phạm vi truy vấn.** Nhóm các chunk theo bưu cục và ghi mỗi nhóm vào một file. Bảng dùng `bucket(4, depot_id)` để phân nhóm mã bưu cục và `truncate(2, region)` để lấy tiền tố vùng. Khi truy vấn bưu cục `HN-CG` thuộc vùng `HN`, engine xem thông tin phân vùng trong manifest để loại các file chắc chắn không khớp trước khi mở dữ liệu. Những file còn lại được đọc để lọc chính xác từng dòng.

Toàn bộ thao tác chạy cục bộ trên engine mô phỏng lưu metadata bằng JSON và dữ liệu bằng JSONL. Embedder tạo vector từ hash để kiểm tra số lần tính và khả năng tái sử dụng vector.

## 3. Kết quả và bằng chứng

Autograder core đạt **8 test**, với 2 test stretch được loại theo bộ lọc. Nhóm kiểm tra biên và FROZEN đạt **20 test**. Checker FROZEN xác nhận **17/17 file khóa** khớp bản phát hành. [Code](../../lab/src/template.py) · [Log core](../../lab/results/pytest-core.txt) · [Log edge và FROZEN](../../lab/results/pytest-edge.txt)

Hai nhóm kiểm tra dùng `test_lab.py lab/tests/autograder -m "not stretch" -q` và `test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q`. Pytest dùng thư mục tạm riêng và tắt plugin cache trong lần lưu log.

### M1 — Time Travel và Run Manifest

Manifest ghim snapshot `1001` của bảng `logix.policy_chunks`. Đọc lại snapshot này lấy được 8 mã băm và thấy phí COD **1,5%**. Snapshot mới `1002` vẫn là bản hiện tại và ghi **2,0%**. Commit `c52624f`. [Manifest](../../lab/results/run_manifest.json)

### M2 — Direct Path và Catalog

Đọc trực tiếp qua metadata được **8 dòng** và thao tác ghi báo `PermissionError`. Ghi qua Catalog thêm được dòng thứ **9** và chuyển bảng từ snapshot `1001` lên `1002`. Commit `6ba0851`.

### M3 — Delete-But-Still-There

Sau xóa logic, `CHUNK-RECALL-01` biến mất khỏi bản mới nhất nhưng vẫn đọc được qua snapshot cũ. Sau khi loại snapshot cũ, API báo `KeyError` và file vẫn còn. Dọn file mồ côi mới xóa file đó khỏi đĩa. Cả 8 chunk gốc vẫn đọc được. Commit `aba4619`.

### M4 — Hash-Keyed Incremental Re-Embed

Lần đầu ở 64 chiều gọi embedder **8 lần**. Khi cập nhật v2, chỉ hai chunk COD đổi nội dung nên gọi **2 lần**. Tạo vector 128 chiều cho v2 cần **8 lần** nữa. Kết quả giữ **18 bản ghi** gồm cả vector 64 và 128 chiều. Commit `b726b52`.

### M5 — Partition Pruning

Truy vấn bưu cục `HN-CG` ở vùng `HN` mở **1 trong 4 file**, bỏ qua **3 file** dựa trên thông tin phân vùng và trả về đúng `CHUNK-COD-01A`, `CHUNK-COD-01B`. Commit `b726b52`.

## 4. Quyết định kỹ thuật

Dùng khóa `(chunk_hash, model_id, dimension)` để tái sử dụng vector. Hai chunk COD giữ nguyên mã đoạn khi nội dung đổi, nên mã đoạn riêng lẻ có thể trỏ tới vector cũ. Giữ vector 64 chiều khi thêm vector 128 chiều giúp hai cấu hình cùng tồn tại, đổi lại cần lưu thêm bản ghi. Số lần gọi đo bằng embedder mô phỏng, còn chất lượng truy hồi chưa được đo.

## 5. Khó khăn và cách xử lý

Khi chạy M1 trên Windows, pytest gặp lỗi quyền truy cập thư mục tạm mặc định. Chạy lại với `--basetemp` trỏ vào thư mục tạm riêng và `-p no:cacheprovider` để tắt cache. Hai nhóm kiểm thử sau đó đều chạy đạt.

## 6. Tự đánh giá và sử dụng AI

Kết quả kiểm thử bao phủ CP1–CP5, gồm ba phần bắt buộc M1, M3 và M4.

Mình đã dùng AI agent là Codex để hỗ trợ triển khai M1–M5, giải thích từng checkpoint, chạy kiểm thử, và lưu bằng chứng.

## 7. Tài liệu tham khảo

Tài liệu trong repo dùng để đối chiếu yêu cầu, cách kiểm thử và giới hạn mô phỏng. [Hướng dẫn](../../docs/student_guide.md) · [Checkpoint](../../docs/CHECKPOINTS.md) · [Phạm vi mô phỏng](../../docs/references/README.md)

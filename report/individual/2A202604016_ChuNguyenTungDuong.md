# Báo cáo cá nhân Lab 19

## 1. Thông tin

| Nội dung | Thông tin |
|---|---|
| Họ và tên | Chu Nguyễn Tùng Dương |
| MSSV | 2A202604016 |
| Lớp và bài thực hành | K5, L3/L4, Track2, Day19 theo thông tin repo |
| Ngày thực hiện | 03/12/2026, múi giờ Asia/Saigon, UTC+07:00 |
| Repo bài nộp | [Repo GitHub cá nhân](https://github.com/ChuTungDuongg/K5-L3L4-Track2-DAY19-ChuNguyenTungDuong-2A202604016-Lakehouse-AI-Data) |
| Nhánh nộp | `main` |
| Commit mã nguồn đã kiểm thử | [`8e49199fb7a689e0c85e74bba8c45ef7ae5ec620`](https://github.com/ChuTungDuongg/K5-L3L4-Track2-DAY19-ChuNguyenTungDuong-2A202604016-Lakehouse-AI-Data/commit/8e49199fb7a689e0c85e74bba8c45ef7ae5ec620) |
| Môi trường thực tế | Windows 11, build 26100, CPython 3.12.13 trong `.venv` |
| Dependency trực tiếp | NumPy 2.0.2 và pytest 8.4.2, đúng bản ghim trong requirements |

Báo cáo này là bản ghi kỹ thuật do OpenAI Codex soạn theo yêu cầu của học viên, học viên đã dò lại, kiểm tra kết hợp với codex để đưa ra quyết định nội dung cho bài báo cáo. Codex đã đọc đề, phối hợp với học viên để triển khai mã, lựa chọn cách triển khai, hỗ trợ học viên tự chạy terminal và kiểm thử qua công cụ trong phiên làm việc. Phần sử dụng AI ở mục 6 ghi rõ phạm vi hỗ trợ và mức xác minh hiện có.

Thông tin môi trường, thời điểm thu thập bằng chứng và SHA-256 của mã nguồn nằm trong [environment.json](../../lab/results/environment.json). Commit chứa báo cáo và log được ghi trong lịch sử `main`, còn commit ở bảng trên xác định phiên bản mã nguồn được kiểm thử.

## 2. Tóm tắt cách làm

Bài thực hành sử dụng corpus LogiX-VN gồm 8 chunk của 4 tài liệu. Corpus v2 thay đổi hai chunk thuộc chính sách COD, còn một tập dữ liệu riêng cung cấp chunk thu hồi `CHUNK-RECALL-01`. Toàn bộ xử lý chạy cục bộ và không cần API key.

Mã thực hiện nằm trong [template.py](../../lab/src/template.py). Hàm hỗ trợ `_load_chunks` đọc JSON và tính `chunk_hash` bằng hàm SHA-256 được cấp. Mỗi drill tạo bảng trong warehouse riêng để các phép kiểm không ảnh hưởng lẫn nhau. Khi không truyền đường dẫn, hàm tạo thư mục tạm và giữ thư mục sau khi trả về để caller còn đọc được manifest.

M1 ghim phiên bản đầu vào bằng run manifest rồi đọc lại manifest từ đĩa. M2 so sánh cách đọc trực tiếp metadata với cách ghi qua catalog. M3 quan sát riêng ba bước xóa logic, hết hạn snapshot và dọn file mồ côi. M4 dùng khóa nội dung, model và số chiều để cập nhật vector tăng dần. M5 tạo file theo depot và region trước khi kiểm tra partition pruning. S1 nâng metadata từ v2 lên v3 rồi kiểm tra deletion vector và khả năng đọc lịch sử.

Engine giữ metadata và manifest bằng JSON, còn dữ liệu là JSONL. Đây là mô phỏng các khái niệm lakehouse. Sidecar trong `puffin/` là JSON mô phỏng deletion vector, bucket dùng MD5 và embedder tạo vector từ hash token. Bài không tải Qwen, không đo chất lượng embedding ngữ nghĩa và không tạo bảng Iceberg chuẩn để DuckDB mở trực tiếp.

## 3. Kết quả và bằng chứng

Các log dưới đây được lưu trực tiếp từ chương trình qua `Tee-Object`. Kết quả drill chi tiết nằm trong [drill-results.json](../../lab/results/drill-results.json). Trường `manifest_path` trong bản tổng hợp dẫn tới bản manifest đã sao chép vào repo, vì warehouse dùng để thu bằng chứng đã được dọn khi kết thúc lượt chạy.

| Nhóm kiểm tra | Kết quả thực tế | Bằng chứng |
|---|---|---|
| Trạng thái starter trước khi sửa | 8 failed, 2 deselected | [pytest-before.txt](../../lab/results/pytest-before.txt) |
| Core M1 đến M5 | 8 passed, 2 deselected, exit code 0 | [pytest-core.txt](../../lab/results/pytest-core.txt) |
| Kiểm tra biên và FROZEN | 20 passed, exit code 0 | [pytest-edge.txt](../../lab/results/pytest-edge.txt) |
| Stretch S1 | 2 passed, 8 deselected, exit code 0 | [pytest-stretch.txt](../../lab/results/pytest-stretch.txt) |
| Phạm vi và liên kết nội dung repo | 5 passed, exit code 0 | [pytest-content.txt](../../lab/results/pytest-content.txt) |
| Kiểm file khóa | FROZEN OK, 17/17 file khớp | [frozen.txt](../../lab/results/frozen.txt) |
| Chạy các drill từ chương trình chính | Hoàn thành, không phát sinh exception | [smoke.txt](../../lab/results/smoke.txt) |

Tổng cộng có 35 test pytest đạt ở bốn nhóm kiểm tra riêng. Các test bị deselect do marker được chạy trong nhóm tương ứng còn lại. Ngoài pytest, các kiểm tra bằng assertion cho cache vector và manifest được ghi trong [manual-checks.txt](../../lab/results/manual-checks.txt).

### 3.1. M1: Time travel và run manifest

Sau khi nạp corpus v1, bảng có snapshot `1001`. Manifest được tạo bằng `build_run_manifest`, ghi thành file rồi đọc lại bằng `json.loads` sau khi cập nhật corpus v2. Bản lưu tại [run_manifest.json](../../lab/results/run_manifest.json) được sao chép nguyên byte từ file do M1 tạo.

```json
{
  "run_id": "run-20261203-2A202604016-m1",
  "table": "logix.policy_chunks",
  "snapshot_id": 1001,
  "model_id": "Qwen3-Embedding-0.6B-LocalZeroKey",
  "dimension": 64,
  "prompt_version": "ops-assistant-v2.3",
  "index_version": "cosine-mrl64-v1"
}
```

Đọc `CHUNK-COD-01A` ở snapshot đã ghim thu được mức phí 1,5%, tương ứng chuỗi `1.5%` trong dữ liệu. Đọc latest thu được mức phí 2,0%, tương ứng chuỗi `2.0%`. Kết quả lịch sử có đủ 8 content hash và con trỏ hiện tại vẫn là snapshot `1002`, nên phép đọc lịch sử không làm rollback bảng.

Manifest dùng trường `table` theo hướng dẫn, còn `snapshot_id` và `dimension` được chuẩn hóa thành `int`. Bằng chứng nằm ở hai test M1 trong log core và mục `m1` của JSON tổng hợp.

### 3.2. M2: Direct path và catalog

`DirectPathTableReader` được khởi tạo từ đường dẫn metadata hiện tại và đọc được 8 dòng. Chương trình gọi `write_rows` thực tế rồi bắt `PermissionError` để ghi nhận direct path chặn ghi. Sau đó, chương trình mở lại bảng qua catalog và append một chunk từ tập dữ liệu thu hồi.

Catalog đọc lại được 9 dòng và snapshot tăng so với trước khi ghi. Kết quả `direct_write_blocked` và `catalog_snapshot_advanced` đều là `true`. Bằng chứng nằm ở test M2 trong log core và mục `m2` của JSON tổng hợp. Cơ chế commit là cơ chế khóa writer và thay con trỏ trên filesystem cục bộ của engine được cấp.

### 3.3. M3: Xóa logic và xóa vật lý

Chunk thu hồi được append trong một commit riêng nên nằm ở file dữ liệu riêng. Chương trình kiểm tra `Path.exists()` ngay tại từng giai đoạn và lưu kết quả trước khi chuyển sang bước tiếp theo.

| Giai đoạn | Chunk trong latest | Đọc được chunk ở snapshot trước delete | File thu hồi còn trên đĩa |
|---|---|---|---|
| Sau `logical_delete` | Không | Có | Có |
| Sau `expire_snapshots(keep_last=1)` | Không | Không, API báo `KeyError` | Có |
| Sau `remove_orphan_files` | Không | Snapshot đã hết hạn | Không |

Trong lượt thu bằng chứng, cleanup trả về một đường dẫn file mồ côi. Hai test M3 trong log core kiểm chứng việc delete chỉ ẩn dòng ở latest, expire chỉ loại snapshot khỏi metadata hiện hành và cleanup mới xóa file dữ liệu không còn được snapshot sống tham chiếu.

### 3.4. M4: Cập nhật vector theo content hash

`reembed_incremental` tạo tập khóa `(chunk_hash, model_id, dimension)` từ embedding đã có và sao chép danh sách cũ sang kết quả. Với chunk chưa có khóa, hàm mới gọi embedder, thêm hàng vector và cập nhật tập khóa ngay trong vòng lặp. Cách này loại cả nội dung trùng trong cùng một batch.

| Lượt xử lý | Số chiều | Số lần gọi embedder | Tổng số hàng sau lượt |
|---|---|---|---|
| Corpus v1 | 64 | 8 | 8 |
| Corpus v2 | 64 | 2 | 10 |
| Chuyển corpus v2 sang chiều mới | 128 | 8 | 18 |

Hai chunk đổi nội dung cần vector 64 chiều mới. Khi đổi sang 128 chiều, cả 8 chunk cần khóa mới, còn các vector cũ vẫn tồn tại. Mỗi hàng mới chứa `chunk_id`, `chunk_hash`, `model_id`, `dimension` và `vector`.

Hai test M4 trong log core xác nhận số lần gọi và sự tồn tại đồng thời của vector 64 chiều, 128 chiều. Assertion bổ sung xác nhận batch trùng chỉ embed một lần, chạy lại batch không gọi embedder, đổi model tạo hàng riêng và batch rỗng giữ cache cũ. Các phép kiểm cũng xác nhận hàm không sửa đầu vào và truyền tiếp `ValueError` khi embedder nhận số chiều không hợp lệ.

### 3.5. M5: Partition pruning

Bảng dùng `partition_spec={"depot_buckets": 4, "region_truncate": 2}`. Dữ liệu được nhóm theo cặp depot, region và append thành 4 file. Khi gọi `explain_pruning(region_prefix="HN", depot_id="HN-CG")`, kết quả thực tế là tổng 4 file, quét 1 file và bỏ qua 3 file.

Hai chunk trả về đúng là `CHUNK-COD-01A` và `CHUNK-COD-01B`. Danh sách ID được sắp xếp trước khi trả về. Kết quả này đạt yêu cầu bỏ qua ít nhất 2 file, với bằng chứng ở test M5 trong log core và mục `m5` của JSON tổng hợp.

### 3.6. S1: Nâng từ v2 lên v3

Chương trình nạp 8 chunk khi bảng còn format v2, nâng metadata lên v3 rồi xóa `CHUNK-SLA-04B`. Lệnh nâng metadata không tự tạo snapshot dữ liệu mới. Lệnh delete sau đó tạo snapshot v3 và sidecar JSON có danh sách row ID bị xóa.

Đọc snapshot v2 vẫn được 8 dòng, còn snapshot v3 được 7 dòng. Các dòng ở cả hai lần đọc có `_row_id`, format hiện tại là `3` và kiểm tra file `puffin/dv-*.json` xác nhận có `deleted_row_ids`. Hai test stretch đều đạt. Phần SQL DuckDB trong repo chỉ được đọc để đối chiếu khái niệm, chưa được thực thi trên DuckDB thật.

## 4. Quyết định kỹ thuật

Khóa cache vector gồm cả nội dung, model và số chiều vì ba yếu tố này xác định khả năng tái sử dụng vector trong phạm vi bài. Nếu chỉ dùng `chunk_id`, nội dung thay đổi có thể dùng nhầm vector cũ. Nếu chỉ dùng hash nội dung, việc đổi model hoặc số chiều có thể dùng lại vector không phù hợp. Tập `seen_keys` cho phép kiểm tra khóa hiệu quả, còn danh sách kết quả giữ mọi hàng cũ để phục vụ chuyển đổi cấu hình.

Với `n` hàng cache và `m` chunk đầu vào, phần quản lý khóa có thời gian trung bình `O(n + m)` và cần bộ nhớ cho danh sách kết quả cùng tập khóa. Đánh đổi là số hàng tăng theo lịch sử nội dung và cấu hình. Bài chưa triển khai chính sách thu hồi vector cũ. Khóa hash cũng dùng chung một hàng cho các chunk trùng nội dung, nên hệ thống thực tế có thể cần bảng ánh xạ từ nhiều chunk sang một vector.

Manifest được ghi với xuống dòng LF để giữ nguyên byte khi Git checkout trên Windows và Linux. Các quyết định khác gồm đọc lại manifest từ đĩa để kiểm chứng hợp đồng tái lập, ghi chunk thu hồi vào file riêng để quan sát cleanup và tách warehouse giữa các drill để tránh trùng bảng. Các giá trị trả về được lấy từ thao tác engine, bộ đếm embedder và trạng thái file tại thời điểm kiểm tra.

## 5. Khó khăn và cách xử lý

Starter không crash nhưng 8 test core đều thất bại vì các hàm trả cấu trúc rỗng hoặc giá trị giữ chỗ. Log [smoke-before.txt](../../lab/results/smoke-before.txt) và log pytest trước khi sửa giữ lại trạng thái này. Sau khi triển khai các hàm, cùng bộ test core đạt cả 8 test.

Python mặc định trên máy là 3.13.9 với NumPy 2.3.5, khác môi trường ghim của đề. Vì vậy, môi trường riêng được tạo bằng Python 3.12.13 rồi cài đúng requirements, với log cài đặt tại [setup.txt](../../lab/results/setup.txt). Không thay đổi file dependency được khóa.

Lượt pytest ban đầu phát cảnh báo khi dọn thư mục tạm cũ của máy do `WinError 1392`. Các lượt kiểm tra cuối dùng `--basetemp` riêng trong `.venv` để không dùng vùng tạm cũ. Không chỉnh engine, bộ test hoặc dữ liệu để xử lý cảnh báo này.

Ở lượt thu metadata bổ sung, tám assertion nghiệp vụ đã đạt nhưng bước đọc múi giờ IANA lỗi vì môi trường Windows chưa có `tzdata`. Log lỗi được giữ nguyên tại [manual-checks-before.txt](../../lab/results/manual-checks-before.txt). Bước ghi thời gian được chuyển sang UTC+07:00 bằng thư viện chuẩn rồi chạy lại thành công, nên không cần thêm dependency ngoài đề. Lỗi này xảy ra khi thu thông tin môi trường, sau khi manifest và JSON kết quả drill đã được tạo.

## 6. Đối chiếu rubric và sử dụng AI

| Checkpoint | Trọng số rubric | Kết quả kỹ thuật đã kiểm chứng |
|---|---|---|
| CP0 | Chuẩn bị | Có môi trường riêng, log trước khi sửa và FROZEN hợp lệ |
| CP1 / M1 | 25 | Manifest thật, đọc đúng v1 và latest, không rollback |
| CP2 / M2 | 10 | Direct path chặn ghi, catalog ghi dòng thứ 9 |
| CP3 / M3 | 25 | Quan sát đủ delete, expire và cleanup |
| CP4 / M4 | 25 | Số gọi 8, 2, 8 và tổng 18 hàng vector |
| CP5 / M5 | 15 | Quét 1 trong 4 file và trả đúng hai chunk COD |
| S1 | Bonus tối đa 5 | Hai test stretch đạt, có row ID và sidecar JSON |

Bằng chứng kỹ thuật đáp ứng các hành vi kiểm tra của 100 điểm core và phần stretch tối đa 5 điểm. Đây là đối chiếu với rubric, còn điểm chính thức và phần giải thích tại lớp thuộc đánh giá của TA. Log đạt không xác nhận năng lực tự giải thích của học viên.

Công cụ AI sử dụng là OpenAI Codex cùng các agent hỗ trợ rà soát yêu cầu và hợp đồng kiểm thử.Tôi đã sự dụng AI gợi ý code để triển khai mã còn thiếu trong mục TODO, lựa chọn cách tổ chức khóa cache, chính tôi thực thi terminal, đọc kết quả, lưu bằng chứng và soạn báo cáo. Skill `humanizer-viet-academic` được dùng để hỗ trợ tôi ra quyết định nội dung để biên tập văn phong tiếng Việt và giữ nguyên số liệu. Các lượt test và assertion trong báo cáo do tôi và Codex gợi ý hàm thực hiện qua công cụ trên máy.

## 7. Tài liệu tham khảo

1. [README của bài](../../README.md), dùng để xác định mục tiêu, môi trường và cấu trúc sản phẩm.
2. [Đề bài](../../docs/exercises.md), [hướng dẫn thực hành](../../docs/student_guide.md) và [checkpoint](../../docs/CHECKPOINTS.md), dùng để đối chiếu hợp đồng từng hàm.
3. [Rubric](../../docs/RUBRIC.md), [quy định](../../docs/RULES.md) và [cách nộp](../../docs/SUBMISSION.md), dùng để đối chiếu bằng chứng, phạm vi sửa và khai báo AI.
4. [Engine được cấp](../../lab/src/lakehouse_engine.py), [autograder](../../lab/tests/autograder/test_lab.py), [test biên](../../lab/tests/test_edge_cases.py) và [test FROZEN](../../lab/tests/test_frozen.py), dùng để đọc API và kiểm chứng hành vi.
5. [Giới hạn mô phỏng](../../docs/references/README.md) và [SQL DuckDB tham khảo](../../docs/references/duckdb/iceberg_duckdb_reference.sql), dùng để phân biệt mô phỏng cục bộ với hệ thống Iceberg thực tế.

Không dùng code hoặc lời giải supporter, không truy cập nguồn ngoài repo để triển khai thuật toán.

## Phụ lục: Lệnh tái lập

Chạy từ thư mục gốc repo bằng PowerShell. Môi trường được tạo bằng `uv`, với interpreter được gọi trực tiếp để tránh phụ thuộc activation.

```powershell
uv venv --python 3.12 .venv
uv pip install --python .venv/Scripts/python.exe -r lab/config/requirements.txt
.venv/Scripts/python.exe lab/tools/check_frozen.py
.venv/Scripts/python.exe lab/src/template.py
.venv/Scripts/python.exe lab/tools/test_lab.py lab/tests/autograder -q -m 'not stretch' --basetemp=.venv/lab19-pytest-core
.venv/Scripts/python.exe lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q --basetemp=.venv/lab19-pytest-edge
.venv/Scripts/python.exe lab/tools/test_lab.py lab/tests/autograder -q -m stretch --basetemp=.venv/lab19-pytest-stretch
.venv/Scripts/python.exe lab/tools/test_lab.py lab/tests/test_content_scope.py -q --basetemp=.venv/lab19-pytest-content
```

Để thu lại JSON kết quả và sao chép manifest nguyên trạng, dùng đoạn Python sau qua `.venv/Scripts/python.exe`. Đoạn này tạo warehouse mới và chỉ lưu manifest cùng các kết quả quan sát vào `lab/results`.

```python
import json
import shutil
import sys
import tempfile
from pathlib import Path

sys.path.insert(0, "lab/src")
import template as lab

results = Path("lab/results")
with tempfile.TemporaryDirectory(prefix="lab19_evidence_") as tmp:
    base = Path(tmp)
    m1 = lab.run_time_travel_proof(base / "m1")
    source = Path(m1["manifest_path"])
    shutil.copyfile(source, results / "run_manifest.json")
    assert source.read_bytes() == (results / "run_manifest.json").read_bytes()
    m1["manifest_path"] = "lab/results/run_manifest.json"
    output = {
        "m1": m1,
        "m2": lab.run_direct_vs_catalog_drill(base / "m2"),
        "m3": lab.run_delete_but_still_there_drill(base / "m3"),
        "m4": lab.run_hash_keyed_reembed_drill(),
        "m5": lab.run_partition_pruning_drill(base / "m5"),
        "stretch": lab.run_v2_to_v3_upgrade_drill(base / "s1"),
    }
    (results / "drill-results.json").write_text(
        json.dumps(output, indent=2, ensure_ascii=False) + "\n",
        encoding="utf-8",
    )
```

Đoạn mã tái lập trên đã được thực thi thành công, với output ở [reproduce.txt](../../lab/results/reproduce.txt). Snapshot bắt đầu từ `1001` trong warehouse mới, còn tên file dữ liệu có UUID nên có thể khác giữa các lượt chạy. Warehouse tạm có thể tạo lại từ code và raw-data, không được commit toàn bộ vào bài nộp.

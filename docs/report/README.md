# Báo cáo CultureMap VN

Nguồn XeLaTeX của báo cáo môn CO3013, lớp L01.

**[Mở báo cáo chính (PDF)](culturemap-vn-report-outline.pdf)**

## Nội dung hiện tại

- Chương 1 trình bày bài toán, mục tiêu, người dùng và phạm vi đề tài.
- Chương 2 trình bày cơ sở lý thuyết và khảo sát bốn hệ thống liên quan.
- Chương 3 trình bày yêu cầu, vòng đời trạng thái và danh sách 15 use case.
  Nhóm quản lý kho tri thức (UC-07 đến UC-12) có sáu bảng đặc tả riêng và một cặp sơ đồ tương tác tổng hợp.
- Mục 4.3 trình bày yêu cầu lưu trữ, EERD v2, `AuditLog` và các ràng buộc toàn vẹn.
- Mục 4.5 liên kết đến 10 sơ đồ tuần tự ở Chương 3.
- Chương 5 xác định phạm vi hỏi đáp bằng RAG và thử nghiệm fine-tuning quy mô nhỏ.

## Tệp theo nhóm use case

| Nhóm | Nội dung LaTeX | Sơ đồ tuần tự và hoạt động |
| --- | --- | --- |
| UC-01–03 | [UC-01](sections/03-uc01.tex), [UC-02](sections/03-uc02.tex), [UC-03](sections/03-uc03.tex) | [Draw.io UC-01–03](diagrams/drawio/uc01-03.drawio) |
| UC-04–06 | [UC-04](sections/03-uc04.tex), [UC-05](sections/03-uc05.tex), [UC-06](sections/03-uc06.tex) | [PlantUML](diagrams/plantuml/), [Draw.io UC-04–06](diagrams/drawio/uc04-06.drawio) |
| UC-07–12 | [Mục nhóm](sections/03-knowledge-management.tex), [UC-07](sections/03-uc07.tex), [UC-08](sections/03-uc08.tex), [UC-09](sections/03-uc09.tex), [UC-10](sections/03-uc10.tex), [UC-11](sections/03-uc11.tex), [UC-12](sections/03-uc12.tex) | [Draw.io](diagrams/drawio/knowledge-management-uc13-15.drawio) |
| UC-13–15 | [UC-13](sections/03-uc13.tex), [UC-14](sections/03-uc14.tex), [UC-15](sections/03-uc15.tex) | [Draw.io](diagrams/drawio/knowledge-management-uc13-15.drawio) |

[Nguồn PlantUML](diagrams/plantuml/) chứa các sơ đồ use case và sơ đồ tổng quan.

[Đặc tả gốc UC-01–03](assets/specifications/uc01-03.pdf) được lưu để đối chiếu.

## Sửa và biên dịch

- `main.tex` ghép các chương từ `sections/`.
- `metadata.tex` và `frontmatter.tex` chứa thông tin môn và nhóm.
- `assets/` chứa ảnh của báo cáo và nguồn ảnh khảo sát.
- `diagrams/` chứa nguồn PlantUML, nguồn Draw.io và các sơ đồ vector.

Chạy từ thư mục gốc của repo với XeLaTeX và `latexmk`.

```sh
make -C docs/report
```

PDF được xuất vào `docs/report/culturemap-vn-report-outline.pdf`.

Xem [hướng dẫn cập nhật sơ đồ](diagrams/README.md) khi chỉnh sửa hình.

# Sơ đồ CultureMap VN

`plantuml/` và `drawio/` chứa nguồn chỉnh sửa. `output/` chứa sơ đồ vector
để nhúng vào LaTeX. Khi thay đổi nội dung, sửa nguồn rồi xuất lại hình.

## Quy ước trình bày

- Nền trắng, viền và mũi tên đen, không bóng đổ; font Arial.
- Actor ở ngoài khung hệ thống. Use case đặt tên tiếng Việt, mã ở dòng cuối.
  Quan hệ include và extend thể hiện hành vi bắt buộc được dùng chung hoặc
  hành vi mở rộng tại một điểm có điều kiện.
- Activity dùng cú pháp swimlane, `if`, `repeat`, `start` và `stop` của
  PlantUML; tác vụ ở đúng bên chịu trách nhiệm. Nhánh không hợp lệ phải kết
  thúc hoặc quay lại xử lý, không tiếp tục ghi dữ liệu hay trả kết quả.
- State diagram dùng sự kiện `lowerCamelCase`, điều kiện `[guard]`, tác động
  `/ action`. Tên trạng thái bám theo vòng đời trong Chương 3.
- Chú thích nằm dưới hình. Mỗi sơ đồ tuần tự và hoạt động được đặt nguyên
  hình trên một trang A4 dọc. PDF vector cho phép phóng to để đọc sơ đồ dài.
- Các sơ đồ dùng bộ dựng Smetana, ELK và activity tích hợp trong PlantUML.

## Các nguồn đã tham khảo về cách vẽ

Workspace `Công nghệ phần mềm BTL`:

- `docs/phase-1/diagrams/plantuml/README.md`: nền trắng, nét đen, grouping,
  actor ngoài boundary, mã nguồn và đầu ra vector.
- `docs/phase-2/diagrams/plantuml/system-use-case.puml`, `uc-gen-03.puml`:
  actor, package, tên/mã use case và cách phân biệt association/include/extend.
- `docs/phase-2/diagrams/plantuml/sim-style.puml`,
  `activity-uc-gen-03.puml`, `activity-uc-sim-01.puml`: style và swimlane,
  rẽ nhánh, vòng lặp, kết thúc khi bị từ chối.
- `docs/phase-2/diagrams/plantuml/state-simulation-run.puml`,
  `state-account.puml`: sự kiện, guard, action và nội dung bên trong state.
- `docs/phase-2/uml-conventions.md`: cách đặt tên và giữ nhất quán ngữ nghĩa.
- `docs/phase-3/diagrams/plantuml/design-style.puml`: cấu hình dùng chung.
- Các script `render-*.mjs`: dựng cục bộ từ `.puml` sang SVG rồi PDF.

Chỉ vận dụng cách trình bày; nội dung và mã nghiệp vụ của các sơ đồ mới bám theo Chương 3 hiện tại.

## Dựng lại sơ đồ PlantUML

Cần Node.js, Java, PlantUML JAR và `rsvg-convert`. Bộ hình hiện được dựng
bằng PlantUML 1.2026.8. Không đưa JAR hoặc đường dẫn công cụ riêng của một
máy vào Git. Từ `docs/report/`:

```sh
make diagrams PLANTUML_JAR=/duong/dan/plantuml.jar
make
```

Có thể đặt `UML_JAVA_BIN`, `UML_RSVG_BIN` nếu chương trình không nằm trong
PATH. `make` thông thường sử dụng các PDF sơ đồ đã có, không cần JAR.
Sau khi sửa nguồn, dựng lại cả SVG/PDF và kiểm tra hình trong báo cáo.

## Danh mục hiện tại

Sơ đồ tổng quan dùng hai tệp PlantUML `chapter3-usecases*.puml`.
Các hình trạng thái được lưu trong [`assets/chapter3/`](../assets/chapter3/).
Mục 3.6 trình bày ba sơ đồ của từng use case từ UC-01 đến UC-15. Chương 4
liên kết tới từng sơ đồ tuần tự trong Chương 3.

## Sơ đồ UC-01 đến UC-03

[`drawio/uc01-03.drawio`](drawio/uc01-03.drawio) chứa sáu tab gốc: ba
sơ đồ hoạt động và ba sơ đồ tuần tự. Mỗi tab được xuất thành một PDF
vector trong `output/` với tên `activity-uc0[123].pdf` hoặc
`sequence-uc0[123].pdf`. Báo cáo đặt hai hình cạnh bảng đặc tả của mỗi UC
trong Chương 3, mỗi hình trên một trang A4 riêng.

## Sơ đồ UC-04 đến UC-06

Mỗi tệp `plantuml/usecase-uc0[456].puml`, `plantuml/activity-uc0[456].puml`
hoặc `plantuml/sequence-uc0[456].puml` tạo một hình vector duy nhất.
Lệnh `make diagrams` xuất cả SVG và PDF.
Bản chỉnh sửa trong Draw.io nằm tại [`drawio/uc04-06.drawio`](drawio/uc04-06.drawio).

`docs/report/sections/03-uc04.tex`, `03-uc05.tex` và `03-uc06.tex` đặt ba
sơ đồ cạnh bảng đặc tả của từng use case. Sơ đồ use case dùng trang A4 dọc.
Mỗi sơ đồ tuần tự và hoạt động có một trang A4 riêng.

## Sơ đồ UC-07 đến UC-12

Mỗi mã UC có ba tệp PlantUML mang tiền tố `usecase-`, `sequence-` và
`activity-`. Sơ đồ use case nằm trước bảng đặc tả, sơ đồ tuần tự và hoạt
động nằm trên các trang riêng ngay sau bảng. Sơ đồ tuần tự dùng thanh
kích hoạt theo vòng đời xử lý yêu cầu. Sơ đồ hoạt động dùng hai swimlane
cho Quản trị viên và Hệ thống.

## Sơ đồ UC-13 đến UC-15

[`drawio/knowledge-management-uc13-15.drawio`](drawio/knowledge-management-uc13-15.drawio)
chứa sơ đồ tương tác của UC-13 đến UC-15 và cặp sơ đồ quản lý kho tri thức
tổng hợp từ bản báo cáo trước. Sơ đồ hoạt động UC-15 thể hiện EF-02 khi
tri thức không còn khả dụng và EF-03 khi truy xuất dữ liệu thất bại.

Khi thay đổi sơ đồ, xuất từng tab thành một PDF vector bằng Draw.io Desktop.
[Tài liệu CLI Draw.io](https://github.com/jgraph/drawio/wiki/Desktop-App#command-line-interface)

# CultureMap VN

CultureMap VN is a web project for exploring Vietnam's cultural heritage and local identity. Readers can discover food, landmarks, festivals, traditional crafts, and customs through an interactive map and articles with references they can consult.

## Project scope

The course project covers public discovery and a review workflow for contributions and corrections. The initial dataset is planned for three to five provinces and cities across northern, central, and southern Vietnam. The team prepares the initial articles from identifiable sources.

1. **Explore a place.** Select a supported province or city on the map or search for it by name. Browse the categories available for that location, open an article, and consult the sources linked to its current published version. Areas outside the dataset remain visible on the map.
2. **Contribute or report an issue.** Submit a new article with supporting sources or report inaccurate or outdated information about the version being read. Members can track their own submissions and review outcomes.
3. **Review and publish.** Administrators check sources and evidence, decide whether to accept a submission, and record the outcome. An approved contribution creates a new article. A published correction creates a new version of an existing article and preserves its history.

## User roles

| Role | Access |
| --- | --- |
| Guest | Explore the map, browse categories, and read published articles and their references without signing in. |
| Member | Use the public features, submit contributions and reports, and follow the status of their own requests. |
| Administrator | Manage articles, sources, and members' account status. Review submissions, publish content, and maintain version history. |

The full specification covers ten use cases, including article bookmarks as an extension to the core workflows.

## AI component

- **Article-based Q&A.** The planned retrieval-augmented generation (RAG) feature finds relevant passages from the sources associated with the article's published version. It uses those passages to answer follow-up questions, shows the supporting references, and indicates when the available evidence is insufficient.
- **Fine-tuning study.** The team plans a small-scale experiment with a pretrained model on a task related to CultureMap VN. The team will define the task and evaluation method as part of the study.

## Documentation

| Document | Contents |
| --- | --- |
| [Project report (PDF)](docs/report/culturemap-vn-report-outline.pdf) | Project scope, requirements, business rules, ten use-case specifications, database design, and the AI plan. |
| [Product specification](docs/CULTURE_PLATFORM_SYSTEM_SPEC.md) | System overview, user roles, and functional scope. |
| [Report source and build instructions](docs/report/README.md) | XeLaTeX sources, chapter structure, and links to the use-case files. |
| [Editable diagrams](docs/report/diagrams/README.md) | PlantUML and Draw.io sources and export instructions. |

To build the report, install Make, XeLaTeX, and `latexmk`, then run this command from the repository root.

```sh
make -C docs/report
```

The generated PDF is saved at `docs/report/culturemap-vn-report-outline.pdf`.

## Course and team

Developed for the CO3013 Software Engineering Project, section L01, at Ho Chi Minh City University of Technology (HCMUT). The course instructor is Trương Tuấn Anh.

| Team member | Student ID |
| --- | --- |
| Trần Nhật Bảo Anh | 2410155 |
| Nguyễn Quốc Trung | 2413707 |
| Trương Hữu Quốc | 2412943 |

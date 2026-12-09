# Nien-Cheng Wu — Personal Website

以 [al-folio](https://github.com/alshedivat/al-folio) v1 建立的個人學術網站，部署在 GitHub Pages。

## 要改什麼，去哪裡改

| 頁面 / 內容 | 檔案 |
| --- | --- |
| 網站名稱、網址、整體設定 | `_config.yml` |
| About（自介、大頭照旁的資訊） | `_pages/about.md` |
| About 頁的 news | `_news/*.md`（一則一個檔案） |
| 社群連結圖示（email、LinkedIn、GitHub…） | `_data/socials.yml` |
| Projects 卡片與內頁 | `_projects/*.md`（`importance` 決定排序） |
| CV（目前停用：導覽列的 CV 點了沒反應，恢復方式見 `_pages/cv.html`） | `assets/pdf/` 裡的 PDF（檔名改了只要改 `_data/socials.yml` 的 `cv_pdf`） |
| Volunteering 卡片與內頁（每篇一個檔案，內文可以寫成 blog） | `_volunteering/*.md`（`importance` 決定排序） |
| Awards | `_data/awards.yml` |
| 大頭照 | `assets/img/prof_pic.jpg` |
| 圖片 / 影片 | `assets/img/`、`assets/video/` |

導覽列順序由各頁 front matter 的 `nav_order` 決定（projects 1 → cv 2 → volunteering 3 → awards 4）。

搜尋 `TODO` 可以找到所有還需要補的地方。

## 部署

推到 GitHub 的 `main` 分支後，`.github/workflows/deploy.yml` 會自動 build 並發佈到 `gh-pages` 分支。
第一次需要：

1. Repo → Settings → Actions → General → Workflow permissions → 選 **Read and write permissions**
2. Repo → Settings → Pages → Source 選 **Deploy from a branch**，分支選 **gh-pages**

## 本機預覽（選用）

需要 Ruby（或 Docker）：

```bash
bundle install
bundle exec jekyll serve   # 開 http://localhost:4000
```

或用 Docker：`docker compose up`，開 http://localhost:8080

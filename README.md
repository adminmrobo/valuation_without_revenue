**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 매출이 없어도 기업가치는 만들 수 있다

> 연구실 해설 대시보드 · 회계학(주) + 경영학(보조) · 3편
> 글 · 안상선 ((주)M-Robo 대표)

페르미 추정 → 트래픽 KPI → 추정손익계산서 → VC 방법으로 **매출이 0인 회사의 가치**를 만들고, 배당할인·현금할인·초과이익·Ohlson 모형으로 **기업가치가 무엇으로 결정되는지**를 확인하는 인터랙티브 해설 시리즈입니다. 박사·조수(하루)·초파리 연구원·주판봇이 진행하고, 편마다 라이브 대시보드, 슬라이더 실험, 대결, 생성 AI(코랩) 실습, 확인 퀴즈가 들어 있습니다.

**바로 보기:** `https://adminmrobo.github.io/valuation_without_revenue/`
(저장소 이름을 다르게 만들면 이 주소의 마지막 부분만 바꾸면 됩니다.)

---

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 구성

| 편 | 파일 | 다루는 내용 | 라이브 대시보드 | 코랩 실습 | 대결 |
|---|---|---|---|---|---|
| 목차 | [`index.html`](index.html) | 시리즈 소개, 학습 지도, 실습 모음 | 편별 미리보기 | — | — |
| 1편 | [`01_market_kpi.html`](01_market_kpi.html) | ① 페르미 추정(TAM·SAM·SOM) ② 트래픽 KPI 매출식 | 사례 A 서비스의 하루 | 시장 규모·연도별 매출·레버 민감도 | 매출을 가장 크게 올린 레버 → 주판봇 승 |
| 2편 | [`02_proforma_vc.html`](02_proforma_vc.html) | ③ 추정손익계산서·영업 레버리지 ④ VC 방법(Post/Pre-money) | 36개월 손익 레이스 | 손익표·손익분기 단가·VC 열지도 | 매출 기준 106만 vs 176만 → 조건부 |
| 3편 | [`03_value_models.html`](03_value_models.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson 모형과 부수적 정보 | 세 탱크와 주가 전광판 | 세 모형 동치 확인·Ohlson 회귀 | 첫해 FCF 음수 회사의 가치 → 초파리 승 |

사례 A는 편의점 폐기 직전 신선식품 알림 서비스, 사례 B는 공시 기반 로봇기자를 만드는 투자정보제공 스타트업입니다.

## 폴더

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

각 HTML은 **파일 하나로 완결**됩니다. 외부 라이브러리 없이 글꼴(Google Fonts)만 불러오고, 캐릭터 그림은 파일 안에 들어 있습니다. 더블클릭으로 열어도 됩니다.

## GitHub Pages로 공개하기

1. GitHub에서 새 저장소를 만든다 (예: `valuation_without_revenue`, Public).
2. 이 폴더의 파일을 모두 올린다. 터미널이라면:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. 저장소 **Settings → Pages**에서 Source를 `Deploy from a branch`, Branch를 `main` / `(root)`로 저장한다.
4. 1~2분 뒤 `https://adminmrobo.github.io/valuation_without_revenue/`에서 목차가 열린다.

## 코랩 실습

1. [colab.research.google.com](https://colab.research.google.com)에서 새 노트북을 연다.
2. 각 편의 **생성 AI(코랩)로 실습하기** 섹션에서 프롬프트를 복사해 생성 AI에 붙여 넣고 코드를 받는다.
3. 실행 결과를 페이지의 **기대 결과**표와 맞춘다. 다르면 `colab/` 폴더의 참고 코드와 비교한다.

| 실습 | 확인할 대표 값 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308명, 2020 매출 243,278,840원 |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (가상 표본) |

실습 3은 `statsmodels`가 필요합니다. 코랩에는 기본으로 설치되어 있습니다.

## 남은 일

- [ ] 표지 그림 3장(+목차 표지): `docs/COVER_PROMPTS_valuation_series.md`의 지시문으로 만든 뒤 `assets/img/`에 넣고 각 페이지의 `<!-- lab-cover -->` 자리에 반영
- [ ] 라이선스 정하기 (정하면 이 README와 각 페이지 `page-meta`의 `license`에 기입)
- [ ] 공개 주소가 정해지면 각 페이지 `page-meta`의 `url`에 기입
- [ ] 원 자료 인용 통계·문헌의 원문 확인 (각 편 바닥글과 꾸러미의 "확인 필요" 목록)

## 정확성과 이용 안내

- 사례의 숫자는 강의 자료의 추정·가정값이며, 공식 통계는 원 자료 기준일(2019년)의 값입니다. 실제 사업계획에는 최신 통계로 다시 계산해야 합니다.
- 노란 도장이 찍힌 그림, 라이브 대시보드의 시간대 분포·이벤트, 3편의 예시 회사와 가상 기업 데이터는 설명용 모형입니다.
- 이 시리즈는 교육용이며 **투자 자문이 아닙니다**. 회계 처리·세무 판단은 기준 체계와 기준일을 확인하고 전문가와 상의하세요.

## 출처

- 강의 자료 「매출이 없어도 기업가치는 만들 수 있다 — 페르미 추정 → 트래픽 KPI → 추정손익계산서 → 투자유치」 1부·2부 (2026)
- 원 자료 인용: 과학기술정보통신부 무선통신서비스 통계(2019.08), 인구통계(2019.09), 금융투자협회(2013), 한국거래소(2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) 등 — 원 자료의 선행연구 표에서 인용

각 페이지 맨 아래 **온톨로지·서지 꾸러미**에서 개념 지도(JSON-LD, Turtle, CSV)와 참고문헌(BibTeX, RIS, CSL-JSON)을 ZIP으로 내려받을 수 있습니다.

---

<a id="en"></a>

# Even with no revenue, firm value can be created

> Lab explainer dashboard · Accounting (main) + business administration (support) · Part 3
> Written by Ahn Sangsun (CEO, M-Robo Inc.)

Using Fermi estimation → traffic KPI → pro forma income statement → the VC method to build the **value of a company with zero revenue**, and using the dividend discount, discounted cash flow, residual income, and Ohlson models to check **what determines company value**, this is an interactive explainer series. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot guide the reader. Each part includes a live dashboard, slider experiments, a showdown, a generative AI (Colab) practice, and a comprehension quiz.

**Open it:** `https://adminmrobo.github.io/valuation_without_revenue/`
(If you give the repository a different name, just change the last part of this address.)

---

## Language

This series is available in the Korean original and in six translations.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: when you first open the Korean page, if your browser language is supported, it moves you to that language's version. If you open a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Translated files follow the pattern `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Structure

| Part | Files | What it covers | Live dashboard | Colab practice | Showdown |
|---|---|---|---|---|---|
| Contents | [`index.html`](index.en.html) | Series introduction, study guide, practice set | Part previews | — | — |
| Part 1 | [`01_market_kpi.html`](01_market_kpi.en.html) | ① Fermi estimation (TAM·SAM·SOM) ② traffic KPI revenue formula | A day in the life of Case A's service | Market size, annual revenue, lever sensitivity | Lever that raised revenue the most → AbaBot wins |
| Part 2 | [`02_proforma_vc.html`](02_proforma_vc.en.html) | ③ Pro forma income statement and operating leverage ④ VC method (post/pre-money) | 36-month P&L race | P&L table, break-even unit price, VC heatmap | Revenue basis 1.06 million vs 1.76 million → conditional |
| Part 3 | [`03_value_models.html`](03_value_models.en.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson model and other information | Three tanks and stock price board | Checking equivalence of the three models · Ohlson regression | Value of a company with negative first-year FCF → Fruit Fly wins |

Case A is a fresh-food alert service for convenience stores just before disposal; Case B is an investment information startup building robot journalism based on disclosures.

## Folder

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Each HTML file is **self-contained in one file**. It loads no external libraries, only a font (Google Fonts), and the character illustrations are embedded in the file. You can open it by double-clicking.

## Publishing with GitHub Pages

1. Create a new repository on GitHub (for example `valuation_without_revenue`, Public).
2. Upload all files in this folder. From a terminal:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. In the repository's **Settings → Pages**, set Source to `Deploy from a branch` and Branch to `main` / `(root)`, then save.
4. After 1–2 minutes the contents page opens at `https://adminmrobo.github.io/valuation_without_revenue/`.

## Colab practice

1. Open a new notebook at [colab.research.google.com](https://colab.research.google.com).
2. In each part's **Practice with generative AI (Colab)** section, copy the prompt, paste it into your generative AI, and get the code.
3. Match the run output to the **expected results** table on the page. If it differs, compare with the reference code in the `colab/` folder.

| Practice | Key values to check |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308 people, 2020 revenue 243,278,840 won |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (hypothetical sample) |

Practice 3 requires `statsmodels`. It is installed by default on Colab.

## Remaining tasks

- [ ] Cover illustrations (3 images + contents cover): create them from the prompts in `docs/COVER_PROMPTS_valuation_series.md`, put them in `assets/img/`, and reflect them in each page's `<!-- lab-cover -->` placeholder
- [ ] Decide on a license (once decided, enter it in this README and in each page's `license` in `page-meta`)
- [ ] Once the public address is set, enter it in each page's `url` in `page-meta`
- [ ] Verify the original text of statistics and literature cited from the source material (the "needs checking" list in each part's footer and in the package)

## Accuracy and usage notes

- The figures for the cases are estimates and assumed values from the lecture material; the official statistics are values from the source material's baseline date (2019). For a real business plan, recalculate with the latest statistics.
- The images with a yellow stamp, the time-of-day distribution and events on the live dashboard, and the example companies and hypothetical firm data in Part 3 are illustrative models.
- This series is for education only and is **not investment advice**. For accounting treatment and tax judgments, check the reporting framework and baseline date and consult an expert.

## Sources

- Lecture material "A company can create value with no revenue — Fermi estimation → traffic KPI → pro forma income statement → fundraising" Parts 1 and 2 (2026)
- Cited source statistics: Ministry of Science and ICT wireless telecom service statistics (2019.08), population statistics (2019.09), Financial Investment Association (2013), Korea Exchange (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999), etc. — cited from the prior-research table in the source material

From the **Ontology & bibliography package** at the bottom of each page, you can download the concept map (JSON-LD, Turtle, CSV) and the references (BibTeX, RIS, CSL-JSON) as a ZIP.

---

<a id="zh"></a>

# 没有收入也能创造企业价值

> 研究室解说仪表盘 · 会计学（主）+ 经营学（辅） · 第3篇
> 作者 安相善（M-Robo 公司 CEO）

通过费米估算 → 流量 KPI → 预估损益表 → VC 法，构建**收入为零的公司的价值**，并借助股利折现、现金流折现、剩余收益与 Ohlson 模型，确认**企业价值由什么决定**的互动解说系列。博士、助手（Haru）、果蝇研究员、算盘宝依次讲解，每篇都包含实时仪表盘、滑块实验、对决、生成式 AI（Colab）实践与随堂测验。

**直接查看：** `https://adminmrobo.github.io/valuation_without_revenue/`
（若仓库名不同，只需更改该地址的最后一部分。）

---

## 语言

本系列提供韩文原版与6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，则自动切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 篇 | 文件 | 内容概要 | 实时仪表盘 | Colab 实践 | 对决 |
|---|---|---|---|---|---|
| 目录 | [`index.html`](index.zh.html) | 系列简介、学习指南、实践合集 | 各篇预览 | — | — |
| 第1篇 | [`01_market_kpi.html`](01_market_kpi.zh.html) | ① 费米估算（TAM·SAM·SOM） ② 流量 KPI 收入公式 | 案例A服务的一天 | 市场规模·各年收入·杠杆敏感度 | 对收入提升最大的杠杆 → 算盘宝胜 |
| 第2篇 | [`02_proforma_vc.html`](02_proforma_vc.zh.html) | ③ 预估损益表·经营杠杆 ④ VC 法（Post/Pre-money） | 36个月损益竞赛 | 损益表·盈亏平衡单价·VC 热力图 | 收入基准 106万 vs 176万 → 有条件 |
| 第3篇 | [`03_value_models.html`](03_value_models.zh.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson 模型与附加信息 | 三个水箱与股价电子屏 | 三种模型等价性验证·Ohlson 回归 | 首年自由现金流为负的公司价值 → 果蝇胜 |

案例A是即将在便利店报废前提醒销售新鲜食品的服务，案例B是基于公告自动生成报道的投资信息初创公司。

## 文件夹

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

每个 HTML 都是**单文件、自成一体**的。不依赖外部库，只加载字体（Google Fonts），角色图片也内嵌于文件中。双击即可打开。

## 通过 GitHub Pages 发布

1. 在 GitHub 上新建仓库（例如 `valuation_without_revenue`，设为 Public）。
2. 将本文件夹中的所有文件上传。若使用终端：
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. 在仓库的 **Settings → Pages** 中将 Source 设为 `Deploy from a branch`，Branch 设为 `main` / `(root)` 并保存。
4. 1~2分钟后，在 `https://adminmrobo.github.io/valuation_without_revenue/` 即可打开目录。

## Colab 实践

1. 在 [colab.research.google.com](https://colab.research.google.com) 中新建笔记本。
2. 在各篇的 **用生成式 AI（Colab）实践** 部分复制提示词，粘贴给生成式 AI 并获取代码。
3. 将运行结果与页面中的 **预期结果** 表格对照。若不一致，可与 `colab/` 文件夹中的参考代码比较。

| 实践 | 需要确认的关键数值 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人，2020年收入 243,278,840韩元 |
| 2 | 2022年营业利润298,533,962韩元，投后估值 8.85 / 1.35 / 72.69亿韩元 |
| 3 | DDM = DCF = RIM = 1,731.1，R² 0.437 → 0.749（虚拟样本） |

实践3需要 `statsmodels`。Colab 中已默认安装。

## 待办事项

- [ ] 封面插图3张（+目录封面）：按 `docs/COVER_PROMPTS_valuation_series.md` 中的指令制作后放入 `assets/img/`，并在各页面的 `<!-- lab-cover -->` 位置替换
- [ ] 确定许可协议（确定后填入本 README 及各页面 `page-meta` 的 `license`）
- [ ] 公开地址确定后，填入各页面 `page-meta` 的 `url`
- [ ] 核对引用的原始资料统计与文献原文（各篇页脚与资料包中的“待核实”清单）

## 准确性与使用说明

- 案例中的数字为讲义中的估算与假设值，官方统计为原始资料基准日（2019年）的数值。实际商业计划书应使用最新统计重新计算。
- 带有黄色印章的图片、实时仪表盘中的时段分布与事件、第3篇中的示例公司与虚拟企业数据均为示意模型。
- 本系列仅供教育用途，**不构成投资建议**。会计处理与税务判断请先确认准则体系与基准日，并咨询专业人士。

## 出处

- 讲义《没有收入也能创造企业价值——费米估算 → 流量 KPI → 预估损益表 → 投资募集》第1部、第2部（2026）
- 原始资料引用：韩国科学技术信息通信部无线通信服务统计（2019.08）、人口统计（2019.09）、韩国金融投资协会（2013）、韩国交易所（2014）
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995)、Preinreich (1938)、Lev & Zarowin (1999) 等——引自原始资料中的先行研究表

每个页面底部的 **本体·文献包** 可以以 ZIP 形式下载概念图（JSON-LD、Turtle、CSV）与参考文献（BibTeX、RIS、CSL-JSON）。

---

<a id="ja"></a>

# 売上がなくても企業価値は作れる

> 研究室解説ダッシュボード · 会計学(主) + 経営学(補助) · 3話
> 執筆 · アン・サンソン（(株)M-Robo 代表）

フェルミ推定 → トラフィックKPI → 見積損益計算書 → VC法で**売上ゼロの会社の価値**を作り、配当割引・現金割引・超過利益・Ohlsonモデルで**企業価値が何によって決まるか**を確かめるインタラクティブ解説シリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、各話にライブダッシュボード、スライダー実験、対決、生成AI（Colab）実習、確認クイズが入っています。

**すぐ見る:** `https://adminmrobo.github.io/valuation_without_revenue/`
（リポジトリ名を変えた場合は、このアドレスの最後の部分だけ変えてください。）

---

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 話 | ファイル | 扱う内容 | ライブダッシュボード | Colab実習 | 対決 |
|---|---|---|---|---|---|
| 目次 | [`index.html`](index.ja.html) | シリーズ紹介、学習ガイド、実習集 | 各話のプレビュー | — | — |
| 第1話 | [`01_market_kpi.html`](01_market_kpi.ja.html) | ① フェルミ推定（TAM·SAM·SOM） ② トラフィックKPI売上式 | 事例Aサービスの一日 | 市場規模・年度別売上・レバー感度 | 売上を最も大きく上げたレバー → アバボットの勝ち |
| 第2話 | [`02_proforma_vc.html`](02_proforma_vc.ja.html) | ③ 見積損益計算書・営業レバレッジ ④ VC法（Post/Pre-money） | 36ヶ月の損益レース | 損益表・損益分岐単価・VCヒートマップ | 売上基準106万 vs 176万 → 条件付き |
| 第3話 | [`03_value_models.html`](03_value_models.ja.html) | ⑤ DDM·DCF·RIM ⑥ Ohlsonモデルと付随情報 | 3つのタンクと株価電光掲示板 | 3モデルの同値確認・Ohlson回帰 | 初年度FCFが負の会社の価値 → ショウジョウバエの勝ち |

事例Aはコンビニの廃棄直前の生鮮食品通知サービス、事例Bは公示をもとにロボット記者を作る投資情報提供スタートアップです。

## フォルダ

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

各HTMLは**ファイル1つで完結**しています。外部ライブラリは使わず、フォント（Google Fonts）だけを読み込み、キャラクターの絵はファイルの中に入っています。ダブルクリックで開いても構いません。

## GitHub Pagesで公開する

1. GitHubで新しいリポジトリを作る（例: `valuation_without_revenue`、Public）。
2. このフォルダのファイルをすべてアップロードする。ターミナルなら:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. リポジトリの**Settings → Pages**で、Sourceを `Deploy from a branch`、Branchを `main` / `(root)` にして保存する。
4. 1〜2分後に `https://adminmrobo.github.io/valuation_without_revenue/` で目次が開きます。

## Colab実習

1. [colab.research.google.com](https://colab.research.google.com)で新しいノートブックを開く。
2. 各話の**生成AI（Colab）で実習する**セクションでプロンプトをコピーし、生成AIに貼り付けてコードを受け取る。
3. 実行結果をページの**期待される結果**の表と照らし合わせる。違う場合は `colab/` フォルダの参考コードと比べる。

| 実習 | 確認すべき代表値 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人、2020売上 243,278,840ウォン |
| 2 | 2022年営業利益 298,533,962ウォン、Post-money 8.85 / 1.35 / 72.69億ウォン |
| 3 | DDM = DCF = RIM = 1,731.1、R² 0.437 → 0.749（仮想標本） |

実習3には `statsmodels` が必要です。Colabには標準でインストールされています。

## 残りの作業

- [ ] 表紙の絵3枚（+目次の表紙）: `docs/COVER_PROMPTS_valuation_series.md` の指示文で作成し、`assets/img/` に入れて各ページの `<!-- lab-cover -->` の場所に反映する
- [ ] ライセンスを決める（決めたらこのREADMEと各ページの `page-meta` の `license` に記入）
- [ ] 公開アドレスが決まったら、各ページの `page-meta` の `url` に記入する
- [ ] 原資料の引用統計・文献の原文確認（各話のフッターとフッターの「要確認」リスト）

## 正確性と利用上の注意

- 事例の数字は講義資料の推定・仮定値で、公式統計は原資料の基準日（2019年）の値です。実際の事業計画には最新の統計で計算し直す必要があります。
- 黄色のスタンプが押された絵、ライブダッシュボードの時間帯分布・イベント、第3話の例示企業と仮想企業データは説明用のモデルです。
- このシリーズは教育用であり、**投資助言ではありません**。会計処理・税務判断は基準体系と基準日を確認し、専門家と相談してください。

## 出典

- 講義資料「売上がなくても企業価値は作れる — フェルミ推定 → トラフィックKPI → 見積損益計算書 → 投資誘致」第1部・第2部（2026）
- 原資料からの引用: 科学技術情報通信部 無線通信サービス統計（2019.08）、人口統計（2019.09）、金融投資協会（2013）、韓国取引所（2014）
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995)、Preinreich (1938)、Lev & Zarowin (1999) など — 原資料の先行研究表から引用

各ページ最下部の**オントロジー・書誌パッケージ**から、概念マップ（JSON-LD、Turtle、CSV）と参考文献（BibTeX、RIS、CSL-JSON）をZIPでダウンロードできます。

---

<a id="uz"></a>

# Savdosi yo'q bo'lsa ham korxona qiymati yaratilishi mumkin

> Tadqiqot xonasi sharhi boshqaruv paneli · Buxgalteriya hisobi (asosiy) + menejment (yordamchi) · 3-qism
> Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

Fermi bahosi → trafik KPI → taxminiy foyda-zarar hisoboti → VC usuli orqali **daromadi nolga teng kompaniyaning qiymatini** hisoblaymiz, dividendlarni diskontlash, pul oqimini diskontlash, ortiqcha foyda va Ohlson modellari bilan esa **kompaniya qiymati nima bilan belgilanishini** koʻrib chiqamiz. Bu interaktiv sharh seriyasini Doktor, yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot olib boradi; har bir qismda jonli boshqaruv paneli, slayderli tajribalar, bellashuv, generativ AI (Colab) amaliyoti va tekshiruv savollari bor.

**Bu yerda koʻring:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Repozitoriy nomini boshqacha qilsangiz, bu manzilning oxirgi qismini oʻzgartiring.)

---

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi

| Qism | Fayllar | Qamrab olingan mavzular | Jonli boshqaruv paneli | Colab amaliyoti | Bellashuv |
|---|---|---|---|---|---|
| Mundarija | [`index.html`](index.uz.html) | Seriya kirishi, oʻquv yoʻl xaritasi, amaliyot toʻplami | Qismlar boʻyicha koʻrib chiqish | — | — |
| 1-qism | [`01_market_kpi.html`](01_market_kpi.uz.html) | ① Fermi bahosi (TAM·SAM·SOM) ② Trafik KPI daromad formulasi | A holat xizmatining bir kuni | Bozor hajmi·yillik daromad·omil sezgirligi | Daromadni eng koʻp oshirgan omil → AbaBot gʻolib |
| 2-qism | [`02_proforma_vc.html`](02_proforma_vc.uz.html) | ③ Taxminiy foyda-zarar hisoboti·operatsion leverij ④ VC usuli (Post/Pre-money) | 36 oylik foyda-zarar poygasi | Foyda-zarar jadvali·zararsizlik narxi·VC issiqlik xaritasi | 매출 기준 106만 vs 176만 → 조건부 |
| 3-qism | [`03_value_models.html`](03_value_models.uz.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson modeli va qoʻshimcha axborot | Uch idish va aksiya taxtasi | Uch modelning ekvivalentligi · Ohlson regressiyasi | Birinchi yil FCF manfiy boʻlgan kompaniya qiymati → Pashsha gʻolib |

A holat — doʻkon yopilishi arafasidagi yangi mahsulotlar haqida bildirishnoma xizmati, B holat — e'lonlarga asoslangan robot-muxbir yaratuvchi investitsiya axborot startapi.

## Papka

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Har bir HTML **bitta fayl sifatida toʻliq** ishlaydi. Tashqi kutubxonasiz, faqat shriftlar (Google Fonts) yuklanadi, personaj rasmlari faylning ichida. Ikki marta bosib ham ochish mumkin.

## GitHub Pages orqali ochiq qilish

1. GitHub da yangi repozitoriy yarating (masalan, `valuation_without_revenue`, Public).
2. Bu papkadagi barcha fayllarni yuklang. Terminal orqali:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. Repozitoriy **Settings → Pages** boʻlimida Source ni `Deploy from a branch`, Branch ni `main` / `(root)` qilib saqlang.
4. 1–2 daqiqadan keyin `https://adminmrobo.github.io/valuation_without_revenue/` da mundarija ochiladi.

## Colab amaliyoti

1. [colab.research.google.com](https://colab.research.google.com) da yangi notebook oching.
2. Har bir qismning **generativ AI (Colab) bilan amaliyot** boʻlimidagi so'rovni nusxalab, generativ AI ga qoʻying va kodni oling.
3. Ishga tushirish natijasini sahifadagi **kutilgan natija** jadvali bilan solishtiring. Farq boʻlsa, `colab/` papkasidagi yordamchi kod bilan taqqoslang.

| Amaliyot | Tekshiriladigan asosiy qiymatlar |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 kishi, 2020-yil daromadi 243 278 840 von |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (virtual namuna) |

3-amaliyot uchun `statsmodels` kerak. Colab da u odatda oldindan oʻrnatilgan.

## Qolgan ishlar

- [ ] Muqova rasmlari (3 ta + mundarija muqovasi): `docs/COVER_PROMPTS_valuation_series.md` dagi koʻrsatmalar bilan yaratilib, `assets/img/` ga joylanadi va har bir sahifadagi `<!-- lab-cover -->` oʻrniga qoʻyiladi
- [ ] Litsenziyani belgilash (belgilangach, bu README va har bir sahifaning `page-meta` dagi `license` ga kiritiladi)
- [ ] Ochiq manzil belgilangach, har bir sahifaning `page-meta` dagi `url` ga kiritiladi
- [ ] Asl manbadan keltirilgan statistika va adabiyotlarni asl matn bilan tekshirish (har bir qismning pastki qismi va toʻplamdagi "tekshirish kerak" roʻyxati)

## Aniqlik va foydalanish boʻyicha eslatma

- Misollardagi raqamlar dars materialidagi taxmin va farazlar boʻlib, rasmiy statistika asl manbaning hisob sanasi (2019 yil) qiymatlaridir. Haqiqiy biznes-rejada eng yangi statistika bilan qayta hisoblash kerak.
- Sariq muhr bilan belgilangan rasmlar, jonli boshqaruv panelidagi vaqt taqsimoti va voqealar, 3-qismdagi namunaviy kompaniyalar va virtual kompaniya ma'lumotlari tushuntirish uchun moʻljallangan modellardir.
- Bu seriya oʻquv maqsadida tayyorlangan va **investitsiya boʻyicha maslahat emas**. Buxgalteriya hisobi va soliq masalalarida hisob standartlari tizimi va hisobot sanasini tekshiring hamda mutaxassis bilan maslahatlashing.

## Manba

- Dars materiali «Daromad boʻlmasa ham kompaniya qiymatini yaratish mumkin — Fermi bahosi → trafik KPI → taxminiy foyda-zarar hisoboti → investitsiya jalb qilish» 1-qism va 2-qism (2026)
- Asl manbadan keltirilgan: Fan-texnologiya va axborot-kommunikatsiya vazirligining simsiz aloqa xizmatlari statistikasi (2019.08), aholi statistikasi (2019.09), Moliyaviy investitsiyalar assotsiatsiyasi (2013), Koreya birjasi (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) va boshqalar — asl manbadagi adabiyotlar jadvalidan keltirilgan

Har bir sahifaning pastki qismidagi **ontologiya va bibliografiya toʻplami** orqali tushuncha xaritasi (JSON-LD, Turtle, CSV) va adabiyotlar roʻyxati (BibTeX, RIS, CSL-JSON) ni ZIP shaklida yuklab olishingiz mumkin.

---

<a id="ru"></a>

# Компания без выручки тоже может создавать стоимость

> Дашборд-пояснение лаборатории · бухгалтерский учёт (основной) + менеджмент (вспомогательный) · часть 3
> Автор: Ан Сангсун (генеральный директор M-Robo)

Это интерактивная серия пояснений, в которой через оценку Ферми → KPI трафика → прогнозный отчёт о прибылях и убытках → метод VC строится **стоимость компании с нулевой выручкой**, а через модели дисконтирования дивидендов, денежных потоков, сверхприбыли и Олсона проверяется, **что определяет стоимость компании**. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в каждой части есть живой дашборд, эксперименты с ползунками, дуэль, практика с генеративным ИИ (Colab) и квиз.

**Открыть:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Если вы назовёте репозиторий иначе, достаточно поменять последнюю часть этого адреса.)

---

## Язык

Эту серию можно открыть в корейском оригинале и в шести переводах.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Состав

| Часть | Файлы | Содержание | Живой дашборд | Практика в Colab | Дуэль |
|---|---|---|---|---|---|
| Оглавление | [`index.html`](index.ru.html) | Введение в серию, карта обучения, сборник практик | Краткий обзор частей | — | — |
| Часть 1 | [`01_market_kpi.html`](01_market_kpi.ru.html) | ① Оценка Ферми (TAM·SAM·SOM) ② Формула выручки KPI трафика | День сервиса кейса A | Рыночный объём · выручка по годам · чувствительность к рычагам | Рычаг, сильнее всего поднявший выручку → победил АбаБот |
| Часть 2 | [`02_proforma_vc.html`](02_proforma_vc.ru.html) | ③ Прогнозный отчёт о прибылях и убытках · операционный рычаг ④ Метод VC (Post/Pre-money) | Гонка прибылей и убытков за 36 месяцев | Таблица прибылей и убытков · цена безубыточности · тепловая карта VC | 매출 기준 106만 vs 176만 → 조건부 |
| Часть 3 | [`03_value_models.html`](03_value_models.ru.html) | ⑤ DDM·DCF·RIM ⑥ Модель Олсона и сопутствующая информация | Три резервуара и электротабло курса акций | Проверка эквивалентности трёх моделей · регрессия Олсона | Стоимость компании с отрицательным FCF в первый год → победила дрозофила |

Кейс A — сервис уведомлений о свежих продуктах перед списанием в круглосуточном магазине, кейс B — стартап-информационный сервис, создающий роботов-журналистов на основе раскрытий.

## Папка

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Каждый HTML — **полностью самодостаточный файл**. Без внешних библиотек, подгружаются только шрифты (Google Fonts), изображения персонажей встроены в файл. Можно открыть двойным щелчком.

## Публикация через GitHub Pages

1. Создайте новый репозиторий на GitHub (например, `valuation_without_revenue`, Public).
2. Загрузите все файлы этой папки. Через терминал:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. В репозитории откройте **Settings → Pages** и сохраните: Source — `Deploy from a branch`, Branch — `main` / `(root)`.
4. Через 1–2 минуты оглавление откроется по адресу `https://adminmrobo.github.io/valuation_without_revenue/`.

## Практика в Colab

1. Откройте новый блокнот на [colab.research.google.com](https://colab.research.google.com).
2. В разделе **Практика с генеративным ИИ (Colab)** каждой части скопируйте промпт, вставьте его в генеративный ИИ и получите код.
3. Сверьте результат выполнения с таблицей **ожидаемых результатов** на странице. Если не совпадает, сравните с референсным кодом в папке `colab/`.

| Практика | Ключевые значения для проверки |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 чел., выручка 2020 — 243 278 840 вон |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1 731,1, R² 0,437 → 0,749 (условная выборка) |

Для практики 3 нужен `statsmodels`. В Colab он установлен по умолчанию.

## Оставшиеся задачи

- [ ] Обложки (3 изображения + обложка оглавления): создайте по инструкциям из `docs/COVER_PROMPTS_valuation_series.md`, поместите в `assets/img/` и подставьте вместо маркеров `<!-- lab-cover -->` на каждой странице
- [ ] Определить лицензию (после определения внести в этот README и в `license` блока `page-meta` каждой страницы)
- [ ] После определения публичного адреса внести его в `url` блока `page-meta` каждой страницы
- [ ] Проверить оригиналы статистики и литературы, приведённых в исходных материалах (список «требует проверки» в нижнем колонтитуле каждой части и в сборнике)

## Точность и порядок использования

- Цифры в кейсах — это оценки и допущения из лекционного материала, а официальная статистика соответствует базовому году исходного материала (2019). Для реального бизнес-плана их нужно пересчитать по актуальной статистике.
- Изображения с жёлтым штампом, временные распределения и события в живом дашборде, примерные компании и условные данные компаний в части 3 — это модели для пояснения.
- Эта серия предназначена для обучения и **не является инвестиционной консультацией**. По вопросам учёта и налогов сверяйтесь с системой стандартов и базовой датой и консультируйтесь со специалистом.

## Источник

- Лекционный материал «Можно создать стоимость компании без выручки — оценка Ферми → KPI трафика → прогнозный отчёт о прибылях и убытках → привлечение инвестиций», части 1 и 2 (2026)
- Статистика первоисточников: статистика беспроводных коммуникационных услуг Министерства науки и ИКТ (2019.08), демографическая статистика (2019.09), Ассоциация финансовых инвестиций (2013), Корейская биржа (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) и др. — по таблице ранних исследований в исходном материале

В разделе **Сборник онтологии и библиографии** внизу каждой страницы можно скачать ZIP с картой понятий (JSON-LD, Turtle, CSV) и списком литературы (BibTeX, RIS, CSL-JSON).

---

<a id="vi"></a>

# Dù không có doanh thu vẫn có thể tạo ra giá trị doanh nghiệp

> Bảng điều khiển giải thích phòng thí nghiệm · Kế toán học (chính) + Kinh doanh học (phụ) · Phần 3
> Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Đây là loạt giải thích tương tác, dùng ước lượng Fermi → KPI lưu lượng → báo cáo lãi lỗ ước tính → phương pháp VC để tạo ra **giá trị của công ty có doanh thu bằng 0**, rồi xác nhận **giá trị doanh nghiệp được quyết định bởi điều gì** qua chiết khấu cổ tức, chiết khấu dòng tiền, lợi nhuận vượt mức và mô hình Ohlson. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; mỗi tập có bảng điều khiển trực tiếp, thí nghiệm trượt, đối đầu, thực hành AI tạo sinh (Colab) và câu hỏi kiểm tra.

**Xem ngay:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Nếu đặt tên kho lưu trữ khác, chỉ cần đổi phần cuối của địa chỉ này.)

---

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| Tập | Tệp | Nội dung | Bảng điều khiển trực tiếp | Thực hành Colab | Đối đầu |
|---|---|---|---|---|---|
| Mục lục | [`index.html`](index.vi.html) | Giới thiệu loạt bài, bản đồ học tập, bộ thực hành | Xem trước từng tập | — | — |
| Tập 1 | [`01_market_kpi.html`](01_market_kpi.vi.html) | ① Ước lượng Fermi (TAM·SAM·SOM) ② Công thức doanh thu KPI lưu lượng | Một ngày của dịch vụ trường hợp A | Quy mô thị trường · doanh thu theo năm · độ nhạy đòn bẩy | Đòn bẩy làm doanh thu tăng mạnh nhất → AbaBot thắng |
| Tập 2 | [`02_proforma_vc.html`](02_proforma_vc.vi.html) | ③ Báo cáo lãi lỗ ước tính·đòn bẩy kinh doanh ④ Phương pháp VC (Post/Pre-money) | Cuộc đua lãi lỗ 36 tháng | Bảng lãi lỗ · đơn giá hòa vốn · bản đồ nhiệt VC | Theo doanh thu 1.06 triệu so với 1.76 triệu → có điều kiện |
| Tập 3 | [`03_value_models.html`](03_value_models.vi.html) | ⑤ DDM·DCF·RIM ⑥ Mô hình Ohlson và thông tin bổ sung | Ba bể chứa và bảng điện tử giá cổ phiếu | Kiểm tra tương đương ba mô hình · hồi quy Ohlson | Giá trị công ty có FCF âm năm đầu → Ruồi giấm thắng |

Trường hợp A là dịch vụ thông báo thực phẩm tươi sắp hết hạn từ cửa hàng tiện lợi, trường hợp B là startup cung cấp thông tin đầu tư tạo bản tin tự động từ công bố thông tin.

## Thư mục

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Mỗi tệp HTML **hoàn chỉnh trong một tệp**. Không dùng thư viện ngoài, chỉ tải phông chữ (Google Fonts); hình nhân vật nằm sẵn trong tệp. Có thể mở bằng cách nhấp đúp.

## Công khai bằng GitHub Pages

1. Tạo kho lưu trữ mới trên GitHub (ví dụ: `valuation_without_revenue`, Public).
2. Tải lên toàn bộ tệp trong thư mục này. Nếu dùng terminal:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. Trong kho lưu trữ, vào **Settings → Pages**, đặt Source là `Deploy from a branch`, Branch là `main` / `(root)` rồi lưu.
4. Sau 1~2 phút, mục lục sẽ mở tại `https://adminmrobo.github.io/valuation_without_revenue/`.

## Thực hành Colab

1. Mở một sổ tay mới tại [colab.research.google.com](https://colab.research.google.com).
2. Ở mục **Thực hành bằng AI tạo sinh (Colab)** của từng tập, sao chép lời nhắc, dán vào AI tạo sinh và nhận mã.
3. Đối chiếu kết quả chạy với bảng **Kết quả mong đợi** trên trang. Nếu khác, so sánh với mã tham khảo trong thư mục `colab/`.

| Thực hành | Giá trị đại diện cần kiểm tra |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308명, 2020 매출 243,278,840원 |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (mẫu giả lập) |

Thực hành 3 cần `statsmodels`. Colab đã cài sẵn.

## Việc còn lại

- [ ] Ảnh bìa 3 tấm (+ bìa mục lục): tạo theo chỉ dẫn trong `docs/COVER_PROMPTS_valuation_series.md`, đặt vào `assets/img/` rồi cập nhật vào vị trí `<!-- lab-cover -->` của từng trang
- [ ] Quyết định giấy phép (khi đã quyết, ghi vào README này và trường `license` trong `page-meta` của từng trang)
- [ ] Khi đã có địa chỉ công khai, ghi vào trường `url` trong `page-meta` của từng trang
- [ ] Xác nhận nguyên văn các thống kê và tài liệu được trích từ tài liệu gốc (danh sách "cần kiểm tra" ở chân mỗi tập và trong bộ thư viện)

## Độ chính xác và hướng dẫn sử dụng

- Các con số trong trường hợp là giá trị ước tính·giả định trong tài liệu bài giảng; thống kê chính thức là giá trị tại thời điểm tiêu chuẩn của tài liệu gốc (2019). Khi lập kế hoạch kinh doanh thực tế, cần tính lại bằng thống kê mới nhất.
- Hình có con dấu vàng, phân bố theo khung giờ và sự kiện trong bảng điều khiển trực tiếp, các công ty ví dụ và dữ liệu công ty hư cấu ở tập 3 đều là mô hình minh họa.
- Loạt bài này chỉ phục vụ giảng dạy, **không phải tư vấn đầu tư**. Về xử lý kế toán và phán đoán thuế, hãy kiểm tra hệ thống chuẩn mực và ngày tiêu chuẩn, rồi trao đổi với chuyên gia.

## Nguồn

- Tài liệu bài giảng "Dù không có doanh thu vẫn có thể tạo ra giá trị doanh nghiệp — Ước lượng Fermi → KPI lưu lượng → Báo cáo lãi lỗ ước tính → Gọi vốn đầu tư" Phần 1·2 (2026)
- Nguồn trích từ tài liệu gốc: thống kê dịch vụ thông tin di động của Bộ Khoa học và ICT (2019.08), thống kê dân số (2019.09), Hiệp hội Đầu tư Tài chính (2013), Sở Giao dịch Hàn Quốc (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) v.v. — trích từ bảng nghiên cứu trước trong tài liệu gốc

Có thể tải ZIP gồm bản đồ khái niệm (JSON-LD, Turtle, CSV) và tài liệu tham khảo (BibTeX, RIS, CSL-JSON) từ **bộ Bản thể học·Thư mục** ở chân mỗi trang.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Even with no revenue, firm value can be created

> Lab explainer dashboard · Accounting (main) + business administration (support) · Part 3
> Written by Ahn Sangsun (CEO, M-Robo Inc.)

Using Fermi estimation → traffic KPI → pro forma income statement → the VC method to build the **value of a company with zero revenue**, and using the dividend discount, discounted cash flow, residual income, and Ohlson models to check **what determines company value**, this is an interactive explainer series. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot guide the reader. Each part includes a live dashboard, slider experiments, a showdown, a generative AI (Colab) practice, and a comprehension quiz.

**Open it:** `https://adminmrobo.github.io/valuation_without_revenue/`
(If you give the repository a different name, just change the last part of this address.)

---

## Language

This series is available in the Korean original and in six translations.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: when you first open the Korean page, if your browser language is supported, it moves you to that language's version. If you open a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Translated files follow the pattern `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Structure

| Part | Files | What it covers | Live dashboard | Colab practice | Showdown |
|---|---|---|---|---|---|
| Contents | [`index.html`](index.en.html) | Series introduction, study guide, practice set | Part previews | — | — |
| Part 1 | [`01_market_kpi.html`](01_market_kpi.en.html) | ① Fermi estimation (TAM·SAM·SOM) ② traffic KPI revenue formula | A day in the life of Case A's service | Market size, annual revenue, lever sensitivity | Lever that raised revenue the most → AbaBot wins |
| Part 2 | [`02_proforma_vc.html`](02_proforma_vc.en.html) | ③ Pro forma income statement and operating leverage ④ VC method (post/pre-money) | 36-month P&L race | P&L table, break-even unit price, VC heatmap | Revenue basis 1.06 million vs 1.76 million → conditional |
| Part 3 | [`03_value_models.html`](03_value_models.en.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson model and other information | Three tanks and stock price board | Checking equivalence of the three models · Ohlson regression | Value of a company with negative first-year FCF → Fruit Fly wins |

Case A is a fresh-food alert service for convenience stores just before disposal; Case B is an investment information startup building robot journalism based on disclosures.

## Folder

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Each HTML file is **self-contained in one file**. It loads no external libraries, only a font (Google Fonts), and the character illustrations are embedded in the file. You can open it by double-clicking.

## Publishing with GitHub Pages

1. Create a new repository on GitHub (for example `valuation_without_revenue`, Public).
2. Upload all files in this folder. From a terminal:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. In the repository's **Settings → Pages**, set Source to `Deploy from a branch` and Branch to `main` / `(root)`, then save.
4. After 1–2 minutes the contents page opens at `https://adminmrobo.github.io/valuation_without_revenue/`.

## Colab practice

1. Open a new notebook at [colab.research.google.com](https://colab.research.google.com).
2. In each part's **Practice with generative AI (Colab)** section, copy the prompt, paste it into your generative AI, and get the code.
3. Match the run output to the **expected results** table on the page. If it differs, compare with the reference code in the `colab/` folder.

| Practice | Key values to check |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308 people, 2020 revenue 243,278,840 won |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (hypothetical sample) |

Practice 3 requires `statsmodels`. It is installed by default on Colab.

## Remaining tasks

- [ ] Cover illustrations (3 images + contents cover): create them from the prompts in `docs/COVER_PROMPTS_valuation_series.md`, put them in `assets/img/`, and reflect them in each page's `<!-- lab-cover -->` placeholder
- [ ] Decide on a license (once decided, enter it in this README and in each page's `license` in `page-meta`)
- [ ] Once the public address is set, enter it in each page's `url` in `page-meta`
- [ ] Verify the original text of statistics and literature cited from the source material (the "needs checking" list in each part's footer and in the package)

## Accuracy and usage notes

- The figures for the cases are estimates and assumed values from the lecture material; the official statistics are values from the source material's baseline date (2019). For a real business plan, recalculate with the latest statistics.
- The images with a yellow stamp, the time-of-day distribution and events on the live dashboard, and the example companies and hypothetical firm data in Part 3 are illustrative models.
- This series is for education only and is **not investment advice**. For accounting treatment and tax judgments, check the reporting framework and baseline date and consult an expert.

## Sources

- Lecture material "A company can create value with no revenue — Fermi estimation → traffic KPI → pro forma income statement → fundraising" Parts 1 and 2 (2026)
- Cited source statistics: Ministry of Science and ICT wireless telecom service statistics (2019.08), population statistics (2019.09), Financial Investment Association (2013), Korea Exchange (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999), etc. — cited from the prior-research table in the source material

From the **Ontology & bibliography package** at the bottom of each page, you can download the concept map (JSON-LD, Turtle, CSV) and the references (BibTeX, RIS, CSL-JSON) as a ZIP.

---

<a id="en"></a>

# Even with no revenue, firm value can be created

> Lab explainer dashboard · Accounting (main) + business administration (support) · Part 3
> Written by Ahn Sangsun (CEO, M-Robo Inc.)

Using Fermi estimation → traffic KPI → pro forma income statement → the VC method to build the **value of a company with zero revenue**, and using the dividend discount, discounted cash flow, residual income, and Ohlson models to check **what determines company value**, this is an interactive explainer series. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot guide the reader. Each part includes a live dashboard, slider experiments, a showdown, a generative AI (Colab) practice, and a comprehension quiz.

**Open it:** `https://adminmrobo.github.io/valuation_without_revenue/`
(If you give the repository a different name, just change the last part of this address.)

---

## Language

This series is available in the Korean original and in six translations.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: when you first open the Korean page, if your browser language is supported, it moves you to that language's version. If you open a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Translated files follow the pattern `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Structure

| Part | Files | What it covers | Live dashboard | Colab practice | Showdown |
|---|---|---|---|---|---|
| Contents | [`index.html`](index.en.html) | Series introduction, study guide, practice set | Part previews | — | — |
| Part 1 | [`01_market_kpi.html`](01_market_kpi.en.html) | ① Fermi estimation (TAM·SAM·SOM) ② traffic KPI revenue formula | A day in the life of Case A's service | Market size, annual revenue, lever sensitivity | Lever that raised revenue the most → AbaBot wins |
| Part 2 | [`02_proforma_vc.html`](02_proforma_vc.en.html) | ③ Pro forma income statement and operating leverage ④ VC method (post/pre-money) | 36-month P&L race | P&L table, break-even unit price, VC heatmap | Revenue basis 1.06 million vs 1.76 million → conditional |
| Part 3 | [`03_value_models.html`](03_value_models.en.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson model and other information | Three tanks and stock price board | Checking equivalence of the three models · Ohlson regression | Value of a company with negative first-year FCF → Fruit Fly wins |

Case A is a fresh-food alert service for convenience stores just before disposal; Case B is an investment information startup building robot journalism based on disclosures.

## Folder

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Each HTML file is **self-contained in one file**. It loads no external libraries, only a font (Google Fonts), and the character illustrations are embedded in the file. You can open it by double-clicking.

## Publishing with GitHub Pages

1. Create a new repository on GitHub (for example `valuation_without_revenue`, Public).
2. Upload all files in this folder. From a terminal:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. In the repository's **Settings → Pages**, set Source to `Deploy from a branch` and Branch to `main` / `(root)`, then save.
4. After 1–2 minutes the contents page opens at `https://adminmrobo.github.io/valuation_without_revenue/`.

## Colab practice

1. Open a new notebook at [colab.research.google.com](https://colab.research.google.com).
2. In each part's **Practice with generative AI (Colab)** section, copy the prompt, paste it into your generative AI, and get the code.
3. Match the run output to the **expected results** table on the page. If it differs, compare with the reference code in the `colab/` folder.

| Practice | Key values to check |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308 people, 2020 revenue 243,278,840 won |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (hypothetical sample) |

Practice 3 requires `statsmodels`. It is installed by default on Colab.

## Remaining tasks

- [ ] Cover illustrations (3 images + contents cover): create them from the prompts in `docs/COVER_PROMPTS_valuation_series.md`, put them in `assets/img/`, and reflect them in each page's `<!-- lab-cover -->` placeholder
- [ ] Decide on a license (once decided, enter it in this README and in each page's `license` in `page-meta`)
- [ ] Once the public address is set, enter it in each page's `url` in `page-meta`
- [ ] Verify the original text of statistics and literature cited from the source material (the "needs checking" list in each part's footer and in the package)

## Accuracy and usage notes

- The figures for the cases are estimates and assumed values from the lecture material; the official statistics are values from the source material's baseline date (2019). For a real business plan, recalculate with the latest statistics.
- The images with a yellow stamp, the time-of-day distribution and events on the live dashboard, and the example companies and hypothetical firm data in Part 3 are illustrative models.
- This series is for education only and is **not investment advice**. For accounting treatment and tax judgments, check the reporting framework and baseline date and consult an expert.

## Sources

- Lecture material "A company can create value with no revenue — Fermi estimation → traffic KPI → pro forma income statement → fundraising" Parts 1 and 2 (2026)
- Cited source statistics: Ministry of Science and ICT wireless telecom service statistics (2019.08), population statistics (2019.09), Financial Investment Association (2013), Korea Exchange (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999), etc. — cited from the prior-research table in the source material

From the **Ontology & bibliography package** at the bottom of each page, you can download the concept map (JSON-LD, Turtle, CSV) and the references (BibTeX, RIS, CSL-JSON) as a ZIP.

---

<a id="zh"></a>

# 没有收入也能创造企业价值

> 研究室解说仪表盘 · 会计学（主）+ 经营学（辅） · 第3篇
> 作者 安相善（M-Robo 公司 CEO）

通过费米估算 → 流量 KPI → 预估损益表 → VC 法，构建**收入为零的公司的价值**，并借助股利折现、现金流折现、剩余收益与 Ohlson 模型，确认**企业价值由什么决定**的互动解说系列。博士、助手（Haru）、果蝇研究员、算盘宝依次讲解，每篇都包含实时仪表盘、滑块实验、对决、生成式 AI（Colab）实践与随堂测验。

**直接查看：** `https://adminmrobo.github.io/valuation_without_revenue/`
（若仓库名不同，只需更改该地址的最后一部分。）

---

## 语言

本系列提供韩文原版与6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，则自动切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 篇 | 文件 | 内容概要 | 实时仪表盘 | Colab 实践 | 对决 |
|---|---|---|---|---|---|
| 目录 | [`index.html`](index.zh.html) | 系列简介、学习指南、实践合集 | 各篇预览 | — | — |
| 第1篇 | [`01_market_kpi.html`](01_market_kpi.zh.html) | ① 费米估算（TAM·SAM·SOM） ② 流量 KPI 收入公式 | 案例A服务的一天 | 市场规模·各年收入·杠杆敏感度 | 对收入提升最大的杠杆 → 算盘宝胜 |
| 第2篇 | [`02_proforma_vc.html`](02_proforma_vc.zh.html) | ③ 预估损益表·经营杠杆 ④ VC 法（Post/Pre-money） | 36个月损益竞赛 | 损益表·盈亏平衡单价·VC 热力图 | 收入基准 106万 vs 176万 → 有条件 |
| 第3篇 | [`03_value_models.html`](03_value_models.zh.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson 模型与附加信息 | 三个水箱与股价电子屏 | 三种模型等价性验证·Ohlson 回归 | 首年自由现金流为负的公司价值 → 果蝇胜 |

案例A是即将在便利店报废前提醒销售新鲜食品的服务，案例B是基于公告自动生成报道的投资信息初创公司。

## 文件夹

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

每个 HTML 都是**单文件、自成一体**的。不依赖外部库，只加载字体（Google Fonts），角色图片也内嵌于文件中。双击即可打开。

## 通过 GitHub Pages 发布

1. 在 GitHub 上新建仓库（例如 `valuation_without_revenue`，设为 Public）。
2. 将本文件夹中的所有文件上传。若使用终端：
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. 在仓库的 **Settings → Pages** 中将 Source 设为 `Deploy from a branch`，Branch 设为 `main` / `(root)` 并保存。
4. 1~2分钟后，在 `https://adminmrobo.github.io/valuation_without_revenue/` 即可打开目录。

## Colab 实践

1. 在 [colab.research.google.com](https://colab.research.google.com) 中新建笔记本。
2. 在各篇的 **用生成式 AI（Colab）实践** 部分复制提示词，粘贴给生成式 AI 并获取代码。
3. 将运行结果与页面中的 **预期结果** 表格对照。若不一致，可与 `colab/` 文件夹中的参考代码比较。

| 实践 | 需要确认的关键数值 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人，2020年收入 243,278,840韩元 |
| 2 | 2022年营业利润298,533,962韩元，投后估值 8.85 / 1.35 / 72.69亿韩元 |
| 3 | DDM = DCF = RIM = 1,731.1，R² 0.437 → 0.749（虚拟样本） |

实践3需要 `statsmodels`。Colab 中已默认安装。

## 待办事项

- [ ] 封面插图3张（+目录封面）：按 `docs/COVER_PROMPTS_valuation_series.md` 中的指令制作后放入 `assets/img/`，并在各页面的 `<!-- lab-cover -->` 位置替换
- [ ] 确定许可协议（确定后填入本 README 及各页面 `page-meta` 的 `license`）
- [ ] 公开地址确定后，填入各页面 `page-meta` 的 `url`
- [ ] 核对引用的原始资料统计与文献原文（各篇页脚与资料包中的“待核实”清单）

## 准确性与使用说明

- 案例中的数字为讲义中的估算与假设值，官方统计为原始资料基准日（2019年）的数值。实际商业计划书应使用最新统计重新计算。
- 带有黄色印章的图片、实时仪表盘中的时段分布与事件、第3篇中的示例公司与虚拟企业数据均为示意模型。
- 本系列仅供教育用途，**不构成投资建议**。会计处理与税务判断请先确认准则体系与基准日，并咨询专业人士。

## 出处

- 讲义《没有收入也能创造企业价值——费米估算 → 流量 KPI → 预估损益表 → 投资募集》第1部、第2部（2026）
- 原始资料引用：韩国科学技术信息通信部无线通信服务统计（2019.08）、人口统计（2019.09）、韩国金融投资协会（2013）、韩国交易所（2014）
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995)、Preinreich (1938)、Lev & Zarowin (1999) 等——引自原始资料中的先行研究表

每个页面底部的 **本体·文献包** 可以以 ZIP 形式下载概念图（JSON-LD、Turtle、CSV）与参考文献（BibTeX、RIS、CSL-JSON）。

---

<a id="ja"></a>

# 売上がなくても企業価値は作れる

> 研究室解説ダッシュボード · 会計学(主) + 経営学(補助) · 3話
> 執筆 · アン・サンソン（(株)M-Robo 代表）

フェルミ推定 → トラフィックKPI → 見積損益計算書 → VC法で**売上ゼロの会社の価値**を作り、配当割引・現金割引・超過利益・Ohlsonモデルで**企業価値が何によって決まるか**を確かめるインタラクティブ解説シリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、各話にライブダッシュボード、スライダー実験、対決、生成AI（Colab）実習、確認クイズが入っています。

**すぐ見る:** `https://adminmrobo.github.io/valuation_without_revenue/`
（リポジトリ名を変えた場合は、このアドレスの最後の部分だけ変えてください。）

---

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 話 | ファイル | 扱う内容 | ライブダッシュボード | Colab実習 | 対決 |
|---|---|---|---|---|---|
| 目次 | [`index.html`](index.ja.html) | シリーズ紹介、学習ガイド、実習集 | 各話のプレビュー | — | — |
| 第1話 | [`01_market_kpi.html`](01_market_kpi.ja.html) | ① フェルミ推定（TAM·SAM·SOM） ② トラフィックKPI売上式 | 事例Aサービスの一日 | 市場規模・年度別売上・レバー感度 | 売上を最も大きく上げたレバー → アバボットの勝ち |
| 第2話 | [`02_proforma_vc.html`](02_proforma_vc.ja.html) | ③ 見積損益計算書・営業レバレッジ ④ VC法（Post/Pre-money） | 36ヶ月の損益レース | 損益表・損益分岐単価・VCヒートマップ | 売上基準106万 vs 176万 → 条件付き |
| 第3話 | [`03_value_models.html`](03_value_models.ja.html) | ⑤ DDM·DCF·RIM ⑥ Ohlsonモデルと付随情報 | 3つのタンクと株価電光掲示板 | 3モデルの同値確認・Ohlson回帰 | 初年度FCFが負の会社の価値 → ショウジョウバエの勝ち |

事例Aはコンビニの廃棄直前の生鮮食品通知サービス、事例Bは公示をもとにロボット記者を作る投資情報提供スタートアップです。

## フォルダ

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

各HTMLは**ファイル1つで完結**しています。外部ライブラリは使わず、フォント（Google Fonts）だけを読み込み、キャラクターの絵はファイルの中に入っています。ダブルクリックで開いても構いません。

## GitHub Pagesで公開する

1. GitHubで新しいリポジトリを作る（例: `valuation_without_revenue`、Public）。
2. このフォルダのファイルをすべてアップロードする。ターミナルなら:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. リポジトリの**Settings → Pages**で、Sourceを `Deploy from a branch`、Branchを `main` / `(root)` にして保存する。
4. 1〜2分後に `https://adminmrobo.github.io/valuation_without_revenue/` で目次が開きます。

## Colab実習

1. [colab.research.google.com](https://colab.research.google.com)で新しいノートブックを開く。
2. 各話の**生成AI（Colab）で実習する**セクションでプロンプトをコピーし、生成AIに貼り付けてコードを受け取る。
3. 実行結果をページの**期待される結果**の表と照らし合わせる。違う場合は `colab/` フォルダの参考コードと比べる。

| 実習 | 確認すべき代表値 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人、2020売上 243,278,840ウォン |
| 2 | 2022年営業利益 298,533,962ウォン、Post-money 8.85 / 1.35 / 72.69億ウォン |
| 3 | DDM = DCF = RIM = 1,731.1、R² 0.437 → 0.749（仮想標本） |

実習3には `statsmodels` が必要です。Colabには標準でインストールされています。

## 残りの作業

- [ ] 表紙の絵3枚（+目次の表紙）: `docs/COVER_PROMPTS_valuation_series.md` の指示文で作成し、`assets/img/` に入れて各ページの `<!-- lab-cover -->` の場所に反映する
- [ ] ライセンスを決める（決めたらこのREADMEと各ページの `page-meta` の `license` に記入）
- [ ] 公開アドレスが決まったら、各ページの `page-meta` の `url` に記入する
- [ ] 原資料の引用統計・文献の原文確認（各話のフッターとフッターの「要確認」リスト）

## 正確性と利用上の注意

- 事例の数字は講義資料の推定・仮定値で、公式統計は原資料の基準日（2019年）の値です。実際の事業計画には最新の統計で計算し直す必要があります。
- 黄色のスタンプが押された絵、ライブダッシュボードの時間帯分布・イベント、第3話の例示企業と仮想企業データは説明用のモデルです。
- このシリーズは教育用であり、**投資助言ではありません**。会計処理・税務判断は基準体系と基準日を確認し、専門家と相談してください。

## 出典

- 講義資料「売上がなくても企業価値は作れる — フェルミ推定 → トラフィックKPI → 見積損益計算書 → 投資誘致」第1部・第2部（2026）
- 原資料からの引用: 科学技術情報通信部 無線通信サービス統計（2019.08）、人口統計（2019.09）、金融投資協会（2013）、韓国取引所（2014）
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995)、Preinreich (1938)、Lev & Zarowin (1999) など — 原資料の先行研究表から引用

各ページ最下部の**オントロジー・書誌パッケージ**から、概念マップ（JSON-LD、Turtle、CSV）と参考文献（BibTeX、RIS、CSL-JSON）をZIPでダウンロードできます。

---

<a id="uz"></a>

# Savdosi yo'q bo'lsa ham korxona qiymati yaratilishi mumkin

> Tadqiqot xonasi sharhi boshqaruv paneli · Buxgalteriya hisobi (asosiy) + menejment (yordamchi) · 3-qism
> Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

Fermi bahosi → trafik KPI → taxminiy foyda-zarar hisoboti → VC usuli orqali **daromadi nolga teng kompaniyaning qiymatini** hisoblaymiz, dividendlarni diskontlash, pul oqimini diskontlash, ortiqcha foyda va Ohlson modellari bilan esa **kompaniya qiymati nima bilan belgilanishini** koʻrib chiqamiz. Bu interaktiv sharh seriyasini Doktor, yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot olib boradi; har bir qismda jonli boshqaruv paneli, slayderli tajribalar, bellashuv, generativ AI (Colab) amaliyoti va tekshiruv savollari bor.

**Bu yerda koʻring:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Repozitoriy nomini boshqacha qilsangiz, bu manzilning oxirgi qismini oʻzgartiring.)

---

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi

| Qism | Fayllar | Qamrab olingan mavzular | Jonli boshqaruv paneli | Colab amaliyoti | Bellashuv |
|---|---|---|---|---|---|
| Mundarija | [`index.html`](index.uz.html) | Seriya kirishi, oʻquv yoʻl xaritasi, amaliyot toʻplami | Qismlar boʻyicha koʻrib chiqish | — | — |
| 1-qism | [`01_market_kpi.html`](01_market_kpi.uz.html) | ① Fermi bahosi (TAM·SAM·SOM) ② Trafik KPI daromad formulasi | A holat xizmatining bir kuni | Bozor hajmi·yillik daromad·omil sezgirligi | Daromadni eng koʻp oshirgan omil → AbaBot gʻolib |
| 2-qism | [`02_proforma_vc.html`](02_proforma_vc.uz.html) | ③ Taxminiy foyda-zarar hisoboti·operatsion leverij ④ VC usuli (Post/Pre-money) | 36 oylik foyda-zarar poygasi | Foyda-zarar jadvali·zararsizlik narxi·VC issiqlik xaritasi | Revenue basis 1.06 million vs 1.76 million → conditional |
| 3-qism | [`03_value_models.html`](03_value_models.uz.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson modeli va qoʻshimcha axborot | Uch idish va aksiya taxtasi | Uch modelning ekvivalentligi · Ohlson regressiyasi | Birinchi yil FCF manfiy boʻlgan kompaniya qiymati → Pashsha gʻolib |

A holat — doʻkon yopilishi arafasidagi yangi mahsulotlar haqida bildirishnoma xizmati, B holat — e'lonlarga asoslangan robot-muxbir yaratuvchi investitsiya axborot startapi.

## Papka

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Har bir HTML **bitta fayl sifatida toʻliq** ishlaydi. Tashqi kutubxonasiz, faqat shriftlar (Google Fonts) yuklanadi, personaj rasmlari faylning ichida. Ikki marta bosib ham ochish mumkin.

## GitHub Pages orqali ochiq qilish

1. GitHub da yangi repozitoriy yarating (masalan, `valuation_without_revenue`, Public).
2. Bu papkadagi barcha fayllarni yuklang. Terminal orqali:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. Repozitoriy **Settings → Pages** boʻlimida Source ni `Deploy from a branch`, Branch ni `main` / `(root)` qilib saqlang.
4. 1–2 daqiqadan keyin `https://adminmrobo.github.io/valuation_without_revenue/` da mundarija ochiladi.

## Colab amaliyoti

1. [colab.research.google.com](https://colab.research.google.com) da yangi notebook oching.
2. Har bir qismning **generativ AI (Colab) bilan amaliyot** boʻlimidagi so'rovni nusxalab, generativ AI ga qoʻying va kodni oling.
3. Ishga tushirish natijasini sahifadagi **kutilgan natija** jadvali bilan solishtiring. Farq boʻlsa, `colab/` papkasidagi yordamchi kod bilan taqqoslang.

| Amaliyot | Tekshiriladigan asosiy qiymatlar |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 kishi, 2020-yil daromadi 243 278 840 von |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (virtual namuna) |

3-amaliyot uchun `statsmodels` kerak. Colab da u odatda oldindan oʻrnatilgan.

## Qolgan ishlar

- [ ] Muqova rasmlari (3 ta + mundarija muqovasi): `docs/COVER_PROMPTS_valuation_series.md` dagi koʻrsatmalar bilan yaratilib, `assets/img/` ga joylanadi va har bir sahifadagi `<!-- lab-cover -->` oʻrniga qoʻyiladi
- [ ] Litsenziyani belgilash (belgilangach, bu README va har bir sahifaning `page-meta` dagi `license` ga kiritiladi)
- [ ] Ochiq manzil belgilangach, har bir sahifaning `page-meta` dagi `url` ga kiritiladi
- [ ] Asl manbadan keltirilgan statistika va adabiyotlarni asl matn bilan tekshirish (har bir qismning pastki qismi va toʻplamdagi "tekshirish kerak" roʻyxati)

## Aniqlik va foydalanish boʻyicha eslatma

- Misollardagi raqamlar dars materialidagi taxmin va farazlar boʻlib, rasmiy statistika asl manbaning hisob sanasi (2019 yil) qiymatlaridir. Haqiqiy biznes-rejada eng yangi statistika bilan qayta hisoblash kerak.
- Sariq muhr bilan belgilangan rasmlar, jonli boshqaruv panelidagi vaqt taqsimoti va voqealar, 3-qismdagi namunaviy kompaniyalar va virtual kompaniya ma'lumotlari tushuntirish uchun moʻljallangan modellardir.
- Bu seriya oʻquv maqsadida tayyorlangan va **investitsiya boʻyicha maslahat emas**. Buxgalteriya hisobi va soliq masalalarida hisob standartlari tizimi va hisobot sanasini tekshiring hamda mutaxassis bilan maslahatlashing.

## Manba

- Dars materiali «Daromad boʻlmasa ham kompaniya qiymatini yaratish mumkin — Fermi bahosi → trafik KPI → taxminiy foyda-zarar hisoboti → investitsiya jalb qilish» 1-qism va 2-qism (2026)
- Asl manbadan keltirilgan: Fan-texnologiya va axborot-kommunikatsiya vazirligining simsiz aloqa xizmatlari statistikasi (2019.08), aholi statistikasi (2019.09), Moliyaviy investitsiyalar assotsiatsiyasi (2013), Koreya birjasi (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) va boshqalar — asl manbadagi adabiyotlar jadvalidan keltirilgan

Har bir sahifaning pastki qismidagi **ontologiya va bibliografiya toʻplami** orqali tushuncha xaritasi (JSON-LD, Turtle, CSV) va adabiyotlar roʻyxati (BibTeX, RIS, CSL-JSON) ni ZIP shaklida yuklab olishingiz mumkin.

---

<a id="ru"></a>

# Компания без выручки тоже может создавать стоимость

> Дашборд-пояснение лаборатории · бухгалтерский учёт (основной) + менеджмент (вспомогательный) · часть 3
> Автор: Ан Сангсун (генеральный директор M-Robo)

Это интерактивная серия пояснений, в которой через оценку Ферми → KPI трафика → прогнозный отчёт о прибылях и убытках → метод VC строится **стоимость компании с нулевой выручкой**, а через модели дисконтирования дивидендов, денежных потоков, сверхприбыли и Олсона проверяется, **что определяет стоимость компании**. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в каждой части есть живой дашборд, эксперименты с ползунками, дуэль, практика с генеративным ИИ (Colab) и квиз.

**Открыть:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Если вы назовёте репозиторий иначе, достаточно поменять последнюю часть этого адреса.)

---

## Язык

Эту серию можно открыть в корейском оригинале и в шести переводах.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Состав

| Часть | Файлы | Содержание | Живой дашборд | Практика в Colab | Дуэль |
|---|---|---|---|---|---|
| Оглавление | [`index.html`](index.ru.html) | Введение в серию, карта обучения, сборник практик | Краткий обзор частей | — | — |
| Часть 1 | [`01_market_kpi.html`](01_market_kpi.ru.html) | ① Оценка Ферми (TAM·SAM·SOM) ② Формула выручки KPI трафика | День сервиса кейса A | Рыночный объём · выручка по годам · чувствительность к рычагам | Рычаг, сильнее всего поднявший выручку → победил АбаБот |
| Часть 2 | [`02_proforma_vc.html`](02_proforma_vc.ru.html) | ③ Прогнозный отчёт о прибылях и убытках · операционный рычаг ④ Метод VC (Post/Pre-money) | Гонка прибылей и убытков за 36 месяцев | Таблица прибылей и убытков · цена безубыточности · тепловая карта VC | Revenue basis 1.06 million vs 1.76 million → conditional |
| Часть 3 | [`03_value_models.html`](03_value_models.ru.html) | ⑤ DDM·DCF·RIM ⑥ Модель Олсона и сопутствующая информация | Три резервуара и электротабло курса акций | Проверка эквивалентности трёх моделей · регрессия Олсона | Стоимость компании с отрицательным FCF в первый год → победила дрозофила |

Кейс A — сервис уведомлений о свежих продуктах перед списанием в круглосуточном магазине, кейс B — стартап-информационный сервис, создающий роботов-журналистов на основе раскрытий.

## Папка

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Каждый HTML — **полностью самодостаточный файл**. Без внешних библиотек, подгружаются только шрифты (Google Fonts), изображения персонажей встроены в файл. Можно открыть двойным щелчком.

## Публикация через GitHub Pages

1. Создайте новый репозиторий на GitHub (например, `valuation_without_revenue`, Public).
2. Загрузите все файлы этой папки. Через терминал:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. В репозитории откройте **Settings → Pages** и сохраните: Source — `Deploy from a branch`, Branch — `main` / `(root)`.
4. Через 1–2 минуты оглавление откроется по адресу `https://adminmrobo.github.io/valuation_without_revenue/`.

## Практика в Colab

1. Откройте новый блокнот на [colab.research.google.com](https://colab.research.google.com).
2. В разделе **Практика с генеративным ИИ (Colab)** каждой части скопируйте промпт, вставьте его в генеративный ИИ и получите код.
3. Сверьте результат выполнения с таблицей **ожидаемых результатов** на странице. Если не совпадает, сравните с референсным кодом в папке `colab/`.

| Практика | Ключевые значения для проверки |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 чел., выручка 2020 — 243 278 840 вон |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1 731,1, R² 0,437 → 0,749 (условная выборка) |

Для практики 3 нужен `statsmodels`. В Colab он установлен по умолчанию.

## Оставшиеся задачи

- [ ] Обложки (3 изображения + обложка оглавления): создайте по инструкциям из `docs/COVER_PROMPTS_valuation_series.md`, поместите в `assets/img/` и подставьте вместо маркеров `<!-- lab-cover -->` на каждой странице
- [ ] Определить лицензию (после определения внести в этот README и в `license` блока `page-meta` каждой страницы)
- [ ] После определения публичного адреса внести его в `url` блока `page-meta` каждой страницы
- [ ] Проверить оригиналы статистики и литературы, приведённых в исходных материалах (список «требует проверки» в нижнем колонтитуле каждой части и в сборнике)

## Точность и порядок использования

- Цифры в кейсах — это оценки и допущения из лекционного материала, а официальная статистика соответствует базовому году исходного материала (2019). Для реального бизнес-плана их нужно пересчитать по актуальной статистике.
- Изображения с жёлтым штампом, временные распределения и события в живом дашборде, примерные компании и условные данные компаний в части 3 — это модели для пояснения.
- Эта серия предназначена для обучения и **не является инвестиционной консультацией**. По вопросам учёта и налогов сверяйтесь с системой стандартов и базовой датой и консультируйтесь со специалистом.

## Источник

- Лекционный материал «Можно создать стоимость компании без выручки — оценка Ферми → KPI трафика → прогнозный отчёт о прибылях и убытках → привлечение инвестиций», части 1 и 2 (2026)
- Статистика первоисточников: статистика беспроводных коммуникационных услуг Министерства науки и ИКТ (2019.08), демографическая статистика (2019.09), Ассоциация финансовых инвестиций (2013), Корейская биржа (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) и др. — по таблице ранних исследований в исходном материале

В разделе **Сборник онтологии и библиографии** внизу каждой страницы можно скачать ZIP с картой понятий (JSON-LD, Turtle, CSV) и списком литературы (BibTeX, RIS, CSL-JSON).

---

<a id="vi"></a>

# Dù không có doanh thu vẫn có thể tạo ra giá trị doanh nghiệp

> Bảng điều khiển giải thích phòng thí nghiệm · Kế toán học (chính) + Kinh doanh học (phụ) · Phần 3
> Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Đây là loạt giải thích tương tác, dùng ước lượng Fermi → KPI lưu lượng → báo cáo lãi lỗ ước tính → phương pháp VC để tạo ra **giá trị của công ty có doanh thu bằng 0**, rồi xác nhận **giá trị doanh nghiệp được quyết định bởi điều gì** qua chiết khấu cổ tức, chiết khấu dòng tiền, lợi nhuận vượt mức và mô hình Ohlson. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; mỗi tập có bảng điều khiển trực tiếp, thí nghiệm trượt, đối đầu, thực hành AI tạo sinh (Colab) và câu hỏi kiểm tra.

**Xem ngay:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Nếu đặt tên kho lưu trữ khác, chỉ cần đổi phần cuối của địa chỉ này.)

---

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| Tập | Tệp | Nội dung | Bảng điều khiển trực tiếp | Thực hành Colab | Đối đầu |
|---|---|---|---|---|---|
| Mục lục | [`index.html`](index.vi.html) | Giới thiệu loạt bài, bản đồ học tập, bộ thực hành | Xem trước từng tập | — | — |
| Tập 1 | [`01_market_kpi.html`](01_market_kpi.vi.html) | ① Ước lượng Fermi (TAM·SAM·SOM) ② Công thức doanh thu KPI lưu lượng | Một ngày của dịch vụ trường hợp A | Quy mô thị trường · doanh thu theo năm · độ nhạy đòn bẩy | Đòn bẩy làm doanh thu tăng mạnh nhất → AbaBot thắng |
| Tập 2 | [`02_proforma_vc.html`](02_proforma_vc.vi.html) | ③ Báo cáo lãi lỗ ước tính·đòn bẩy kinh doanh ④ Phương pháp VC (Post/Pre-money) | Cuộc đua lãi lỗ 36 tháng | Bảng lãi lỗ · đơn giá hòa vốn · bản đồ nhiệt VC | Theo doanh thu 1.06 triệu so với 1.76 triệu → có điều kiện |
| Tập 3 | [`03_value_models.html`](03_value_models.vi.html) | ⑤ DDM·DCF·RIM ⑥ Mô hình Ohlson và thông tin bổ sung | Ba bể chứa và bảng điện tử giá cổ phiếu | Kiểm tra tương đương ba mô hình · hồi quy Ohlson | Giá trị công ty có FCF âm năm đầu → Ruồi giấm thắng |

Trường hợp A là dịch vụ thông báo thực phẩm tươi sắp hết hạn từ cửa hàng tiện lợi, trường hợp B là startup cung cấp thông tin đầu tư tạo bản tin tự động từ công bố thông tin.

## Thư mục

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Mỗi tệp HTML **hoàn chỉnh trong một tệp**. Không dùng thư viện ngoài, chỉ tải phông chữ (Google Fonts); hình nhân vật nằm sẵn trong tệp. Có thể mở bằng cách nhấp đúp.

## Công khai bằng GitHub Pages

1. Tạo kho lưu trữ mới trên GitHub (ví dụ: `valuation_without_revenue`, Public).
2. Tải lên toàn bộ tệp trong thư mục này. Nếu dùng terminal:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. Trong kho lưu trữ, vào **Settings → Pages**, đặt Source là `Deploy from a branch`, Branch là `main` / `(root)` rồi lưu.
4. Sau 1~2 phút, mục lục sẽ mở tại `https://adminmrobo.github.io/valuation_without_revenue/`.

## Thực hành Colab

1. Mở một sổ tay mới tại [colab.research.google.com](https://colab.research.google.com).
2. Ở mục **Thực hành bằng AI tạo sinh (Colab)** của từng tập, sao chép lời nhắc, dán vào AI tạo sinh và nhận mã.
3. Đối chiếu kết quả chạy với bảng **Kết quả mong đợi** trên trang. Nếu khác, so sánh với mã tham khảo trong thư mục `colab/`.

| Thực hành | Giá trị đại diện cần kiểm tra |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308 people, 2020 revenue 243,278,840 won |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (mẫu giả lập) |

Thực hành 3 cần `statsmodels`. Colab đã cài sẵn.

## Việc còn lại

- [ ] Ảnh bìa 3 tấm (+ bìa mục lục): tạo theo chỉ dẫn trong `docs/COVER_PROMPTS_valuation_series.md`, đặt vào `assets/img/` rồi cập nhật vào vị trí `<!-- lab-cover -->` của từng trang
- [ ] Quyết định giấy phép (khi đã quyết, ghi vào README này và trường `license` trong `page-meta` của từng trang)
- [ ] Khi đã có địa chỉ công khai, ghi vào trường `url` trong `page-meta` của từng trang
- [ ] Xác nhận nguyên văn các thống kê và tài liệu được trích từ tài liệu gốc (danh sách "cần kiểm tra" ở chân mỗi tập và trong bộ thư viện)

## Độ chính xác và hướng dẫn sử dụng

- Các con số trong trường hợp là giá trị ước tính·giả định trong tài liệu bài giảng; thống kê chính thức là giá trị tại thời điểm tiêu chuẩn của tài liệu gốc (2019). Khi lập kế hoạch kinh doanh thực tế, cần tính lại bằng thống kê mới nhất.
- Hình có con dấu vàng, phân bố theo khung giờ và sự kiện trong bảng điều khiển trực tiếp, các công ty ví dụ và dữ liệu công ty hư cấu ở tập 3 đều là mô hình minh họa.
- Loạt bài này chỉ phục vụ giảng dạy, **không phải tư vấn đầu tư**. Về xử lý kế toán và phán đoán thuế, hãy kiểm tra hệ thống chuẩn mực và ngày tiêu chuẩn, rồi trao đổi với chuyên gia.

## Nguồn

- Tài liệu bài giảng "Dù không có doanh thu vẫn có thể tạo ra giá trị doanh nghiệp — Ước lượng Fermi → KPI lưu lượng → Báo cáo lãi lỗ ước tính → Gọi vốn đầu tư" Phần 1·2 (2026)
- Nguồn trích từ tài liệu gốc: thống kê dịch vụ thông tin di động của Bộ Khoa học và ICT (2019.08), thống kê dân số (2019.09), Hiệp hội Đầu tư Tài chính (2013), Sở Giao dịch Hàn Quốc (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) v.v. — trích từ bảng nghiên cứu trước trong tài liệu gốc

Có thể tải ZIP gồm bản đồ khái niệm (JSON-LD, Turtle, CSV) và tài liệu tham khảo (BibTeX, RIS, CSL-JSON) từ **bộ Bản thể học·Thư mục** ở chân mỗi trang.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 没有收入也能创造企业价值

> 研究室解说仪表盘 · 会计学（主）+ 经营学（辅） · 第3篇
> 作者 安相善（M-Robo 公司 CEO）

通过费米估算 → 流量 KPI → 预估损益表 → VC 法，构建**收入为零的公司的价值**，并借助股利折现、现金流折现、剩余收益与 Ohlson 模型，确认**企业价值由什么决定**的互动解说系列。博士、助手（Haru）、果蝇研究员、算盘宝依次讲解，每篇都包含实时仪表盘、滑块实验、对决、生成式 AI（Colab）实践与随堂测验。

**直接查看：** `https://adminmrobo.github.io/valuation_without_revenue/`
（若仓库名不同，只需更改该地址的最后一部分。）

---

## 语言

本系列提供韩文原版与6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，则自动切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 篇 | 文件 | 内容概要 | 实时仪表盘 | Colab 实践 | 对决 |
|---|---|---|---|---|---|
| 目录 | [`index.html`](index.zh.html) | 系列简介、学习指南、实践合集 | 各篇预览 | — | — |
| 第1篇 | [`01_market_kpi.html`](01_market_kpi.zh.html) | ① 费米估算（TAM·SAM·SOM） ② 流量 KPI 收入公式 | 案例A服务的一天 | 市场规模·各年收入·杠杆敏感度 | 对收入提升最大的杠杆 → 算盘宝胜 |
| 第2篇 | [`02_proforma_vc.html`](02_proforma_vc.zh.html) | ③ 预估损益表·经营杠杆 ④ VC 法（Post/Pre-money） | 36个月损益竞赛 | 损益表·盈亏平衡单价·VC 热力图 | 收入基准 106万 vs 176万 → 有条件 |
| 第3篇 | [`03_value_models.html`](03_value_models.zh.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson 模型与附加信息 | 三个水箱与股价电子屏 | 三种模型等价性验证·Ohlson 回归 | 首年自由现金流为负的公司价值 → 果蝇胜 |

案例A是即将在便利店报废前提醒销售新鲜食品的服务，案例B是基于公告自动生成报道的投资信息初创公司。

## 文件夹

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

每个 HTML 都是**单文件、自成一体**的。不依赖外部库，只加载字体（Google Fonts），角色图片也内嵌于文件中。双击即可打开。

## 通过 GitHub Pages 发布

1. 在 GitHub 上新建仓库（例如 `valuation_without_revenue`，设为 Public）。
2. 将本文件夹中的所有文件上传。若使用终端：
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. 在仓库的 **Settings → Pages** 中将 Source 设为 `Deploy from a branch`，Branch 设为 `main` / `(root)` 并保存。
4. 1~2分钟后，在 `https://adminmrobo.github.io/valuation_without_revenue/` 即可打开目录。

## Colab 实践

1. 在 [colab.research.google.com](https://colab.research.google.com) 中新建笔记本。
2. 在各篇的 **用生成式 AI（Colab）实践** 部分复制提示词，粘贴给生成式 AI 并获取代码。
3. 将运行结果与页面中的 **预期结果** 表格对照。若不一致，可与 `colab/` 文件夹中的参考代码比较。

| 实践 | 需要确认的关键数值 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人，2020年收入 243,278,840韩元 |
| 2 | 2022年营业利润298,533,962韩元，投后估值 8.85 / 1.35 / 72.69亿韩元 |
| 3 | DDM = DCF = RIM = 1,731.1，R² 0.437 → 0.749（虚拟样本） |

实践3需要 `statsmodels`。Colab 中已默认安装。

## 待办事项

- [ ] 封面插图3张（+目录封面）：按 `docs/COVER_PROMPTS_valuation_series.md` 中的指令制作后放入 `assets/img/`，并在各页面的 `<!-- lab-cover -->` 位置替换
- [ ] 确定许可协议（确定后填入本 README 及各页面 `page-meta` 的 `license`）
- [ ] 公开地址确定后，填入各页面 `page-meta` 的 `url`
- [ ] 核对引用的原始资料统计与文献原文（各篇页脚与资料包中的“待核实”清单）

## 准确性与使用说明

- 案例中的数字为讲义中的估算与假设值，官方统计为原始资料基准日（2019年）的数值。实际商业计划书应使用最新统计重新计算。
- 带有黄色印章的图片、实时仪表盘中的时段分布与事件、第3篇中的示例公司与虚拟企业数据均为示意模型。
- 本系列仅供教育用途，**不构成投资建议**。会计处理与税务判断请先确认准则体系与基准日，并咨询专业人士。

## 出处

- 讲义《没有收入也能创造企业价值——费米估算 → 流量 KPI → 预估损益表 → 投资募集》第1部、第2部（2026）
- 原始资料引用：韩国科学技术信息通信部无线通信服务统计（2019.08）、人口统计（2019.09）、韩国金融投资协会（2013）、韩国交易所（2014）
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995)、Preinreich (1938)、Lev & Zarowin (1999) 等——引自原始资料中的先行研究表

每个页面底部的 **本体·文献包** 可以以 ZIP 形式下载概念图（JSON-LD、Turtle、CSV）与参考文献（BibTeX、RIS、CSL-JSON）。

---

<a id="en"></a>

# Even with no revenue, firm value can be created

> Lab explainer dashboard · Accounting (main) + business administration (support) · Part 3
> Written by Ahn Sangsun (CEO, M-Robo Inc.)

Using Fermi estimation → traffic KPI → pro forma income statement → the VC method to build the **value of a company with zero revenue**, and using the dividend discount, discounted cash flow, residual income, and Ohlson models to check **what determines company value**, this is an interactive explainer series. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot guide the reader. Each part includes a live dashboard, slider experiments, a showdown, a generative AI (Colab) practice, and a comprehension quiz.

**Open it:** `https://adminmrobo.github.io/valuation_without_revenue/`
(If you give the repository a different name, just change the last part of this address.)

---

## Language

This series is available in the Korean original and in six translations.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: when you first open the Korean page, if your browser language is supported, it moves you to that language's version. If you open a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Translated files follow the pattern `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Structure

| Part | Files | What it covers | Live dashboard | Colab practice | Showdown |
|---|---|---|---|---|---|
| Contents | [`index.html`](index.en.html) | Series introduction, study guide, practice set | Part previews | — | — |
| Part 1 | [`01_market_kpi.html`](01_market_kpi.en.html) | ① Fermi estimation (TAM·SAM·SOM) ② traffic KPI revenue formula | A day in the life of Case A's service | Market size, annual revenue, lever sensitivity | Lever that raised revenue the most → AbaBot wins |
| Part 2 | [`02_proforma_vc.html`](02_proforma_vc.en.html) | ③ Pro forma income statement and operating leverage ④ VC method (post/pre-money) | 36-month P&L race | P&L table, break-even unit price, VC heatmap | Revenue basis 1.06 million vs 1.76 million → conditional |
| Part 3 | [`03_value_models.html`](03_value_models.en.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson model and other information | Three tanks and stock price board | Checking equivalence of the three models · Ohlson regression | Value of a company with negative first-year FCF → Fruit Fly wins |

Case A is a fresh-food alert service for convenience stores just before disposal; Case B is an investment information startup building robot journalism based on disclosures.

## Folder

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Each HTML file is **self-contained in one file**. It loads no external libraries, only a font (Google Fonts), and the character illustrations are embedded in the file. You can open it by double-clicking.

## Publishing with GitHub Pages

1. Create a new repository on GitHub (for example `valuation_without_revenue`, Public).
2. Upload all files in this folder. From a terminal:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. In the repository's **Settings → Pages**, set Source to `Deploy from a branch` and Branch to `main` / `(root)`, then save.
4. After 1–2 minutes the contents page opens at `https://adminmrobo.github.io/valuation_without_revenue/`.

## Colab practice

1. Open a new notebook at [colab.research.google.com](https://colab.research.google.com).
2. In each part's **Practice with generative AI (Colab)** section, copy the prompt, paste it into your generative AI, and get the code.
3. Match the run output to the **expected results** table on the page. If it differs, compare with the reference code in the `colab/` folder.

| Practice | Key values to check |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308 people, 2020 revenue 243,278,840 won |
| 2 | 2022年营业利润298,533,962韩元，投后估值 8.85 / 1.35 / 72.69亿韩元 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (hypothetical sample) |

Practice 3 requires `statsmodels`. It is installed by default on Colab.

## Remaining tasks

- [ ] Cover illustrations (3 images + contents cover): create them from the prompts in `docs/COVER_PROMPTS_valuation_series.md`, put them in `assets/img/`, and reflect them in each page's `<!-- lab-cover -->` placeholder
- [ ] Decide on a license (once decided, enter it in this README and in each page's `license` in `page-meta`)
- [ ] Once the public address is set, enter it in each page's `url` in `page-meta`
- [ ] Verify the original text of statistics and literature cited from the source material (the "needs checking" list in each part's footer and in the package)

## Accuracy and usage notes

- The figures for the cases are estimates and assumed values from the lecture material; the official statistics are values from the source material's baseline date (2019). For a real business plan, recalculate with the latest statistics.
- The images with a yellow stamp, the time-of-day distribution and events on the live dashboard, and the example companies and hypothetical firm data in Part 3 are illustrative models.
- This series is for education only and is **not investment advice**. For accounting treatment and tax judgments, check the reporting framework and baseline date and consult an expert.

## Sources

- Lecture material "A company can create value with no revenue — Fermi estimation → traffic KPI → pro forma income statement → fundraising" Parts 1 and 2 (2026)
- Cited source statistics: Ministry of Science and ICT wireless telecom service statistics (2019.08), population statistics (2019.09), Financial Investment Association (2013), Korea Exchange (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999), etc. — cited from the prior-research table in the source material

From the **Ontology & bibliography package** at the bottom of each page, you can download the concept map (JSON-LD, Turtle, CSV) and the references (BibTeX, RIS, CSL-JSON) as a ZIP.

---

<a id="zh"></a>

# 没有收入也能创造企业价值

> 研究室解说仪表盘 · 会计学（主）+ 经营学（辅） · 第3篇
> 作者 安相善（M-Robo 公司 CEO）

通过费米估算 → 流量 KPI → 预估损益表 → VC 法，构建**收入为零的公司的价值**，并借助股利折现、现金流折现、剩余收益与 Ohlson 模型，确认**企业价值由什么决定**的互动解说系列。博士、助手（Haru）、果蝇研究员、算盘宝依次讲解，每篇都包含实时仪表盘、滑块实验、对决、生成式 AI（Colab）实践与随堂测验。

**直接查看：** `https://adminmrobo.github.io/valuation_without_revenue/`
（若仓库名不同，只需更改该地址的最后一部分。）

---

## 语言

本系列提供韩文原版与6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，则自动切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 篇 | 文件 | 内容概要 | 实时仪表盘 | Colab 实践 | 对决 |
|---|---|---|---|---|---|
| 目录 | [`index.html`](index.zh.html) | 系列简介、学习指南、实践合集 | 各篇预览 | — | — |
| 第1篇 | [`01_market_kpi.html`](01_market_kpi.zh.html) | ① 费米估算（TAM·SAM·SOM） ② 流量 KPI 收入公式 | 案例A服务的一天 | 市场规模·各年收入·杠杆敏感度 | 对收入提升最大的杠杆 → 算盘宝胜 |
| 第2篇 | [`02_proforma_vc.html`](02_proforma_vc.zh.html) | ③ 预估损益表·经营杠杆 ④ VC 法（Post/Pre-money） | 36个月损益竞赛 | 损益表·盈亏平衡单价·VC 热力图 | 收入基准 106万 vs 176万 → 有条件 |
| 第3篇 | [`03_value_models.html`](03_value_models.zh.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson 模型与附加信息 | 三个水箱与股价电子屏 | 三种模型等价性验证·Ohlson 回归 | 首年自由现金流为负的公司价值 → 果蝇胜 |

案例A是即将在便利店报废前提醒销售新鲜食品的服务，案例B是基于公告自动生成报道的投资信息初创公司。

## 文件夹

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

每个 HTML 都是**单文件、自成一体**的。不依赖外部库，只加载字体（Google Fonts），角色图片也内嵌于文件中。双击即可打开。

## 通过 GitHub Pages 发布

1. 在 GitHub 上新建仓库（例如 `valuation_without_revenue`，设为 Public）。
2. 将本文件夹中的所有文件上传。若使用终端：
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. 在仓库的 **Settings → Pages** 中将 Source 设为 `Deploy from a branch`，Branch 设为 `main` / `(root)` 并保存。
4. 1~2分钟后，在 `https://adminmrobo.github.io/valuation_without_revenue/` 即可打开目录。

## Colab 实践

1. 在 [colab.research.google.com](https://colab.research.google.com) 中新建笔记本。
2. 在各篇的 **用生成式 AI（Colab）实践** 部分复制提示词，粘贴给生成式 AI 并获取代码。
3. 将运行结果与页面中的 **预期结果** 表格对照。若不一致，可与 `colab/` 文件夹中的参考代码比较。

| 实践 | 需要确认的关键数值 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人，2020年收入 243,278,840韩元 |
| 2 | 2022年营业利润298,533,962韩元，投后估值 8.85 / 1.35 / 72.69亿韩元 |
| 3 | DDM = DCF = RIM = 1,731.1，R² 0.437 → 0.749（虚拟样本） |

实践3需要 `statsmodels`。Colab 中已默认安装。

## 待办事项

- [ ] 封面插图3张（+目录封面）：按 `docs/COVER_PROMPTS_valuation_series.md` 中的指令制作后放入 `assets/img/`，并在各页面的 `<!-- lab-cover -->` 位置替换
- [ ] 确定许可协议（确定后填入本 README 及各页面 `page-meta` 的 `license`）
- [ ] 公开地址确定后，填入各页面 `page-meta` 的 `url`
- [ ] 核对引用的原始资料统计与文献原文（各篇页脚与资料包中的“待核实”清单）

## 准确性与使用说明

- 案例中的数字为讲义中的估算与假设值，官方统计为原始资料基准日（2019年）的数值。实际商业计划书应使用最新统计重新计算。
- 带有黄色印章的图片、实时仪表盘中的时段分布与事件、第3篇中的示例公司与虚拟企业数据均为示意模型。
- 本系列仅供教育用途，**不构成投资建议**。会计处理与税务判断请先确认准则体系与基准日，并咨询专业人士。

## 出处

- 讲义《没有收入也能创造企业价值——费米估算 → 流量 KPI → 预估损益表 → 投资募集》第1部、第2部（2026）
- 原始资料引用：韩国科学技术信息通信部无线通信服务统计（2019.08）、人口统计（2019.09）、韩国金融投资协会（2013）、韩国交易所（2014）
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995)、Preinreich (1938)、Lev & Zarowin (1999) 等——引自原始资料中的先行研究表

每个页面底部的 **本体·文献包** 可以以 ZIP 形式下载概念图（JSON-LD、Turtle、CSV）与参考文献（BibTeX、RIS、CSL-JSON）。

---

<a id="ja"></a>

# 売上がなくても企業価値は作れる

> 研究室解説ダッシュボード · 会計学(主) + 経営学(補助) · 3話
> 執筆 · アン・サンソン（(株)M-Robo 代表）

フェルミ推定 → トラフィックKPI → 見積損益計算書 → VC法で**売上ゼロの会社の価値**を作り、配当割引・現金割引・超過利益・Ohlsonモデルで**企業価値が何によって決まるか**を確かめるインタラクティブ解説シリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、各話にライブダッシュボード、スライダー実験、対決、生成AI（Colab）実習、確認クイズが入っています。

**すぐ見る:** `https://adminmrobo.github.io/valuation_without_revenue/`
（リポジトリ名を変えた場合は、このアドレスの最後の部分だけ変えてください。）

---

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 話 | ファイル | 扱う内容 | ライブダッシュボード | Colab実習 | 対決 |
|---|---|---|---|---|---|
| 目次 | [`index.html`](index.ja.html) | シリーズ紹介、学習ガイド、実習集 | 各話のプレビュー | — | — |
| 第1話 | [`01_market_kpi.html`](01_market_kpi.ja.html) | ① フェルミ推定（TAM·SAM·SOM） ② トラフィックKPI売上式 | 事例Aサービスの一日 | 市場規模・年度別売上・レバー感度 | 売上を最も大きく上げたレバー → アバボットの勝ち |
| 第2話 | [`02_proforma_vc.html`](02_proforma_vc.ja.html) | ③ 見積損益計算書・営業レバレッジ ④ VC法（Post/Pre-money） | 36ヶ月の損益レース | 損益表・損益分岐単価・VCヒートマップ | 売上基準106万 vs 176万 → 条件付き |
| 第3話 | [`03_value_models.html`](03_value_models.ja.html) | ⑤ DDM·DCF·RIM ⑥ Ohlsonモデルと付随情報 | 3つのタンクと株価電光掲示板 | 3モデルの同値確認・Ohlson回帰 | 初年度FCFが負の会社の価値 → ショウジョウバエの勝ち |

事例Aはコンビニの廃棄直前の生鮮食品通知サービス、事例Bは公示をもとにロボット記者を作る投資情報提供スタートアップです。

## フォルダ

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

各HTMLは**ファイル1つで完結**しています。外部ライブラリは使わず、フォント（Google Fonts）だけを読み込み、キャラクターの絵はファイルの中に入っています。ダブルクリックで開いても構いません。

## GitHub Pagesで公開する

1. GitHubで新しいリポジトリを作る（例: `valuation_without_revenue`、Public）。
2. このフォルダのファイルをすべてアップロードする。ターミナルなら:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. リポジトリの**Settings → Pages**で、Sourceを `Deploy from a branch`、Branchを `main` / `(root)` にして保存する。
4. 1〜2分後に `https://adminmrobo.github.io/valuation_without_revenue/` で目次が開きます。

## Colab実習

1. [colab.research.google.com](https://colab.research.google.com)で新しいノートブックを開く。
2. 各話の**生成AI（Colab）で実習する**セクションでプロンプトをコピーし、生成AIに貼り付けてコードを受け取る。
3. 実行結果をページの**期待される結果**の表と照らし合わせる。違う場合は `colab/` フォルダの参考コードと比べる。

| 実習 | 確認すべき代表値 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人、2020売上 243,278,840ウォン |
| 2 | 2022年営業利益 298,533,962ウォン、Post-money 8.85 / 1.35 / 72.69億ウォン |
| 3 | DDM = DCF = RIM = 1,731.1、R² 0.437 → 0.749（仮想標本） |

実習3には `statsmodels` が必要です。Colabには標準でインストールされています。

## 残りの作業

- [ ] 表紙の絵3枚（+目次の表紙）: `docs/COVER_PROMPTS_valuation_series.md` の指示文で作成し、`assets/img/` に入れて各ページの `<!-- lab-cover -->` の場所に反映する
- [ ] ライセンスを決める（決めたらこのREADMEと各ページの `page-meta` の `license` に記入）
- [ ] 公開アドレスが決まったら、各ページの `page-meta` の `url` に記入する
- [ ] 原資料の引用統計・文献の原文確認（各話のフッターとフッターの「要確認」リスト）

## 正確性と利用上の注意

- 事例の数字は講義資料の推定・仮定値で、公式統計は原資料の基準日（2019年）の値です。実際の事業計画には最新の統計で計算し直す必要があります。
- 黄色のスタンプが押された絵、ライブダッシュボードの時間帯分布・イベント、第3話の例示企業と仮想企業データは説明用のモデルです。
- このシリーズは教育用であり、**投資助言ではありません**。会計処理・税務判断は基準体系と基準日を確認し、専門家と相談してください。

## 出典

- 講義資料「売上がなくても企業価値は作れる — フェルミ推定 → トラフィックKPI → 見積損益計算書 → 投資誘致」第1部・第2部（2026）
- 原資料からの引用: 科学技術情報通信部 無線通信サービス統計（2019.08）、人口統計（2019.09）、金融投資協会（2013）、韓国取引所（2014）
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995)、Preinreich (1938)、Lev & Zarowin (1999) など — 原資料の先行研究表から引用

各ページ最下部の**オントロジー・書誌パッケージ**から、概念マップ（JSON-LD、Turtle、CSV）と参考文献（BibTeX、RIS、CSL-JSON）をZIPでダウンロードできます。

---

<a id="uz"></a>

# Savdosi yo'q bo'lsa ham korxona qiymati yaratilishi mumkin

> Tadqiqot xonasi sharhi boshqaruv paneli · Buxgalteriya hisobi (asosiy) + menejment (yordamchi) · 3-qism
> Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

Fermi bahosi → trafik KPI → taxminiy foyda-zarar hisoboti → VC usuli orqali **daromadi nolga teng kompaniyaning qiymatini** hisoblaymiz, dividendlarni diskontlash, pul oqimini diskontlash, ortiqcha foyda va Ohlson modellari bilan esa **kompaniya qiymati nima bilan belgilanishini** koʻrib chiqamiz. Bu interaktiv sharh seriyasini Doktor, yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot olib boradi; har bir qismda jonli boshqaruv paneli, slayderli tajribalar, bellashuv, generativ AI (Colab) amaliyoti va tekshiruv savollari bor.

**Bu yerda koʻring:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Repozitoriy nomini boshqacha qilsangiz, bu manzilning oxirgi qismini oʻzgartiring.)

---

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi

| Qism | Fayllar | Qamrab olingan mavzular | Jonli boshqaruv paneli | Colab amaliyoti | Bellashuv |
|---|---|---|---|---|---|
| Mundarija | [`index.html`](index.uz.html) | Seriya kirishi, oʻquv yoʻl xaritasi, amaliyot toʻplami | Qismlar boʻyicha koʻrib chiqish | — | — |
| 1-qism | [`01_market_kpi.html`](01_market_kpi.uz.html) | ① Fermi bahosi (TAM·SAM·SOM) ② Trafik KPI daromad formulasi | A holat xizmatining bir kuni | Bozor hajmi·yillik daromad·omil sezgirligi | Daromadni eng koʻp oshirgan omil → AbaBot gʻolib |
| 2-qism | [`02_proforma_vc.html`](02_proforma_vc.uz.html) | ③ Taxminiy foyda-zarar hisoboti·operatsion leverij ④ VC usuli (Post/Pre-money) | 36 oylik foyda-zarar poygasi | Foyda-zarar jadvali·zararsizlik narxi·VC issiqlik xaritasi | 收入基准 106万 vs 176万 → 有条件 |
| 3-qism | [`03_value_models.html`](03_value_models.uz.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson modeli va qoʻshimcha axborot | Uch idish va aksiya taxtasi | Uch modelning ekvivalentligi · Ohlson regressiyasi | Birinchi yil FCF manfiy boʻlgan kompaniya qiymati → Pashsha gʻolib |

A holat — doʻkon yopilishi arafasidagi yangi mahsulotlar haqida bildirishnoma xizmati, B holat — e'lonlarga asoslangan robot-muxbir yaratuvchi investitsiya axborot startapi.

## Papka

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Har bir HTML **bitta fayl sifatida toʻliq** ishlaydi. Tashqi kutubxonasiz, faqat shriftlar (Google Fonts) yuklanadi, personaj rasmlari faylning ichida. Ikki marta bosib ham ochish mumkin.

## GitHub Pages orqali ochiq qilish

1. GitHub da yangi repozitoriy yarating (masalan, `valuation_without_revenue`, Public).
2. Bu papkadagi barcha fayllarni yuklang. Terminal orqali:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. Repozitoriy **Settings → Pages** boʻlimida Source ni `Deploy from a branch`, Branch ni `main` / `(root)` qilib saqlang.
4. 1–2 daqiqadan keyin `https://adminmrobo.github.io/valuation_without_revenue/` da mundarija ochiladi.

## Colab amaliyoti

1. [colab.research.google.com](https://colab.research.google.com) da yangi notebook oching.
2. Har bir qismning **generativ AI (Colab) bilan amaliyot** boʻlimidagi so'rovni nusxalab, generativ AI ga qoʻying va kodni oling.
3. Ishga tushirish natijasini sahifadagi **kutilgan natija** jadvali bilan solishtiring. Farq boʻlsa, `colab/` papkasidagi yordamchi kod bilan taqqoslang.

| Amaliyot | Tekshiriladigan asosiy qiymatlar |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 kishi, 2020-yil daromadi 243 278 840 von |
| 2 | 2022年营业利润298,533,962韩元，投后估值 8.85 / 1.35 / 72.69亿韩元 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (virtual namuna) |

3-amaliyot uchun `statsmodels` kerak. Colab da u odatda oldindan oʻrnatilgan.

## Qolgan ishlar

- [ ] Muqova rasmlari (3 ta + mundarija muqovasi): `docs/COVER_PROMPTS_valuation_series.md` dagi koʻrsatmalar bilan yaratilib, `assets/img/` ga joylanadi va har bir sahifadagi `<!-- lab-cover -->` oʻrniga qoʻyiladi
- [ ] Litsenziyani belgilash (belgilangach, bu README va har bir sahifaning `page-meta` dagi `license` ga kiritiladi)
- [ ] Ochiq manzil belgilangach, har bir sahifaning `page-meta` dagi `url` ga kiritiladi
- [ ] Asl manbadan keltirilgan statistika va adabiyotlarni asl matn bilan tekshirish (har bir qismning pastki qismi va toʻplamdagi "tekshirish kerak" roʻyxati)

## Aniqlik va foydalanish boʻyicha eslatma

- Misollardagi raqamlar dars materialidagi taxmin va farazlar boʻlib, rasmiy statistika asl manbaning hisob sanasi (2019 yil) qiymatlaridir. Haqiqiy biznes-rejada eng yangi statistika bilan qayta hisoblash kerak.
- Sariq muhr bilan belgilangan rasmlar, jonli boshqaruv panelidagi vaqt taqsimoti va voqealar, 3-qismdagi namunaviy kompaniyalar va virtual kompaniya ma'lumotlari tushuntirish uchun moʻljallangan modellardir.
- Bu seriya oʻquv maqsadida tayyorlangan va **investitsiya boʻyicha maslahat emas**. Buxgalteriya hisobi va soliq masalalarida hisob standartlari tizimi va hisobot sanasini tekshiring hamda mutaxassis bilan maslahatlashing.

## Manba

- Dars materiali «Daromad boʻlmasa ham kompaniya qiymatini yaratish mumkin — Fermi bahosi → trafik KPI → taxminiy foyda-zarar hisoboti → investitsiya jalb qilish» 1-qism va 2-qism (2026)
- Asl manbadan keltirilgan: Fan-texnologiya va axborot-kommunikatsiya vazirligining simsiz aloqa xizmatlari statistikasi (2019.08), aholi statistikasi (2019.09), Moliyaviy investitsiyalar assotsiatsiyasi (2013), Koreya birjasi (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) va boshqalar — asl manbadagi adabiyotlar jadvalidan keltirilgan

Har bir sahifaning pastki qismidagi **ontologiya va bibliografiya toʻplami** orqali tushuncha xaritasi (JSON-LD, Turtle, CSV) va adabiyotlar roʻyxati (BibTeX, RIS, CSL-JSON) ni ZIP shaklida yuklab olishingiz mumkin.

---

<a id="ru"></a>

# Компания без выручки тоже может создавать стоимость

> Дашборд-пояснение лаборатории · бухгалтерский учёт (основной) + менеджмент (вспомогательный) · часть 3
> Автор: Ан Сангсун (генеральный директор M-Robo)

Это интерактивная серия пояснений, в которой через оценку Ферми → KPI трафика → прогнозный отчёт о прибылях и убытках → метод VC строится **стоимость компании с нулевой выручкой**, а через модели дисконтирования дивидендов, денежных потоков, сверхприбыли и Олсона проверяется, **что определяет стоимость компании**. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в каждой части есть живой дашборд, эксперименты с ползунками, дуэль, практика с генеративным ИИ (Colab) и квиз.

**Открыть:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Если вы назовёте репозиторий иначе, достаточно поменять последнюю часть этого адреса.)

---

## Язык

Эту серию можно открыть в корейском оригинале и в шести переводах.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Состав

| Часть | Файлы | Содержание | Живой дашборд | Практика в Colab | Дуэль |
|---|---|---|---|---|---|
| Оглавление | [`index.html`](index.ru.html) | Введение в серию, карта обучения, сборник практик | Краткий обзор частей | — | — |
| Часть 1 | [`01_market_kpi.html`](01_market_kpi.ru.html) | ① Оценка Ферми (TAM·SAM·SOM) ② Формула выручки KPI трафика | День сервиса кейса A | Рыночный объём · выручка по годам · чувствительность к рычагам | Рычаг, сильнее всего поднявший выручку → победил АбаБот |
| Часть 2 | [`02_proforma_vc.html`](02_proforma_vc.ru.html) | ③ Прогнозный отчёт о прибылях и убытках · операционный рычаг ④ Метод VC (Post/Pre-money) | Гонка прибылей и убытков за 36 месяцев | Таблица прибылей и убытков · цена безубыточности · тепловая карта VC | 收入基准 106万 vs 176万 → 有条件 |
| Часть 3 | [`03_value_models.html`](03_value_models.ru.html) | ⑤ DDM·DCF·RIM ⑥ Модель Олсона и сопутствующая информация | Три резервуара и электротабло курса акций | Проверка эквивалентности трёх моделей · регрессия Олсона | Стоимость компании с отрицательным FCF в первый год → победила дрозофила |

Кейс A — сервис уведомлений о свежих продуктах перед списанием в круглосуточном магазине, кейс B — стартап-информационный сервис, создающий роботов-журналистов на основе раскрытий.

## Папка

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Каждый HTML — **полностью самодостаточный файл**. Без внешних библиотек, подгружаются только шрифты (Google Fonts), изображения персонажей встроены в файл. Можно открыть двойным щелчком.

## Публикация через GitHub Pages

1. Создайте новый репозиторий на GitHub (например, `valuation_without_revenue`, Public).
2. Загрузите все файлы этой папки. Через терминал:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. В репозитории откройте **Settings → Pages** и сохраните: Source — `Deploy from a branch`, Branch — `main` / `(root)`.
4. Через 1–2 минуты оглавление откроется по адресу `https://adminmrobo.github.io/valuation_without_revenue/`.

## Практика в Colab

1. Откройте новый блокнот на [colab.research.google.com](https://colab.research.google.com).
2. В разделе **Практика с генеративным ИИ (Colab)** каждой части скопируйте промпт, вставьте его в генеративный ИИ и получите код.
3. Сверьте результат выполнения с таблицей **ожидаемых результатов** на странице. Если не совпадает, сравните с референсным кодом в папке `colab/`.

| Практика | Ключевые значения для проверки |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 чел., выручка 2020 — 243 278 840 вон |
| 2 | 2022年营业利润298,533,962韩元，投后估值 8.85 / 1.35 / 72.69亿韩元 |
| 3 | DDM = DCF = RIM = 1 731,1, R² 0,437 → 0,749 (условная выборка) |

Для практики 3 нужен `statsmodels`. В Colab он установлен по умолчанию.

## Оставшиеся задачи

- [ ] Обложки (3 изображения + обложка оглавления): создайте по инструкциям из `docs/COVER_PROMPTS_valuation_series.md`, поместите в `assets/img/` и подставьте вместо маркеров `<!-- lab-cover -->` на каждой странице
- [ ] Определить лицензию (после определения внести в этот README и в `license` блока `page-meta` каждой страницы)
- [ ] После определения публичного адреса внести его в `url` блока `page-meta` каждой страницы
- [ ] Проверить оригиналы статистики и литературы, приведённых в исходных материалах (список «требует проверки» в нижнем колонтитуле каждой части и в сборнике)

## Точность и порядок использования

- Цифры в кейсах — это оценки и допущения из лекционного материала, а официальная статистика соответствует базовому году исходного материала (2019). Для реального бизнес-плана их нужно пересчитать по актуальной статистике.
- Изображения с жёлтым штампом, временные распределения и события в живом дашборде, примерные компании и условные данные компаний в части 3 — это модели для пояснения.
- Эта серия предназначена для обучения и **не является инвестиционной консультацией**. По вопросам учёта и налогов сверяйтесь с системой стандартов и базовой датой и консультируйтесь со специалистом.

## Источник

- Лекционный материал «Можно создать стоимость компании без выручки — оценка Ферми → KPI трафика → прогнозный отчёт о прибылях и убытках → привлечение инвестиций», части 1 и 2 (2026)
- Статистика первоисточников: статистика беспроводных коммуникационных услуг Министерства науки и ИКТ (2019.08), демографическая статистика (2019.09), Ассоциация финансовых инвестиций (2013), Корейская биржа (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) и др. — по таблице ранних исследований в исходном материале

В разделе **Сборник онтологии и библиографии** внизу каждой страницы можно скачать ZIP с картой понятий (JSON-LD, Turtle, CSV) и списком литературы (BibTeX, RIS, CSL-JSON).

---

<a id="vi"></a>

# Dù không có doanh thu vẫn có thể tạo ra giá trị doanh nghiệp

> Bảng điều khiển giải thích phòng thí nghiệm · Kế toán học (chính) + Kinh doanh học (phụ) · Phần 3
> Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Đây là loạt giải thích tương tác, dùng ước lượng Fermi → KPI lưu lượng → báo cáo lãi lỗ ước tính → phương pháp VC để tạo ra **giá trị của công ty có doanh thu bằng 0**, rồi xác nhận **giá trị doanh nghiệp được quyết định bởi điều gì** qua chiết khấu cổ tức, chiết khấu dòng tiền, lợi nhuận vượt mức và mô hình Ohlson. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; mỗi tập có bảng điều khiển trực tiếp, thí nghiệm trượt, đối đầu, thực hành AI tạo sinh (Colab) và câu hỏi kiểm tra.

**Xem ngay:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Nếu đặt tên kho lưu trữ khác, chỉ cần đổi phần cuối của địa chỉ này.)

---

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| Tập | Tệp | Nội dung | Bảng điều khiển trực tiếp | Thực hành Colab | Đối đầu |
|---|---|---|---|---|---|
| Mục lục | [`index.html`](index.vi.html) | Giới thiệu loạt bài, bản đồ học tập, bộ thực hành | Xem trước từng tập | — | — |
| Tập 1 | [`01_market_kpi.html`](01_market_kpi.vi.html) | ① Ước lượng Fermi (TAM·SAM·SOM) ② Công thức doanh thu KPI lưu lượng | Một ngày của dịch vụ trường hợp A | Quy mô thị trường · doanh thu theo năm · độ nhạy đòn bẩy | Đòn bẩy làm doanh thu tăng mạnh nhất → AbaBot thắng |
| Tập 2 | [`02_proforma_vc.html`](02_proforma_vc.vi.html) | ③ Báo cáo lãi lỗ ước tính·đòn bẩy kinh doanh ④ Phương pháp VC (Post/Pre-money) | Cuộc đua lãi lỗ 36 tháng | Bảng lãi lỗ · đơn giá hòa vốn · bản đồ nhiệt VC | Theo doanh thu 1.06 triệu so với 1.76 triệu → có điều kiện |
| Tập 3 | [`03_value_models.html`](03_value_models.vi.html) | ⑤ DDM·DCF·RIM ⑥ Mô hình Ohlson và thông tin bổ sung | Ba bể chứa và bảng điện tử giá cổ phiếu | Kiểm tra tương đương ba mô hình · hồi quy Ohlson | Giá trị công ty có FCF âm năm đầu → Ruồi giấm thắng |

Trường hợp A là dịch vụ thông báo thực phẩm tươi sắp hết hạn từ cửa hàng tiện lợi, trường hợp B là startup cung cấp thông tin đầu tư tạo bản tin tự động từ công bố thông tin.

## Thư mục

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Mỗi tệp HTML **hoàn chỉnh trong một tệp**. Không dùng thư viện ngoài, chỉ tải phông chữ (Google Fonts); hình nhân vật nằm sẵn trong tệp. Có thể mở bằng cách nhấp đúp.

## Công khai bằng GitHub Pages

1. Tạo kho lưu trữ mới trên GitHub (ví dụ: `valuation_without_revenue`, Public).
2. Tải lên toàn bộ tệp trong thư mục này. Nếu dùng terminal:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. Trong kho lưu trữ, vào **Settings → Pages**, đặt Source là `Deploy from a branch`, Branch là `main` / `(root)` rồi lưu.
4. Sau 1~2 phút, mục lục sẽ mở tại `https://adminmrobo.github.io/valuation_without_revenue/`.

## Thực hành Colab

1. Mở một sổ tay mới tại [colab.research.google.com](https://colab.research.google.com).
2. Ở mục **Thực hành bằng AI tạo sinh (Colab)** của từng tập, sao chép lời nhắc, dán vào AI tạo sinh và nhận mã.
3. Đối chiếu kết quả chạy với bảng **Kết quả mong đợi** trên trang. Nếu khác, so sánh với mã tham khảo trong thư mục `colab/`.

| Thực hành | Giá trị đại diện cần kiểm tra |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人，2020年收入 243,278,840韩元 |
| 2 | 2022年营业利润298,533,962韩元，投后估值 8.85 / 1.35 / 72.69亿韩元 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (mẫu giả lập) |

Thực hành 3 cần `statsmodels`. Colab đã cài sẵn.

## Việc còn lại

- [ ] Ảnh bìa 3 tấm (+ bìa mục lục): tạo theo chỉ dẫn trong `docs/COVER_PROMPTS_valuation_series.md`, đặt vào `assets/img/` rồi cập nhật vào vị trí `<!-- lab-cover -->` của từng trang
- [ ] Quyết định giấy phép (khi đã quyết, ghi vào README này và trường `license` trong `page-meta` của từng trang)
- [ ] Khi đã có địa chỉ công khai, ghi vào trường `url` trong `page-meta` của từng trang
- [ ] Xác nhận nguyên văn các thống kê và tài liệu được trích từ tài liệu gốc (danh sách "cần kiểm tra" ở chân mỗi tập và trong bộ thư viện)

## Độ chính xác và hướng dẫn sử dụng

- Các con số trong trường hợp là giá trị ước tính·giả định trong tài liệu bài giảng; thống kê chính thức là giá trị tại thời điểm tiêu chuẩn của tài liệu gốc (2019). Khi lập kế hoạch kinh doanh thực tế, cần tính lại bằng thống kê mới nhất.
- Hình có con dấu vàng, phân bố theo khung giờ và sự kiện trong bảng điều khiển trực tiếp, các công ty ví dụ và dữ liệu công ty hư cấu ở tập 3 đều là mô hình minh họa.
- Loạt bài này chỉ phục vụ giảng dạy, **không phải tư vấn đầu tư**. Về xử lý kế toán và phán đoán thuế, hãy kiểm tra hệ thống chuẩn mực và ngày tiêu chuẩn, rồi trao đổi với chuyên gia.

## Nguồn

- Tài liệu bài giảng "Dù không có doanh thu vẫn có thể tạo ra giá trị doanh nghiệp — Ước lượng Fermi → KPI lưu lượng → Báo cáo lãi lỗ ước tính → Gọi vốn đầu tư" Phần 1·2 (2026)
- Nguồn trích từ tài liệu gốc: thống kê dịch vụ thông tin di động của Bộ Khoa học và ICT (2019.08), thống kê dân số (2019.09), Hiệp hội Đầu tư Tài chính (2013), Sở Giao dịch Hàn Quốc (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) v.v. — trích từ bảng nghiên cứu trước trong tài liệu gốc

Có thể tải ZIP gồm bản đồ khái niệm (JSON-LD, Turtle, CSV) và tài liệu tham khảo (BibTeX, RIS, CSL-JSON) từ **bộ Bản thể học·Thư mục** ở chân mỗi trang.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 売上がなくても企業価値は作れる

> 研究室解説ダッシュボード · 会計学(主) + 経営学(補助) · 3話
> 執筆 · アン・サンソン（(株)M-Robo 代表）

フェルミ推定 → トラフィックKPI → 見積損益計算書 → VC法で**売上ゼロの会社の価値**を作り、配当割引・現金割引・超過利益・Ohlsonモデルで**企業価値が何によって決まるか**を確かめるインタラクティブ解説シリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、各話にライブダッシュボード、スライダー実験、対決、生成AI（Colab）実習、確認クイズが入っています。

**すぐ見る:** `https://adminmrobo.github.io/valuation_without_revenue/`
（リポジトリ名を変えた場合は、このアドレスの最後の部分だけ変えてください。）

---

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 話 | ファイル | 扱う内容 | ライブダッシュボード | Colab実習 | 対決 |
|---|---|---|---|---|---|
| 目次 | [`index.html`](index.ja.html) | シリーズ紹介、学習ガイド、実習集 | 各話のプレビュー | — | — |
| 第1話 | [`01_market_kpi.html`](01_market_kpi.ja.html) | ① フェルミ推定（TAM·SAM·SOM） ② トラフィックKPI売上式 | 事例Aサービスの一日 | 市場規模・年度別売上・レバー感度 | 売上を最も大きく上げたレバー → アバボットの勝ち |
| 第2話 | [`02_proforma_vc.html`](02_proforma_vc.ja.html) | ③ 見積損益計算書・営業レバレッジ ④ VC法（Post/Pre-money） | 36ヶ月の損益レース | 損益表・損益分岐単価・VCヒートマップ | 売上基準106万 vs 176万 → 条件付き |
| 第3話 | [`03_value_models.html`](03_value_models.ja.html) | ⑤ DDM·DCF·RIM ⑥ Ohlsonモデルと付随情報 | 3つのタンクと株価電光掲示板 | 3モデルの同値確認・Ohlson回帰 | 初年度FCFが負の会社の価値 → ショウジョウバエの勝ち |

事例Aはコンビニの廃棄直前の生鮮食品通知サービス、事例Bは公示をもとにロボット記者を作る投資情報提供スタートアップです。

## フォルダ

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

各HTMLは**ファイル1つで完結**しています。外部ライブラリは使わず、フォント（Google Fonts）だけを読み込み、キャラクターの絵はファイルの中に入っています。ダブルクリックで開いても構いません。

## GitHub Pagesで公開する

1. GitHubで新しいリポジトリを作る（例: `valuation_without_revenue`、Public）。
2. このフォルダのファイルをすべてアップロードする。ターミナルなら:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. リポジトリの**Settings → Pages**で、Sourceを `Deploy from a branch`、Branchを `main` / `(root)` にして保存する。
4. 1〜2分後に `https://adminmrobo.github.io/valuation_without_revenue/` で目次が開きます。

## Colab実習

1. [colab.research.google.com](https://colab.research.google.com)で新しいノートブックを開く。
2. 各話の**生成AI（Colab）で実習する**セクションでプロンプトをコピーし、生成AIに貼り付けてコードを受け取る。
3. 実行結果をページの**期待される結果**の表と照らし合わせる。違う場合は `colab/` フォルダの参考コードと比べる。

| 実習 | 確認すべき代表値 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人、2020売上 243,278,840ウォン |
| 2 | 2022年営業利益 298,533,962ウォン、Post-money 8.85 / 1.35 / 72.69億ウォン |
| 3 | DDM = DCF = RIM = 1,731.1、R² 0.437 → 0.749（仮想標本） |

実習3には `statsmodels` が必要です。Colabには標準でインストールされています。

## 残りの作業

- [ ] 表紙の絵3枚（+目次の表紙）: `docs/COVER_PROMPTS_valuation_series.md` の指示文で作成し、`assets/img/` に入れて各ページの `<!-- lab-cover -->` の場所に反映する
- [ ] ライセンスを決める（決めたらこのREADMEと各ページの `page-meta` の `license` に記入）
- [ ] 公開アドレスが決まったら、各ページの `page-meta` の `url` に記入する
- [ ] 原資料の引用統計・文献の原文確認（各話のフッターとフッターの「要確認」リスト）

## 正確性と利用上の注意

- 事例の数字は講義資料の推定・仮定値で、公式統計は原資料の基準日（2019年）の値です。実際の事業計画には最新の統計で計算し直す必要があります。
- 黄色のスタンプが押された絵、ライブダッシュボードの時間帯分布・イベント、第3話の例示企業と仮想企業データは説明用のモデルです。
- このシリーズは教育用であり、**投資助言ではありません**。会計処理・税務判断は基準体系と基準日を確認し、専門家と相談してください。

## 出典

- 講義資料「売上がなくても企業価値は作れる — フェルミ推定 → トラフィックKPI → 見積損益計算書 → 投資誘致」第1部・第2部（2026）
- 原資料からの引用: 科学技術情報通信部 無線通信サービス統計（2019.08）、人口統計（2019.09）、金融投資協会（2013）、韓国取引所（2014）
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995)、Preinreich (1938)、Lev & Zarowin (1999) など — 原資料の先行研究表から引用

各ページ最下部の**オントロジー・書誌パッケージ**から、概念マップ（JSON-LD、Turtle、CSV）と参考文献（BibTeX、RIS、CSL-JSON）をZIPでダウンロードできます。

---

<a id="en"></a>

# Even with no revenue, firm value can be created

> Lab explainer dashboard · Accounting (main) + business administration (support) · Part 3
> Written by Ahn Sangsun (CEO, M-Robo Inc.)

Using Fermi estimation → traffic KPI → pro forma income statement → the VC method to build the **value of a company with zero revenue**, and using the dividend discount, discounted cash flow, residual income, and Ohlson models to check **what determines company value**, this is an interactive explainer series. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot guide the reader. Each part includes a live dashboard, slider experiments, a showdown, a generative AI (Colab) practice, and a comprehension quiz.

**Open it:** `https://adminmrobo.github.io/valuation_without_revenue/`
(If you give the repository a different name, just change the last part of this address.)

---

## Language

This series is available in the Korean original and in six translations.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: when you first open the Korean page, if your browser language is supported, it moves you to that language's version. If you open a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Translated files follow the pattern `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Structure

| Part | Files | What it covers | Live dashboard | Colab practice | Showdown |
|---|---|---|---|---|---|
| Contents | [`index.html`](index.en.html) | Series introduction, study guide, practice set | Part previews | — | — |
| Part 1 | [`01_market_kpi.html`](01_market_kpi.en.html) | ① Fermi estimation (TAM·SAM·SOM) ② traffic KPI revenue formula | A day in the life of Case A's service | Market size, annual revenue, lever sensitivity | Lever that raised revenue the most → AbaBot wins |
| Part 2 | [`02_proforma_vc.html`](02_proforma_vc.en.html) | ③ Pro forma income statement and operating leverage ④ VC method (post/pre-money) | 36-month P&L race | P&L table, break-even unit price, VC heatmap | Revenue basis 1.06 million vs 1.76 million → conditional |
| Part 3 | [`03_value_models.html`](03_value_models.en.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson model and other information | Three tanks and stock price board | Checking equivalence of the three models · Ohlson regression | Value of a company with negative first-year FCF → Fruit Fly wins |

Case A is a fresh-food alert service for convenience stores just before disposal; Case B is an investment information startup building robot journalism based on disclosures.

## Folder

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Each HTML file is **self-contained in one file**. It loads no external libraries, only a font (Google Fonts), and the character illustrations are embedded in the file. You can open it by double-clicking.

## Publishing with GitHub Pages

1. Create a new repository on GitHub (for example `valuation_without_revenue`, Public).
2. Upload all files in this folder. From a terminal:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. In the repository's **Settings → Pages**, set Source to `Deploy from a branch` and Branch to `main` / `(root)`, then save.
4. After 1–2 minutes the contents page opens at `https://adminmrobo.github.io/valuation_without_revenue/`.

## Colab practice

1. Open a new notebook at [colab.research.google.com](https://colab.research.google.com).
2. In each part's **Practice with generative AI (Colab)** section, copy the prompt, paste it into your generative AI, and get the code.
3. Match the run output to the **expected results** table on the page. If it differs, compare with the reference code in the `colab/` folder.

| Practice | Key values to check |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308 people, 2020 revenue 243,278,840 won |
| 2 | 2022年営業利益 298,533,962ウォン、Post-money 8.85 / 1.35 / 72.69億ウォン |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (hypothetical sample) |

Practice 3 requires `statsmodels`. It is installed by default on Colab.

## Remaining tasks

- [ ] Cover illustrations (3 images + contents cover): create them from the prompts in `docs/COVER_PROMPTS_valuation_series.md`, put them in `assets/img/`, and reflect them in each page's `<!-- lab-cover -->` placeholder
- [ ] Decide on a license (once decided, enter it in this README and in each page's `license` in `page-meta`)
- [ ] Once the public address is set, enter it in each page's `url` in `page-meta`
- [ ] Verify the original text of statistics and literature cited from the source material (the "needs checking" list in each part's footer and in the package)

## Accuracy and usage notes

- The figures for the cases are estimates and assumed values from the lecture material; the official statistics are values from the source material's baseline date (2019). For a real business plan, recalculate with the latest statistics.
- The images with a yellow stamp, the time-of-day distribution and events on the live dashboard, and the example companies and hypothetical firm data in Part 3 are illustrative models.
- This series is for education only and is **not investment advice**. For accounting treatment and tax judgments, check the reporting framework and baseline date and consult an expert.

## Sources

- Lecture material "A company can create value with no revenue — Fermi estimation → traffic KPI → pro forma income statement → fundraising" Parts 1 and 2 (2026)
- Cited source statistics: Ministry of Science and ICT wireless telecom service statistics (2019.08), population statistics (2019.09), Financial Investment Association (2013), Korea Exchange (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999), etc. — cited from the prior-research table in the source material

From the **Ontology & bibliography package** at the bottom of each page, you can download the concept map (JSON-LD, Turtle, CSV) and the references (BibTeX, RIS, CSL-JSON) as a ZIP.

---

<a id="zh"></a>

# 没有收入也能创造企业价值

> 研究室解说仪表盘 · 会计学（主）+ 经营学（辅） · 第3篇
> 作者 安相善（M-Robo 公司 CEO）

通过费米估算 → 流量 KPI → 预估损益表 → VC 法，构建**收入为零的公司的价值**，并借助股利折现、现金流折现、剩余收益与 Ohlson 模型，确认**企业价值由什么决定**的互动解说系列。博士、助手（Haru）、果蝇研究员、算盘宝依次讲解，每篇都包含实时仪表盘、滑块实验、对决、生成式 AI（Colab）实践与随堂测验。

**直接查看：** `https://adminmrobo.github.io/valuation_without_revenue/`
（若仓库名不同，只需更改该地址的最后一部分。）

---

## 语言

本系列提供韩文原版与6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，则自动切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 篇 | 文件 | 内容概要 | 实时仪表盘 | Colab 实践 | 对决 |
|---|---|---|---|---|---|
| 目录 | [`index.html`](index.zh.html) | 系列简介、学习指南、实践合集 | 各篇预览 | — | — |
| 第1篇 | [`01_market_kpi.html`](01_market_kpi.zh.html) | ① 费米估算（TAM·SAM·SOM） ② 流量 KPI 收入公式 | 案例A服务的一天 | 市场规模·各年收入·杠杆敏感度 | 对收入提升最大的杠杆 → 算盘宝胜 |
| 第2篇 | [`02_proforma_vc.html`](02_proforma_vc.zh.html) | ③ 预估损益表·经营杠杆 ④ VC 法（Post/Pre-money） | 36个月损益竞赛 | 损益表·盈亏平衡单价·VC 热力图 | 收入基准 106万 vs 176万 → 有条件 |
| 第3篇 | [`03_value_models.html`](03_value_models.zh.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson 模型与附加信息 | 三个水箱与股价电子屏 | 三种模型等价性验证·Ohlson 回归 | 首年自由现金流为负的公司价值 → 果蝇胜 |

案例A是即将在便利店报废前提醒销售新鲜食品的服务，案例B是基于公告自动生成报道的投资信息初创公司。

## 文件夹

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

每个 HTML 都是**单文件、自成一体**的。不依赖外部库，只加载字体（Google Fonts），角色图片也内嵌于文件中。双击即可打开。

## 通过 GitHub Pages 发布

1. 在 GitHub 上新建仓库（例如 `valuation_without_revenue`，设为 Public）。
2. 将本文件夹中的所有文件上传。若使用终端：
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. 在仓库的 **Settings → Pages** 中将 Source 设为 `Deploy from a branch`，Branch 设为 `main` / `(root)` 并保存。
4. 1~2分钟后，在 `https://adminmrobo.github.io/valuation_without_revenue/` 即可打开目录。

## Colab 实践

1. 在 [colab.research.google.com](https://colab.research.google.com) 中新建笔记本。
2. 在各篇的 **用生成式 AI（Colab）实践** 部分复制提示词，粘贴给生成式 AI 并获取代码。
3. 将运行结果与页面中的 **预期结果** 表格对照。若不一致，可与 `colab/` 文件夹中的参考代码比较。

| 实践 | 需要确认的关键数值 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人，2020年收入 243,278,840韩元 |
| 2 | 2022年营业利润298,533,962韩元，投后估值 8.85 / 1.35 / 72.69亿韩元 |
| 3 | DDM = DCF = RIM = 1,731.1，R² 0.437 → 0.749（虚拟样本） |

实践3需要 `statsmodels`。Colab 中已默认安装。

## 待办事项

- [ ] 封面插图3张（+目录封面）：按 `docs/COVER_PROMPTS_valuation_series.md` 中的指令制作后放入 `assets/img/`，并在各页面的 `<!-- lab-cover -->` 位置替换
- [ ] 确定许可协议（确定后填入本 README 及各页面 `page-meta` 的 `license`）
- [ ] 公开地址确定后，填入各页面 `page-meta` 的 `url`
- [ ] 核对引用的原始资料统计与文献原文（各篇页脚与资料包中的“待核实”清单）

## 准确性与使用说明

- 案例中的数字为讲义中的估算与假设值，官方统计为原始资料基准日（2019年）的数值。实际商业计划书应使用最新统计重新计算。
- 带有黄色印章的图片、实时仪表盘中的时段分布与事件、第3篇中的示例公司与虚拟企业数据均为示意模型。
- 本系列仅供教育用途，**不构成投资建议**。会计处理与税务判断请先确认准则体系与基准日，并咨询专业人士。

## 出处

- 讲义《没有收入也能创造企业价值——费米估算 → 流量 KPI → 预估损益表 → 投资募集》第1部、第2部（2026）
- 原始资料引用：韩国科学技术信息通信部无线通信服务统计（2019.08）、人口统计（2019.09）、韩国金融投资协会（2013）、韩国交易所（2014）
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995)、Preinreich (1938)、Lev & Zarowin (1999) 等——引自原始资料中的先行研究表

每个页面底部的 **本体·文献包** 可以以 ZIP 形式下载概念图（JSON-LD、Turtle、CSV）与参考文献（BibTeX、RIS、CSL-JSON）。

---

<a id="ja"></a>

# 売上がなくても企業価値は作れる

> 研究室解説ダッシュボード · 会計学(主) + 経営学(補助) · 3話
> 執筆 · アン・サンソン（(株)M-Robo 代表）

フェルミ推定 → トラフィックKPI → 見積損益計算書 → VC法で**売上ゼロの会社の価値**を作り、配当割引・現金割引・超過利益・Ohlsonモデルで**企業価値が何によって決まるか**を確かめるインタラクティブ解説シリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、各話にライブダッシュボード、スライダー実験、対決、生成AI（Colab）実習、確認クイズが入っています。

**すぐ見る:** `https://adminmrobo.github.io/valuation_without_revenue/`
（リポジトリ名を変えた場合は、このアドレスの最後の部分だけ変えてください。）

---

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 話 | ファイル | 扱う内容 | ライブダッシュボード | Colab実習 | 対決 |
|---|---|---|---|---|---|
| 目次 | [`index.html`](index.ja.html) | シリーズ紹介、学習ガイド、実習集 | 各話のプレビュー | — | — |
| 第1話 | [`01_market_kpi.html`](01_market_kpi.ja.html) | ① フェルミ推定（TAM·SAM·SOM） ② トラフィックKPI売上式 | 事例Aサービスの一日 | 市場規模・年度別売上・レバー感度 | 売上を最も大きく上げたレバー → アバボットの勝ち |
| 第2話 | [`02_proforma_vc.html`](02_proforma_vc.ja.html) | ③ 見積損益計算書・営業レバレッジ ④ VC法（Post/Pre-money） | 36ヶ月の損益レース | 損益表・損益分岐単価・VCヒートマップ | 売上基準106万 vs 176万 → 条件付き |
| 第3話 | [`03_value_models.html`](03_value_models.ja.html) | ⑤ DDM·DCF·RIM ⑥ Ohlsonモデルと付随情報 | 3つのタンクと株価電光掲示板 | 3モデルの同値確認・Ohlson回帰 | 初年度FCFが負の会社の価値 → ショウジョウバエの勝ち |

事例Aはコンビニの廃棄直前の生鮮食品通知サービス、事例Bは公示をもとにロボット記者を作る投資情報提供スタートアップです。

## フォルダ

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

各HTMLは**ファイル1つで完結**しています。外部ライブラリは使わず、フォント（Google Fonts）だけを読み込み、キャラクターの絵はファイルの中に入っています。ダブルクリックで開いても構いません。

## GitHub Pagesで公開する

1. GitHubで新しいリポジトリを作る（例: `valuation_without_revenue`、Public）。
2. このフォルダのファイルをすべてアップロードする。ターミナルなら:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. リポジトリの**Settings → Pages**で、Sourceを `Deploy from a branch`、Branchを `main` / `(root)` にして保存する。
4. 1〜2分後に `https://adminmrobo.github.io/valuation_without_revenue/` で目次が開きます。

## Colab実習

1. [colab.research.google.com](https://colab.research.google.com)で新しいノートブックを開く。
2. 各話の**生成AI（Colab）で実習する**セクションでプロンプトをコピーし、生成AIに貼り付けてコードを受け取る。
3. 実行結果をページの**期待される結果**の表と照らし合わせる。違う場合は `colab/` フォルダの参考コードと比べる。

| 実習 | 確認すべき代表値 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人、2020売上 243,278,840ウォン |
| 2 | 2022年営業利益 298,533,962ウォン、Post-money 8.85 / 1.35 / 72.69億ウォン |
| 3 | DDM = DCF = RIM = 1,731.1、R² 0.437 → 0.749（仮想標本） |

実習3には `statsmodels` が必要です。Colabには標準でインストールされています。

## 残りの作業

- [ ] 表紙の絵3枚（+目次の表紙）: `docs/COVER_PROMPTS_valuation_series.md` の指示文で作成し、`assets/img/` に入れて各ページの `<!-- lab-cover -->` の場所に反映する
- [ ] ライセンスを決める（決めたらこのREADMEと各ページの `page-meta` の `license` に記入）
- [ ] 公開アドレスが決まったら、各ページの `page-meta` の `url` に記入する
- [ ] 原資料の引用統計・文献の原文確認（各話のフッターとフッターの「要確認」リスト）

## 正確性と利用上の注意

- 事例の数字は講義資料の推定・仮定値で、公式統計は原資料の基準日（2019年）の値です。実際の事業計画には最新の統計で計算し直す必要があります。
- 黄色のスタンプが押された絵、ライブダッシュボードの時間帯分布・イベント、第3話の例示企業と仮想企業データは説明用のモデルです。
- このシリーズは教育用であり、**投資助言ではありません**。会計処理・税務判断は基準体系と基準日を確認し、専門家と相談してください。

## 出典

- 講義資料「売上がなくても企業価値は作れる — フェルミ推定 → トラフィックKPI → 見積損益計算書 → 投資誘致」第1部・第2部（2026）
- 原資料からの引用: 科学技術情報通信部 無線通信サービス統計（2019.08）、人口統計（2019.09）、金融投資協会（2013）、韓国取引所（2014）
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995)、Preinreich (1938)、Lev & Zarowin (1999) など — 原資料の先行研究表から引用

各ページ最下部の**オントロジー・書誌パッケージ**から、概念マップ（JSON-LD、Turtle、CSV）と参考文献（BibTeX、RIS、CSL-JSON）をZIPでダウンロードできます。

---

<a id="uz"></a>

# Savdosi yo'q bo'lsa ham korxona qiymati yaratilishi mumkin

> Tadqiqot xonasi sharhi boshqaruv paneli · Buxgalteriya hisobi (asosiy) + menejment (yordamchi) · 3-qism
> Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

Fermi bahosi → trafik KPI → taxminiy foyda-zarar hisoboti → VC usuli orqali **daromadi nolga teng kompaniyaning qiymatini** hisoblaymiz, dividendlarni diskontlash, pul oqimini diskontlash, ortiqcha foyda va Ohlson modellari bilan esa **kompaniya qiymati nima bilan belgilanishini** koʻrib chiqamiz. Bu interaktiv sharh seriyasini Doktor, yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot olib boradi; har bir qismda jonli boshqaruv paneli, slayderli tajribalar, bellashuv, generativ AI (Colab) amaliyoti va tekshiruv savollari bor.

**Bu yerda koʻring:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Repozitoriy nomini boshqacha qilsangiz, bu manzilning oxirgi qismini oʻzgartiring.)

---

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi

| Qism | Fayllar | Qamrab olingan mavzular | Jonli boshqaruv paneli | Colab amaliyoti | Bellashuv |
|---|---|---|---|---|---|
| Mundarija | [`index.html`](index.uz.html) | Seriya kirishi, oʻquv yoʻl xaritasi, amaliyot toʻplami | Qismlar boʻyicha koʻrib chiqish | — | — |
| 1-qism | [`01_market_kpi.html`](01_market_kpi.uz.html) | ① Fermi bahosi (TAM·SAM·SOM) ② Trafik KPI daromad formulasi | A holat xizmatining bir kuni | Bozor hajmi·yillik daromad·omil sezgirligi | Daromadni eng koʻp oshirgan omil → AbaBot gʻolib |
| 2-qism | [`02_proforma_vc.html`](02_proforma_vc.uz.html) | ③ Taxminiy foyda-zarar hisoboti·operatsion leverij ④ VC usuli (Post/Pre-money) | 36 oylik foyda-zarar poygasi | Foyda-zarar jadvali·zararsizlik narxi·VC issiqlik xaritasi | 売上基準106万 vs 176万 → 条件付き |
| 3-qism | [`03_value_models.html`](03_value_models.uz.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson modeli va qoʻshimcha axborot | Uch idish va aksiya taxtasi | Uch modelning ekvivalentligi · Ohlson regressiyasi | Birinchi yil FCF manfiy boʻlgan kompaniya qiymati → Pashsha gʻolib |

A holat — doʻkon yopilishi arafasidagi yangi mahsulotlar haqida bildirishnoma xizmati, B holat — e'lonlarga asoslangan robot-muxbir yaratuvchi investitsiya axborot startapi.

## Papka

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Har bir HTML **bitta fayl sifatida toʻliq** ishlaydi. Tashqi kutubxonasiz, faqat shriftlar (Google Fonts) yuklanadi, personaj rasmlari faylning ichida. Ikki marta bosib ham ochish mumkin.

## GitHub Pages orqali ochiq qilish

1. GitHub da yangi repozitoriy yarating (masalan, `valuation_without_revenue`, Public).
2. Bu papkadagi barcha fayllarni yuklang. Terminal orqali:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. Repozitoriy **Settings → Pages** boʻlimida Source ni `Deploy from a branch`, Branch ni `main` / `(root)` qilib saqlang.
4. 1–2 daqiqadan keyin `https://adminmrobo.github.io/valuation_without_revenue/` da mundarija ochiladi.

## Colab amaliyoti

1. [colab.research.google.com](https://colab.research.google.com) da yangi notebook oching.
2. Har bir qismning **generativ AI (Colab) bilan amaliyot** boʻlimidagi so'rovni nusxalab, generativ AI ga qoʻying va kodni oling.
3. Ishga tushirish natijasini sahifadagi **kutilgan natija** jadvali bilan solishtiring. Farq boʻlsa, `colab/` papkasidagi yordamchi kod bilan taqqoslang.

| Amaliyot | Tekshiriladigan asosiy qiymatlar |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 kishi, 2020-yil daromadi 243 278 840 von |
| 2 | 2022年営業利益 298,533,962ウォン、Post-money 8.85 / 1.35 / 72.69億ウォン |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (virtual namuna) |

3-amaliyot uchun `statsmodels` kerak. Colab da u odatda oldindan oʻrnatilgan.

## Qolgan ishlar

- [ ] Muqova rasmlari (3 ta + mundarija muqovasi): `docs/COVER_PROMPTS_valuation_series.md` dagi koʻrsatmalar bilan yaratilib, `assets/img/` ga joylanadi va har bir sahifadagi `<!-- lab-cover -->` oʻrniga qoʻyiladi
- [ ] Litsenziyani belgilash (belgilangach, bu README va har bir sahifaning `page-meta` dagi `license` ga kiritiladi)
- [ ] Ochiq manzil belgilangach, har bir sahifaning `page-meta` dagi `url` ga kiritiladi
- [ ] Asl manbadan keltirilgan statistika va adabiyotlarni asl matn bilan tekshirish (har bir qismning pastki qismi va toʻplamdagi "tekshirish kerak" roʻyxati)

## Aniqlik va foydalanish boʻyicha eslatma

- Misollardagi raqamlar dars materialidagi taxmin va farazlar boʻlib, rasmiy statistika asl manbaning hisob sanasi (2019 yil) qiymatlaridir. Haqiqiy biznes-rejada eng yangi statistika bilan qayta hisoblash kerak.
- Sariq muhr bilan belgilangan rasmlar, jonli boshqaruv panelidagi vaqt taqsimoti va voqealar, 3-qismdagi namunaviy kompaniyalar va virtual kompaniya ma'lumotlari tushuntirish uchun moʻljallangan modellardir.
- Bu seriya oʻquv maqsadida tayyorlangan va **investitsiya boʻyicha maslahat emas**. Buxgalteriya hisobi va soliq masalalarida hisob standartlari tizimi va hisobot sanasini tekshiring hamda mutaxassis bilan maslahatlashing.

## Manba

- Dars materiali «Daromad boʻlmasa ham kompaniya qiymatini yaratish mumkin — Fermi bahosi → trafik KPI → taxminiy foyda-zarar hisoboti → investitsiya jalb qilish» 1-qism va 2-qism (2026)
- Asl manbadan keltirilgan: Fan-texnologiya va axborot-kommunikatsiya vazirligining simsiz aloqa xizmatlari statistikasi (2019.08), aholi statistikasi (2019.09), Moliyaviy investitsiyalar assotsiatsiyasi (2013), Koreya birjasi (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) va boshqalar — asl manbadagi adabiyotlar jadvalidan keltirilgan

Har bir sahifaning pastki qismidagi **ontologiya va bibliografiya toʻplami** orqali tushuncha xaritasi (JSON-LD, Turtle, CSV) va adabiyotlar roʻyxati (BibTeX, RIS, CSL-JSON) ni ZIP shaklida yuklab olishingiz mumkin.

---

<a id="ru"></a>

# Компания без выручки тоже может создавать стоимость

> Дашборд-пояснение лаборатории · бухгалтерский учёт (основной) + менеджмент (вспомогательный) · часть 3
> Автор: Ан Сангсун (генеральный директор M-Robo)

Это интерактивная серия пояснений, в которой через оценку Ферми → KPI трафика → прогнозный отчёт о прибылях и убытках → метод VC строится **стоимость компании с нулевой выручкой**, а через модели дисконтирования дивидендов, денежных потоков, сверхприбыли и Олсона проверяется, **что определяет стоимость компании**. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в каждой части есть живой дашборд, эксперименты с ползунками, дуэль, практика с генеративным ИИ (Colab) и квиз.

**Открыть:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Если вы назовёте репозиторий иначе, достаточно поменять последнюю часть этого адреса.)

---

## Язык

Эту серию можно открыть в корейском оригинале и в шести переводах.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Состав

| Часть | Файлы | Содержание | Живой дашборд | Практика в Colab | Дуэль |
|---|---|---|---|---|---|
| Оглавление | [`index.html`](index.ru.html) | Введение в серию, карта обучения, сборник практик | Краткий обзор частей | — | — |
| Часть 1 | [`01_market_kpi.html`](01_market_kpi.ru.html) | ① Оценка Ферми (TAM·SAM·SOM) ② Формула выручки KPI трафика | День сервиса кейса A | Рыночный объём · выручка по годам · чувствительность к рычагам | Рычаг, сильнее всего поднявший выручку → победил АбаБот |
| Часть 2 | [`02_proforma_vc.html`](02_proforma_vc.ru.html) | ③ Прогнозный отчёт о прибылях и убытках · операционный рычаг ④ Метод VC (Post/Pre-money) | Гонка прибылей и убытков за 36 месяцев | Таблица прибылей и убытков · цена безубыточности · тепловая карта VC | 売上基準106万 vs 176万 → 条件付き |
| Часть 3 | [`03_value_models.html`](03_value_models.ru.html) | ⑤ DDM·DCF·RIM ⑥ Модель Олсона и сопутствующая информация | Три резервуара и электротабло курса акций | Проверка эквивалентности трёх моделей · регрессия Олсона | Стоимость компании с отрицательным FCF в первый год → победила дрозофила |

Кейс A — сервис уведомлений о свежих продуктах перед списанием в круглосуточном магазине, кейс B — стартап-информационный сервис, создающий роботов-журналистов на основе раскрытий.

## Папка

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Каждый HTML — **полностью самодостаточный файл**. Без внешних библиотек, подгружаются только шрифты (Google Fonts), изображения персонажей встроены в файл. Можно открыть двойным щелчком.

## Публикация через GitHub Pages

1. Создайте новый репозиторий на GitHub (например, `valuation_without_revenue`, Public).
2. Загрузите все файлы этой папки. Через терминал:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. В репозитории откройте **Settings → Pages** и сохраните: Source — `Deploy from a branch`, Branch — `main` / `(root)`.
4. Через 1–2 минуты оглавление откроется по адресу `https://adminmrobo.github.io/valuation_without_revenue/`.

## Практика в Colab

1. Откройте новый блокнот на [colab.research.google.com](https://colab.research.google.com).
2. В разделе **Практика с генеративным ИИ (Colab)** каждой части скопируйте промпт, вставьте его в генеративный ИИ и получите код.
3. Сверьте результат выполнения с таблицей **ожидаемых результатов** на странице. Если не совпадает, сравните с референсным кодом в папке `colab/`.

| Практика | Ключевые значения для проверки |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 чел., выручка 2020 — 243 278 840 вон |
| 2 | 2022年営業利益 298,533,962ウォン、Post-money 8.85 / 1.35 / 72.69億ウォン |
| 3 | DDM = DCF = RIM = 1 731,1, R² 0,437 → 0,749 (условная выборка) |

Для практики 3 нужен `statsmodels`. В Colab он установлен по умолчанию.

## Оставшиеся задачи

- [ ] Обложки (3 изображения + обложка оглавления): создайте по инструкциям из `docs/COVER_PROMPTS_valuation_series.md`, поместите в `assets/img/` и подставьте вместо маркеров `<!-- lab-cover -->` на каждой странице
- [ ] Определить лицензию (после определения внести в этот README и в `license` блока `page-meta` каждой страницы)
- [ ] После определения публичного адреса внести его в `url` блока `page-meta` каждой страницы
- [ ] Проверить оригиналы статистики и литературы, приведённых в исходных материалах (список «требует проверки» в нижнем колонтитуле каждой части и в сборнике)

## Точность и порядок использования

- Цифры в кейсах — это оценки и допущения из лекционного материала, а официальная статистика соответствует базовому году исходного материала (2019). Для реального бизнес-плана их нужно пересчитать по актуальной статистике.
- Изображения с жёлтым штампом, временные распределения и события в живом дашборде, примерные компании и условные данные компаний в части 3 — это модели для пояснения.
- Эта серия предназначена для обучения и **не является инвестиционной консультацией**. По вопросам учёта и налогов сверяйтесь с системой стандартов и базовой датой и консультируйтесь со специалистом.

## Источник

- Лекционный материал «Можно создать стоимость компании без выручки — оценка Ферми → KPI трафика → прогнозный отчёт о прибылях и убытках → привлечение инвестиций», части 1 и 2 (2026)
- Статистика первоисточников: статистика беспроводных коммуникационных услуг Министерства науки и ИКТ (2019.08), демографическая статистика (2019.09), Ассоциация финансовых инвестиций (2013), Корейская биржа (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) и др. — по таблице ранних исследований в исходном материале

В разделе **Сборник онтологии и библиографии** внизу каждой страницы можно скачать ZIP с картой понятий (JSON-LD, Turtle, CSV) и списком литературы (BibTeX, RIS, CSL-JSON).

---

<a id="vi"></a>

# Dù không có doanh thu vẫn có thể tạo ra giá trị doanh nghiệp

> Bảng điều khiển giải thích phòng thí nghiệm · Kế toán học (chính) + Kinh doanh học (phụ) · Phần 3
> Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Đây là loạt giải thích tương tác, dùng ước lượng Fermi → KPI lưu lượng → báo cáo lãi lỗ ước tính → phương pháp VC để tạo ra **giá trị của công ty có doanh thu bằng 0**, rồi xác nhận **giá trị doanh nghiệp được quyết định bởi điều gì** qua chiết khấu cổ tức, chiết khấu dòng tiền, lợi nhuận vượt mức và mô hình Ohlson. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; mỗi tập có bảng điều khiển trực tiếp, thí nghiệm trượt, đối đầu, thực hành AI tạo sinh (Colab) và câu hỏi kiểm tra.

**Xem ngay:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Nếu đặt tên kho lưu trữ khác, chỉ cần đổi phần cuối của địa chỉ này.)

---

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| Tập | Tệp | Nội dung | Bảng điều khiển trực tiếp | Thực hành Colab | Đối đầu |
|---|---|---|---|---|---|
| Mục lục | [`index.html`](index.vi.html) | Giới thiệu loạt bài, bản đồ học tập, bộ thực hành | Xem trước từng tập | — | — |
| Tập 1 | [`01_market_kpi.html`](01_market_kpi.vi.html) | ① Ước lượng Fermi (TAM·SAM·SOM) ② Công thức doanh thu KPI lưu lượng | Một ngày của dịch vụ trường hợp A | Quy mô thị trường · doanh thu theo năm · độ nhạy đòn bẩy | Đòn bẩy làm doanh thu tăng mạnh nhất → AbaBot thắng |
| Tập 2 | [`02_proforma_vc.html`](02_proforma_vc.vi.html) | ③ Báo cáo lãi lỗ ước tính·đòn bẩy kinh doanh ④ Phương pháp VC (Post/Pre-money) | Cuộc đua lãi lỗ 36 tháng | Bảng lãi lỗ · đơn giá hòa vốn · bản đồ nhiệt VC | Theo doanh thu 1.06 triệu so với 1.76 triệu → có điều kiện |
| Tập 3 | [`03_value_models.html`](03_value_models.vi.html) | ⑤ DDM·DCF·RIM ⑥ Mô hình Ohlson và thông tin bổ sung | Ba bể chứa và bảng điện tử giá cổ phiếu | Kiểm tra tương đương ba mô hình · hồi quy Ohlson | Giá trị công ty có FCF âm năm đầu → Ruồi giấm thắng |

Trường hợp A là dịch vụ thông báo thực phẩm tươi sắp hết hạn từ cửa hàng tiện lợi, trường hợp B là startup cung cấp thông tin đầu tư tạo bản tin tự động từ công bố thông tin.

## Thư mục

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Mỗi tệp HTML **hoàn chỉnh trong một tệp**. Không dùng thư viện ngoài, chỉ tải phông chữ (Google Fonts); hình nhân vật nằm sẵn trong tệp. Có thể mở bằng cách nhấp đúp.

## Công khai bằng GitHub Pages

1. Tạo kho lưu trữ mới trên GitHub (ví dụ: `valuation_without_revenue`, Public).
2. Tải lên toàn bộ tệp trong thư mục này. Nếu dùng terminal:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. Trong kho lưu trữ, vào **Settings → Pages**, đặt Source là `Deploy from a branch`, Branch là `main` / `(root)` rồi lưu.
4. Sau 1~2 phút, mục lục sẽ mở tại `https://adminmrobo.github.io/valuation_without_revenue/`.

## Thực hành Colab

1. Mở một sổ tay mới tại [colab.research.google.com](https://colab.research.google.com).
2. Ở mục **Thực hành bằng AI tạo sinh (Colab)** của từng tập, sao chép lời nhắc, dán vào AI tạo sinh và nhận mã.
3. Đối chiếu kết quả chạy với bảng **Kết quả mong đợi** trên trang. Nếu khác, so sánh với mã tham khảo trong thư mục `colab/`.

| Thực hành | Giá trị đại diện cần kiểm tra |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人、2020売上 243,278,840ウォン |
| 2 | 2022年営業利益 298,533,962ウォン、Post-money 8.85 / 1.35 / 72.69億ウォン |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (mẫu giả lập) |

Thực hành 3 cần `statsmodels`. Colab đã cài sẵn.

## Việc còn lại

- [ ] Ảnh bìa 3 tấm (+ bìa mục lục): tạo theo chỉ dẫn trong `docs/COVER_PROMPTS_valuation_series.md`, đặt vào `assets/img/` rồi cập nhật vào vị trí `<!-- lab-cover -->` của từng trang
- [ ] Quyết định giấy phép (khi đã quyết, ghi vào README này và trường `license` trong `page-meta` của từng trang)
- [ ] Khi đã có địa chỉ công khai, ghi vào trường `url` trong `page-meta` của từng trang
- [ ] Xác nhận nguyên văn các thống kê và tài liệu được trích từ tài liệu gốc (danh sách "cần kiểm tra" ở chân mỗi tập và trong bộ thư viện)

## Độ chính xác và hướng dẫn sử dụng

- Các con số trong trường hợp là giá trị ước tính·giả định trong tài liệu bài giảng; thống kê chính thức là giá trị tại thời điểm tiêu chuẩn của tài liệu gốc (2019). Khi lập kế hoạch kinh doanh thực tế, cần tính lại bằng thống kê mới nhất.
- Hình có con dấu vàng, phân bố theo khung giờ và sự kiện trong bảng điều khiển trực tiếp, các công ty ví dụ và dữ liệu công ty hư cấu ở tập 3 đều là mô hình minh họa.
- Loạt bài này chỉ phục vụ giảng dạy, **không phải tư vấn đầu tư**. Về xử lý kế toán và phán đoán thuế, hãy kiểm tra hệ thống chuẩn mực và ngày tiêu chuẩn, rồi trao đổi với chuyên gia.

## Nguồn

- Tài liệu bài giảng "Dù không có doanh thu vẫn có thể tạo ra giá trị doanh nghiệp — Ước lượng Fermi → KPI lưu lượng → Báo cáo lãi lỗ ước tính → Gọi vốn đầu tư" Phần 1·2 (2026)
- Nguồn trích từ tài liệu gốc: thống kê dịch vụ thông tin di động của Bộ Khoa học và ICT (2019.08), thống kê dân số (2019.09), Hiệp hội Đầu tư Tài chính (2013), Sở Giao dịch Hàn Quốc (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) v.v. — trích từ bảng nghiên cứu trước trong tài liệu gốc

Có thể tải ZIP gồm bản đồ khái niệm (JSON-LD, Turtle, CSV) và tài liệu tham khảo (BibTeX, RIS, CSL-JSON) từ **bộ Bản thể học·Thư mục** ở chân mỗi trang.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Savdosi yo'q bo'lsa ham korxona qiymati yaratilishi mumkin

> Tadqiqot xonasi sharhi boshqaruv paneli · Buxgalteriya hisobi (asosiy) + menejment (yordamchi) · 3-qism
> Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

Fermi bahosi → trafik KPI → taxminiy foyda-zarar hisoboti → VC usuli orqali **daromadi nolga teng kompaniyaning qiymatini** hisoblaymiz, dividendlarni diskontlash, pul oqimini diskontlash, ortiqcha foyda va Ohlson modellari bilan esa **kompaniya qiymati nima bilan belgilanishini** koʻrib chiqamiz. Bu interaktiv sharh seriyasini Doktor, yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot olib boradi; har bir qismda jonli boshqaruv paneli, slayderli tajribalar, bellashuv, generativ AI (Colab) amaliyoti va tekshiruv savollari bor.

**Bu yerda koʻring:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Repozitoriy nomini boshqacha qilsangiz, bu manzilning oxirgi qismini oʻzgartiring.)

---

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi

| Qism | Fayllar | Qamrab olingan mavzular | Jonli boshqaruv paneli | Colab amaliyoti | Bellashuv |
|---|---|---|---|---|---|
| Mundarija | [`index.html`](index.uz.html) | Seriya kirishi, oʻquv yoʻl xaritasi, amaliyot toʻplami | Qismlar boʻyicha koʻrib chiqish | — | — |
| 1-qism | [`01_market_kpi.html`](01_market_kpi.uz.html) | ① Fermi bahosi (TAM·SAM·SOM) ② Trafik KPI daromad formulasi | A holat xizmatining bir kuni | Bozor hajmi·yillik daromad·omil sezgirligi | Daromadni eng koʻp oshirgan omil → AbaBot gʻolib |
| 2-qism | [`02_proforma_vc.html`](02_proforma_vc.uz.html) | ③ Taxminiy foyda-zarar hisoboti·operatsion leverij ④ VC usuli (Post/Pre-money) | 36 oylik foyda-zarar poygasi | Foyda-zarar jadvali·zararsizlik narxi·VC issiqlik xaritasi | Daromad boʻyicha 1.06 million vs 1.76 million → shartli |
| 3-qism | [`03_value_models.html`](03_value_models.uz.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson modeli va qoʻshimcha axborot | Uch idish va aksiya taxtasi | Uch modelning ekvivalentligi · Ohlson regressiyasi | Birinchi yil FCF manfiy boʻlgan kompaniya qiymati → Pashsha gʻolib |

A holat — doʻkon yopilishi arafasidagi yangi mahsulotlar haqida bildirishnoma xizmati, B holat — e'lonlarga asoslangan robot-muxbir yaratuvchi investitsiya axborot startapi.

## Papka

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Har bir HTML **bitta fayl sifatida toʻliq** ishlaydi. Tashqi kutubxonasiz, faqat shriftlar (Google Fonts) yuklanadi, personaj rasmlari faylning ichida. Ikki marta bosib ham ochish mumkin.

## GitHub Pages orqali ochiq qilish

1. GitHub da yangi repozitoriy yarating (masalan, `valuation_without_revenue`, Public).
2. Bu papkadagi barcha fayllarni yuklang. Terminal orqali:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. Repozitoriy **Settings → Pages** boʻlimida Source ni `Deploy from a branch`, Branch ni `main` / `(root)` qilib saqlang.
4. 1–2 daqiqadan keyin `https://adminmrobo.github.io/valuation_without_revenue/` da mundarija ochiladi.

## Colab amaliyoti

1. [colab.research.google.com](https://colab.research.google.com) da yangi notebook oching.
2. Har bir qismning **generativ AI (Colab) bilan amaliyot** boʻlimidagi so'rovni nusxalab, generativ AI ga qoʻying va kodni oling.
3. Ishga tushirish natijasini sahifadagi **kutilgan natija** jadvali bilan solishtiring. Farq boʻlsa, `colab/` papkasidagi yordamchi kod bilan taqqoslang.

| Amaliyot | Tekshiriladigan asosiy qiymatlar |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 kishi, 2020-yil daromadi 243 278 840 von |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (virtual namuna) |

3-amaliyot uchun `statsmodels` kerak. Colab da u odatda oldindan oʻrnatilgan.

## Qolgan ishlar

- [ ] Muqova rasmlari (3 ta + mundarija muqovasi): `docs/COVER_PROMPTS_valuation_series.md` dagi koʻrsatmalar bilan yaratilib, `assets/img/` ga joylanadi va har bir sahifadagi `<!-- lab-cover -->` oʻrniga qoʻyiladi
- [ ] Litsenziyani belgilash (belgilangach, bu README va har bir sahifaning `page-meta` dagi `license` ga kiritiladi)
- [ ] Ochiq manzil belgilangach, har bir sahifaning `page-meta` dagi `url` ga kiritiladi
- [ ] Asl manbadan keltirilgan statistika va adabiyotlarni asl matn bilan tekshirish (har bir qismning pastki qismi va toʻplamdagi "tekshirish kerak" roʻyxati)

## Aniqlik va foydalanish boʻyicha eslatma

- Misollardagi raqamlar dars materialidagi taxmin va farazlar boʻlib, rasmiy statistika asl manbaning hisob sanasi (2019 yil) qiymatlaridir. Haqiqiy biznes-rejada eng yangi statistika bilan qayta hisoblash kerak.
- Sariq muhr bilan belgilangan rasmlar, jonli boshqaruv panelidagi vaqt taqsimoti va voqealar, 3-qismdagi namunaviy kompaniyalar va virtual kompaniya ma'lumotlari tushuntirish uchun moʻljallangan modellardir.
- Bu seriya oʻquv maqsadida tayyorlangan va **investitsiya boʻyicha maslahat emas**. Buxgalteriya hisobi va soliq masalalarida hisob standartlari tizimi va hisobot sanasini tekshiring hamda mutaxassis bilan maslahatlashing.

## Manba

- Dars materiali «Daromad boʻlmasa ham kompaniya qiymatini yaratish mumkin — Fermi bahosi → trafik KPI → taxminiy foyda-zarar hisoboti → investitsiya jalb qilish» 1-qism va 2-qism (2026)
- Asl manbadan keltirilgan: Fan-texnologiya va axborot-kommunikatsiya vazirligining simsiz aloqa xizmatlari statistikasi (2019.08), aholi statistikasi (2019.09), Moliyaviy investitsiyalar assotsiatsiyasi (2013), Koreya birjasi (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) va boshqalar — asl manbadagi adabiyotlar jadvalidan keltirilgan

Har bir sahifaning pastki qismidagi **ontologiya va bibliografiya toʻplami** orqali tushuncha xaritasi (JSON-LD, Turtle, CSV) va adabiyotlar roʻyxati (BibTeX, RIS, CSL-JSON) ni ZIP shaklida yuklab olishingiz mumkin.

---

<a id="en"></a>

# Even with no revenue, firm value can be created

> Lab explainer dashboard · Accounting (main) + business administration (support) · Part 3
> Written by Ahn Sangsun (CEO, M-Robo Inc.)

Using Fermi estimation → traffic KPI → pro forma income statement → the VC method to build the **value of a company with zero revenue**, and using the dividend discount, discounted cash flow, residual income, and Ohlson models to check **what determines company value**, this is an interactive explainer series. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot guide the reader. Each part includes a live dashboard, slider experiments, a showdown, a generative AI (Colab) practice, and a comprehension quiz.

**Open it:** `https://adminmrobo.github.io/valuation_without_revenue/`
(If you give the repository a different name, just change the last part of this address.)

---

## Language

This series is available in the Korean original and in six translations.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: when you first open the Korean page, if your browser language is supported, it moves you to that language's version. If you open a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Translated files follow the pattern `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Structure

| Part | Files | What it covers | Live dashboard | Colab practice | Showdown |
|---|---|---|---|---|---|
| Contents | [`index.html`](index.en.html) | Series introduction, study guide, practice set | Part previews | — | — |
| Part 1 | [`01_market_kpi.html`](01_market_kpi.en.html) | ① Fermi estimation (TAM·SAM·SOM) ② traffic KPI revenue formula | A day in the life of Case A's service | Market size, annual revenue, lever sensitivity | Lever that raised revenue the most → AbaBot wins |
| Part 2 | [`02_proforma_vc.html`](02_proforma_vc.en.html) | ③ Pro forma income statement and operating leverage ④ VC method (post/pre-money) | 36-month P&L race | P&L table, break-even unit price, VC heatmap | Revenue basis 1.06 million vs 1.76 million → conditional |
| Part 3 | [`03_value_models.html`](03_value_models.en.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson model and other information | Three tanks and stock price board | Checking equivalence of the three models · Ohlson regression | Value of a company with negative first-year FCF → Fruit Fly wins |

Case A is a fresh-food alert service for convenience stores just before disposal; Case B is an investment information startup building robot journalism based on disclosures.

## Folder

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Each HTML file is **self-contained in one file**. It loads no external libraries, only a font (Google Fonts), and the character illustrations are embedded in the file. You can open it by double-clicking.

## Publishing with GitHub Pages

1. Create a new repository on GitHub (for example `valuation_without_revenue`, Public).
2. Upload all files in this folder. From a terminal:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. In the repository's **Settings → Pages**, set Source to `Deploy from a branch` and Branch to `main` / `(root)`, then save.
4. After 1–2 minutes the contents page opens at `https://adminmrobo.github.io/valuation_without_revenue/`.

## Colab practice

1. Open a new notebook at [colab.research.google.com](https://colab.research.google.com).
2. In each part's **Practice with generative AI (Colab)** section, copy the prompt, paste it into your generative AI, and get the code.
3. Match the run output to the **expected results** table on the page. If it differs, compare with the reference code in the `colab/` folder.

| Practice | Key values to check |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308 people, 2020 revenue 243,278,840 won |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (hypothetical sample) |

Practice 3 requires `statsmodels`. It is installed by default on Colab.

## Remaining tasks

- [ ] Cover illustrations (3 images + contents cover): create them from the prompts in `docs/COVER_PROMPTS_valuation_series.md`, put them in `assets/img/`, and reflect them in each page's `<!-- lab-cover -->` placeholder
- [ ] Decide on a license (once decided, enter it in this README and in each page's `license` in `page-meta`)
- [ ] Once the public address is set, enter it in each page's `url` in `page-meta`
- [ ] Verify the original text of statistics and literature cited from the source material (the "needs checking" list in each part's footer and in the package)

## Accuracy and usage notes

- The figures for the cases are estimates and assumed values from the lecture material; the official statistics are values from the source material's baseline date (2019). For a real business plan, recalculate with the latest statistics.
- The images with a yellow stamp, the time-of-day distribution and events on the live dashboard, and the example companies and hypothetical firm data in Part 3 are illustrative models.
- This series is for education only and is **not investment advice**. For accounting treatment and tax judgments, check the reporting framework and baseline date and consult an expert.

## Sources

- Lecture material "A company can create value with no revenue — Fermi estimation → traffic KPI → pro forma income statement → fundraising" Parts 1 and 2 (2026)
- Cited source statistics: Ministry of Science and ICT wireless telecom service statistics (2019.08), population statistics (2019.09), Financial Investment Association (2013), Korea Exchange (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999), etc. — cited from the prior-research table in the source material

From the **Ontology & bibliography package** at the bottom of each page, you can download the concept map (JSON-LD, Turtle, CSV) and the references (BibTeX, RIS, CSL-JSON) as a ZIP.

---

<a id="zh"></a>

# 没有收入也能创造企业价值

> 研究室解说仪表盘 · 会计学（主）+ 经营学（辅） · 第3篇
> 作者 安相善（M-Robo 公司 CEO）

通过费米估算 → 流量 KPI → 预估损益表 → VC 法，构建**收入为零的公司的价值**，并借助股利折现、现金流折现、剩余收益与 Ohlson 模型，确认**企业价值由什么决定**的互动解说系列。博士、助手（Haru）、果蝇研究员、算盘宝依次讲解，每篇都包含实时仪表盘、滑块实验、对决、生成式 AI（Colab）实践与随堂测验。

**直接查看：** `https://adminmrobo.github.io/valuation_without_revenue/`
（若仓库名不同，只需更改该地址的最后一部分。）

---

## 语言

本系列提供韩文原版与6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，则自动切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 篇 | 文件 | 内容概要 | 实时仪表盘 | Colab 实践 | 对决 |
|---|---|---|---|---|---|
| 目录 | [`index.html`](index.zh.html) | 系列简介、学习指南、实践合集 | 各篇预览 | — | — |
| 第1篇 | [`01_market_kpi.html`](01_market_kpi.zh.html) | ① 费米估算（TAM·SAM·SOM） ② 流量 KPI 收入公式 | 案例A服务的一天 | 市场规模·各年收入·杠杆敏感度 | 对收入提升最大的杠杆 → 算盘宝胜 |
| 第2篇 | [`02_proforma_vc.html`](02_proforma_vc.zh.html) | ③ 预估损益表·经营杠杆 ④ VC 法（Post/Pre-money） | 36个月损益竞赛 | 损益表·盈亏平衡单价·VC 热力图 | 收入基准 106万 vs 176万 → 有条件 |
| 第3篇 | [`03_value_models.html`](03_value_models.zh.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson 模型与附加信息 | 三个水箱与股价电子屏 | 三种模型等价性验证·Ohlson 回归 | 首年自由现金流为负的公司价值 → 果蝇胜 |

案例A是即将在便利店报废前提醒销售新鲜食品的服务，案例B是基于公告自动生成报道的投资信息初创公司。

## 文件夹

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

每个 HTML 都是**单文件、自成一体**的。不依赖外部库，只加载字体（Google Fonts），角色图片也内嵌于文件中。双击即可打开。

## 通过 GitHub Pages 发布

1. 在 GitHub 上新建仓库（例如 `valuation_without_revenue`，设为 Public）。
2. 将本文件夹中的所有文件上传。若使用终端：
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. 在仓库的 **Settings → Pages** 中将 Source 设为 `Deploy from a branch`，Branch 设为 `main` / `(root)` 并保存。
4. 1~2分钟后，在 `https://adminmrobo.github.io/valuation_without_revenue/` 即可打开目录。

## Colab 实践

1. 在 [colab.research.google.com](https://colab.research.google.com) 中新建笔记本。
2. 在各篇的 **用生成式 AI（Colab）实践** 部分复制提示词，粘贴给生成式 AI 并获取代码。
3. 将运行结果与页面中的 **预期结果** 表格对照。若不一致，可与 `colab/` 文件夹中的参考代码比较。

| 实践 | 需要确认的关键数值 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人，2020年收入 243,278,840韩元 |
| 2 | 2022年营业利润298,533,962韩元，投后估值 8.85 / 1.35 / 72.69亿韩元 |
| 3 | DDM = DCF = RIM = 1,731.1，R² 0.437 → 0.749（虚拟样本） |

实践3需要 `statsmodels`。Colab 中已默认安装。

## 待办事项

- [ ] 封面插图3张（+目录封面）：按 `docs/COVER_PROMPTS_valuation_series.md` 中的指令制作后放入 `assets/img/`，并在各页面的 `<!-- lab-cover -->` 位置替换
- [ ] 确定许可协议（确定后填入本 README 及各页面 `page-meta` 的 `license`）
- [ ] 公开地址确定后，填入各页面 `page-meta` 的 `url`
- [ ] 核对引用的原始资料统计与文献原文（各篇页脚与资料包中的“待核实”清单）

## 准确性与使用说明

- 案例中的数字为讲义中的估算与假设值，官方统计为原始资料基准日（2019年）的数值。实际商业计划书应使用最新统计重新计算。
- 带有黄色印章的图片、实时仪表盘中的时段分布与事件、第3篇中的示例公司与虚拟企业数据均为示意模型。
- 本系列仅供教育用途，**不构成投资建议**。会计处理与税务判断请先确认准则体系与基准日，并咨询专业人士。

## 出处

- 讲义《没有收入也能创造企业价值——费米估算 → 流量 KPI → 预估损益表 → 投资募集》第1部、第2部（2026）
- 原始资料引用：韩国科学技术信息通信部无线通信服务统计（2019.08）、人口统计（2019.09）、韩国金融投资协会（2013）、韩国交易所（2014）
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995)、Preinreich (1938)、Lev & Zarowin (1999) 等——引自原始资料中的先行研究表

每个页面底部的 **本体·文献包** 可以以 ZIP 形式下载概念图（JSON-LD、Turtle、CSV）与参考文献（BibTeX、RIS、CSL-JSON）。

---

<a id="ja"></a>

# 売上がなくても企業価値は作れる

> 研究室解説ダッシュボード · 会計学(主) + 経営学(補助) · 3話
> 執筆 · アン・サンソン（(株)M-Robo 代表）

フェルミ推定 → トラフィックKPI → 見積損益計算書 → VC法で**売上ゼロの会社の価値**を作り、配当割引・現金割引・超過利益・Ohlsonモデルで**企業価値が何によって決まるか**を確かめるインタラクティブ解説シリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、各話にライブダッシュボード、スライダー実験、対決、生成AI（Colab）実習、確認クイズが入っています。

**すぐ見る:** `https://adminmrobo.github.io/valuation_without_revenue/`
（リポジトリ名を変えた場合は、このアドレスの最後の部分だけ変えてください。）

---

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 話 | ファイル | 扱う内容 | ライブダッシュボード | Colab実習 | 対決 |
|---|---|---|---|---|---|
| 目次 | [`index.html`](index.ja.html) | シリーズ紹介、学習ガイド、実習集 | 各話のプレビュー | — | — |
| 第1話 | [`01_market_kpi.html`](01_market_kpi.ja.html) | ① フェルミ推定（TAM·SAM·SOM） ② トラフィックKPI売上式 | 事例Aサービスの一日 | 市場規模・年度別売上・レバー感度 | 売上を最も大きく上げたレバー → アバボットの勝ち |
| 第2話 | [`02_proforma_vc.html`](02_proforma_vc.ja.html) | ③ 見積損益計算書・営業レバレッジ ④ VC法（Post/Pre-money） | 36ヶ月の損益レース | 損益表・損益分岐単価・VCヒートマップ | 売上基準106万 vs 176万 → 条件付き |
| 第3話 | [`03_value_models.html`](03_value_models.ja.html) | ⑤ DDM·DCF·RIM ⑥ Ohlsonモデルと付随情報 | 3つのタンクと株価電光掲示板 | 3モデルの同値確認・Ohlson回帰 | 初年度FCFが負の会社の価値 → ショウジョウバエの勝ち |

事例Aはコンビニの廃棄直前の生鮮食品通知サービス、事例Bは公示をもとにロボット記者を作る投資情報提供スタートアップです。

## フォルダ

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

各HTMLは**ファイル1つで完結**しています。外部ライブラリは使わず、フォント（Google Fonts）だけを読み込み、キャラクターの絵はファイルの中に入っています。ダブルクリックで開いても構いません。

## GitHub Pagesで公開する

1. GitHubで新しいリポジトリを作る（例: `valuation_without_revenue`、Public）。
2. このフォルダのファイルをすべてアップロードする。ターミナルなら:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. リポジトリの**Settings → Pages**で、Sourceを `Deploy from a branch`、Branchを `main` / `(root)` にして保存する。
4. 1〜2分後に `https://adminmrobo.github.io/valuation_without_revenue/` で目次が開きます。

## Colab実習

1. [colab.research.google.com](https://colab.research.google.com)で新しいノートブックを開く。
2. 各話の**生成AI（Colab）で実習する**セクションでプロンプトをコピーし、生成AIに貼り付けてコードを受け取る。
3. 実行結果をページの**期待される結果**の表と照らし合わせる。違う場合は `colab/` フォルダの参考コードと比べる。

| 実習 | 確認すべき代表値 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人、2020売上 243,278,840ウォン |
| 2 | 2022年営業利益 298,533,962ウォン、Post-money 8.85 / 1.35 / 72.69億ウォン |
| 3 | DDM = DCF = RIM = 1,731.1、R² 0.437 → 0.749（仮想標本） |

実習3には `statsmodels` が必要です。Colabには標準でインストールされています。

## 残りの作業

- [ ] 表紙の絵3枚（+目次の表紙）: `docs/COVER_PROMPTS_valuation_series.md` の指示文で作成し、`assets/img/` に入れて各ページの `<!-- lab-cover -->` の場所に反映する
- [ ] ライセンスを決める（決めたらこのREADMEと各ページの `page-meta` の `license` に記入）
- [ ] 公開アドレスが決まったら、各ページの `page-meta` の `url` に記入する
- [ ] 原資料の引用統計・文献の原文確認（各話のフッターとフッターの「要確認」リスト）

## 正確性と利用上の注意

- 事例の数字は講義資料の推定・仮定値で、公式統計は原資料の基準日（2019年）の値です。実際の事業計画には最新の統計で計算し直す必要があります。
- 黄色のスタンプが押された絵、ライブダッシュボードの時間帯分布・イベント、第3話の例示企業と仮想企業データは説明用のモデルです。
- このシリーズは教育用であり、**投資助言ではありません**。会計処理・税務判断は基準体系と基準日を確認し、専門家と相談してください。

## 出典

- 講義資料「売上がなくても企業価値は作れる — フェルミ推定 → トラフィックKPI → 見積損益計算書 → 投資誘致」第1部・第2部（2026）
- 原資料からの引用: 科学技術情報通信部 無線通信サービス統計（2019.08）、人口統計（2019.09）、金融投資協会（2013）、韓国取引所（2014）
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995)、Preinreich (1938)、Lev & Zarowin (1999) など — 原資料の先行研究表から引用

各ページ最下部の**オントロジー・書誌パッケージ**から、概念マップ（JSON-LD、Turtle、CSV）と参考文献（BibTeX、RIS、CSL-JSON）をZIPでダウンロードできます。

---

<a id="uz"></a>

# Savdosi yo'q bo'lsa ham korxona qiymati yaratilishi mumkin

> Tadqiqot xonasi sharhi boshqaruv paneli · Buxgalteriya hisobi (asosiy) + menejment (yordamchi) · 3-qism
> Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

Fermi bahosi → trafik KPI → taxminiy foyda-zarar hisoboti → VC usuli orqali **daromadi nolga teng kompaniyaning qiymatini** hisoblaymiz, dividendlarni diskontlash, pul oqimini diskontlash, ortiqcha foyda va Ohlson modellari bilan esa **kompaniya qiymati nima bilan belgilanishini** koʻrib chiqamiz. Bu interaktiv sharh seriyasini Doktor, yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot olib boradi; har bir qismda jonli boshqaruv paneli, slayderli tajribalar, bellashuv, generativ AI (Colab) amaliyoti va tekshiruv savollari bor.

**Bu yerda koʻring:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Repozitoriy nomini boshqacha qilsangiz, bu manzilning oxirgi qismini oʻzgartiring.)

---

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi

| Qism | Fayllar | Qamrab olingan mavzular | Jonli boshqaruv paneli | Colab amaliyoti | Bellashuv |
|---|---|---|---|---|---|
| Mundarija | [`index.html`](index.uz.html) | Seriya kirishi, oʻquv yoʻl xaritasi, amaliyot toʻplami | Qismlar boʻyicha koʻrib chiqish | — | — |
| 1-qism | [`01_market_kpi.html`](01_market_kpi.uz.html) | ① Fermi bahosi (TAM·SAM·SOM) ② Trafik KPI daromad formulasi | A holat xizmatining bir kuni | Bozor hajmi·yillik daromad·omil sezgirligi | Daromadni eng koʻp oshirgan omil → AbaBot gʻolib |
| 2-qism | [`02_proforma_vc.html`](02_proforma_vc.uz.html) | ③ Taxminiy foyda-zarar hisoboti·operatsion leverij ④ VC usuli (Post/Pre-money) | 36 oylik foyda-zarar poygasi | Foyda-zarar jadvali·zararsizlik narxi·VC issiqlik xaritasi | Daromad boʻyicha 1.06 million vs 1.76 million → shartli |
| 3-qism | [`03_value_models.html`](03_value_models.uz.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson modeli va qoʻshimcha axborot | Uch idish va aksiya taxtasi | Uch modelning ekvivalentligi · Ohlson regressiyasi | Birinchi yil FCF manfiy boʻlgan kompaniya qiymati → Pashsha gʻolib |

A holat — doʻkon yopilishi arafasidagi yangi mahsulotlar haqida bildirishnoma xizmati, B holat — e'lonlarga asoslangan robot-muxbir yaratuvchi investitsiya axborot startapi.

## Papka

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Har bir HTML **bitta fayl sifatida toʻliq** ishlaydi. Tashqi kutubxonasiz, faqat shriftlar (Google Fonts) yuklanadi, personaj rasmlari faylning ichida. Ikki marta bosib ham ochish mumkin.

## GitHub Pages orqali ochiq qilish

1. GitHub da yangi repozitoriy yarating (masalan, `valuation_without_revenue`, Public).
2. Bu papkadagi barcha fayllarni yuklang. Terminal orqali:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. Repozitoriy **Settings → Pages** boʻlimida Source ni `Deploy from a branch`, Branch ni `main` / `(root)` qilib saqlang.
4. 1–2 daqiqadan keyin `https://adminmrobo.github.io/valuation_without_revenue/` da mundarija ochiladi.

## Colab amaliyoti

1. [colab.research.google.com](https://colab.research.google.com) da yangi notebook oching.
2. Har bir qismning **generativ AI (Colab) bilan amaliyot** boʻlimidagi so'rovni nusxalab, generativ AI ga qoʻying va kodni oling.
3. Ishga tushirish natijasini sahifadagi **kutilgan natija** jadvali bilan solishtiring. Farq boʻlsa, `colab/` papkasidagi yordamchi kod bilan taqqoslang.

| Amaliyot | Tekshiriladigan asosiy qiymatlar |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 kishi, 2020-yil daromadi 243 278 840 von |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (virtual namuna) |

3-amaliyot uchun `statsmodels` kerak. Colab da u odatda oldindan oʻrnatilgan.

## Qolgan ishlar

- [ ] Muqova rasmlari (3 ta + mundarija muqovasi): `docs/COVER_PROMPTS_valuation_series.md` dagi koʻrsatmalar bilan yaratilib, `assets/img/` ga joylanadi va har bir sahifadagi `<!-- lab-cover -->` oʻrniga qoʻyiladi
- [ ] Litsenziyani belgilash (belgilangach, bu README va har bir sahifaning `page-meta` dagi `license` ga kiritiladi)
- [ ] Ochiq manzil belgilangach, har bir sahifaning `page-meta` dagi `url` ga kiritiladi
- [ ] Asl manbadan keltirilgan statistika va adabiyotlarni asl matn bilan tekshirish (har bir qismning pastki qismi va toʻplamdagi "tekshirish kerak" roʻyxati)

## Aniqlik va foydalanish boʻyicha eslatma

- Misollardagi raqamlar dars materialidagi taxmin va farazlar boʻlib, rasmiy statistika asl manbaning hisob sanasi (2019 yil) qiymatlaridir. Haqiqiy biznes-rejada eng yangi statistika bilan qayta hisoblash kerak.
- Sariq muhr bilan belgilangan rasmlar, jonli boshqaruv panelidagi vaqt taqsimoti va voqealar, 3-qismdagi namunaviy kompaniyalar va virtual kompaniya ma'lumotlari tushuntirish uchun moʻljallangan modellardir.
- Bu seriya oʻquv maqsadida tayyorlangan va **investitsiya boʻyicha maslahat emas**. Buxgalteriya hisobi va soliq masalalarida hisob standartlari tizimi va hisobot sanasini tekshiring hamda mutaxassis bilan maslahatlashing.

## Manba

- Dars materiali «Daromad boʻlmasa ham kompaniya qiymatini yaratish mumkin — Fermi bahosi → trafik KPI → taxminiy foyda-zarar hisoboti → investitsiya jalb qilish» 1-qism va 2-qism (2026)
- Asl manbadan keltirilgan: Fan-texnologiya va axborot-kommunikatsiya vazirligining simsiz aloqa xizmatlari statistikasi (2019.08), aholi statistikasi (2019.09), Moliyaviy investitsiyalar assotsiatsiyasi (2013), Koreya birjasi (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) va boshqalar — asl manbadagi adabiyotlar jadvalidan keltirilgan

Har bir sahifaning pastki qismidagi **ontologiya va bibliografiya toʻplami** orqali tushuncha xaritasi (JSON-LD, Turtle, CSV) va adabiyotlar roʻyxati (BibTeX, RIS, CSL-JSON) ni ZIP shaklida yuklab olishingiz mumkin.

---

<a id="ru"></a>

# Компания без выручки тоже может создавать стоимость

> Дашборд-пояснение лаборатории · бухгалтерский учёт (основной) + менеджмент (вспомогательный) · часть 3
> Автор: Ан Сангсун (генеральный директор M-Robo)

Это интерактивная серия пояснений, в которой через оценку Ферми → KPI трафика → прогнозный отчёт о прибылях и убытках → метод VC строится **стоимость компании с нулевой выручкой**, а через модели дисконтирования дивидендов, денежных потоков, сверхприбыли и Олсона проверяется, **что определяет стоимость компании**. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в каждой части есть живой дашборд, эксперименты с ползунками, дуэль, практика с генеративным ИИ (Colab) и квиз.

**Открыть:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Если вы назовёте репозиторий иначе, достаточно поменять последнюю часть этого адреса.)

---

## Язык

Эту серию можно открыть в корейском оригинале и в шести переводах.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Состав

| Часть | Файлы | Содержание | Живой дашборд | Практика в Colab | Дуэль |
|---|---|---|---|---|---|
| Оглавление | [`index.html`](index.ru.html) | Введение в серию, карта обучения, сборник практик | Краткий обзор частей | — | — |
| Часть 1 | [`01_market_kpi.html`](01_market_kpi.ru.html) | ① Оценка Ферми (TAM·SAM·SOM) ② Формула выручки KPI трафика | День сервиса кейса A | Рыночный объём · выручка по годам · чувствительность к рычагам | Рычаг, сильнее всего поднявший выручку → победил АбаБот |
| Часть 2 | [`02_proforma_vc.html`](02_proforma_vc.ru.html) | ③ Прогнозный отчёт о прибылях и убытках · операционный рычаг ④ Метод VC (Post/Pre-money) | Гонка прибылей и убытков за 36 месяцев | Таблица прибылей и убытков · цена безубыточности · тепловая карта VC | Daromad boʻyicha 1.06 million vs 1.76 million → shartli |
| Часть 3 | [`03_value_models.html`](03_value_models.ru.html) | ⑤ DDM·DCF·RIM ⑥ Модель Олсона и сопутствующая информация | Три резервуара и электротабло курса акций | Проверка эквивалентности трёх моделей · регрессия Олсона | Стоимость компании с отрицательным FCF в первый год → победила дрозофила |

Кейс A — сервис уведомлений о свежих продуктах перед списанием в круглосуточном магазине, кейс B — стартап-информационный сервис, создающий роботов-журналистов на основе раскрытий.

## Папка

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Каждый HTML — **полностью самодостаточный файл**. Без внешних библиотек, подгружаются только шрифты (Google Fonts), изображения персонажей встроены в файл. Можно открыть двойным щелчком.

## Публикация через GitHub Pages

1. Создайте новый репозиторий на GitHub (например, `valuation_without_revenue`, Public).
2. Загрузите все файлы этой папки. Через терминал:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. В репозитории откройте **Settings → Pages** и сохраните: Source — `Deploy from a branch`, Branch — `main` / `(root)`.
4. Через 1–2 минуты оглавление откроется по адресу `https://adminmrobo.github.io/valuation_without_revenue/`.

## Практика в Colab

1. Откройте новый блокнот на [colab.research.google.com](https://colab.research.google.com).
2. В разделе **Практика с генеративным ИИ (Colab)** каждой части скопируйте промпт, вставьте его в генеративный ИИ и получите код.
3. Сверьте результат выполнения с таблицей **ожидаемых результатов** на странице. Если не совпадает, сравните с референсным кодом в папке `colab/`.

| Практика | Ключевые значения для проверки |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 чел., выручка 2020 — 243 278 840 вон |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1 731,1, R² 0,437 → 0,749 (условная выборка) |

Для практики 3 нужен `statsmodels`. В Colab он установлен по умолчанию.

## Оставшиеся задачи

- [ ] Обложки (3 изображения + обложка оглавления): создайте по инструкциям из `docs/COVER_PROMPTS_valuation_series.md`, поместите в `assets/img/` и подставьте вместо маркеров `<!-- lab-cover -->` на каждой странице
- [ ] Определить лицензию (после определения внести в этот README и в `license` блока `page-meta` каждой страницы)
- [ ] После определения публичного адреса внести его в `url` блока `page-meta` каждой страницы
- [ ] Проверить оригиналы статистики и литературы, приведённых в исходных материалах (список «требует проверки» в нижнем колонтитуле каждой части и в сборнике)

## Точность и порядок использования

- Цифры в кейсах — это оценки и допущения из лекционного материала, а официальная статистика соответствует базовому году исходного материала (2019). Для реального бизнес-плана их нужно пересчитать по актуальной статистике.
- Изображения с жёлтым штампом, временные распределения и события в живом дашборде, примерные компании и условные данные компаний в части 3 — это модели для пояснения.
- Эта серия предназначена для обучения и **не является инвестиционной консультацией**. По вопросам учёта и налогов сверяйтесь с системой стандартов и базовой датой и консультируйтесь со специалистом.

## Источник

- Лекционный материал «Можно создать стоимость компании без выручки — оценка Ферми → KPI трафика → прогнозный отчёт о прибылях и убытках → привлечение инвестиций», части 1 и 2 (2026)
- Статистика первоисточников: статистика беспроводных коммуникационных услуг Министерства науки и ИКТ (2019.08), демографическая статистика (2019.09), Ассоциация финансовых инвестиций (2013), Корейская биржа (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) и др. — по таблице ранних исследований в исходном материале

В разделе **Сборник онтологии и библиографии** внизу каждой страницы можно скачать ZIP с картой понятий (JSON-LD, Turtle, CSV) и списком литературы (BibTeX, RIS, CSL-JSON).

---

<a id="vi"></a>

# Dù không có doanh thu vẫn có thể tạo ra giá trị doanh nghiệp

> Bảng điều khiển giải thích phòng thí nghiệm · Kế toán học (chính) + Kinh doanh học (phụ) · Phần 3
> Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Đây là loạt giải thích tương tác, dùng ước lượng Fermi → KPI lưu lượng → báo cáo lãi lỗ ước tính → phương pháp VC để tạo ra **giá trị của công ty có doanh thu bằng 0**, rồi xác nhận **giá trị doanh nghiệp được quyết định bởi điều gì** qua chiết khấu cổ tức, chiết khấu dòng tiền, lợi nhuận vượt mức và mô hình Ohlson. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; mỗi tập có bảng điều khiển trực tiếp, thí nghiệm trượt, đối đầu, thực hành AI tạo sinh (Colab) và câu hỏi kiểm tra.

**Xem ngay:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Nếu đặt tên kho lưu trữ khác, chỉ cần đổi phần cuối của địa chỉ này.)

---

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| Tập | Tệp | Nội dung | Bảng điều khiển trực tiếp | Thực hành Colab | Đối đầu |
|---|---|---|---|---|---|
| Mục lục | [`index.html`](index.vi.html) | Giới thiệu loạt bài, bản đồ học tập, bộ thực hành | Xem trước từng tập | — | — |
| Tập 1 | [`01_market_kpi.html`](01_market_kpi.vi.html) | ① Ước lượng Fermi (TAM·SAM·SOM) ② Công thức doanh thu KPI lưu lượng | Một ngày của dịch vụ trường hợp A | Quy mô thị trường · doanh thu theo năm · độ nhạy đòn bẩy | Đòn bẩy làm doanh thu tăng mạnh nhất → AbaBot thắng |
| Tập 2 | [`02_proforma_vc.html`](02_proforma_vc.vi.html) | ③ Báo cáo lãi lỗ ước tính·đòn bẩy kinh doanh ④ Phương pháp VC (Post/Pre-money) | Cuộc đua lãi lỗ 36 tháng | Bảng lãi lỗ · đơn giá hòa vốn · bản đồ nhiệt VC | Theo doanh thu 1.06 triệu so với 1.76 triệu → có điều kiện |
| Tập 3 | [`03_value_models.html`](03_value_models.vi.html) | ⑤ DDM·DCF·RIM ⑥ Mô hình Ohlson và thông tin bổ sung | Ba bể chứa và bảng điện tử giá cổ phiếu | Kiểm tra tương đương ba mô hình · hồi quy Ohlson | Giá trị công ty có FCF âm năm đầu → Ruồi giấm thắng |

Trường hợp A là dịch vụ thông báo thực phẩm tươi sắp hết hạn từ cửa hàng tiện lợi, trường hợp B là startup cung cấp thông tin đầu tư tạo bản tin tự động từ công bố thông tin.

## Thư mục

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Mỗi tệp HTML **hoàn chỉnh trong một tệp**. Không dùng thư viện ngoài, chỉ tải phông chữ (Google Fonts); hình nhân vật nằm sẵn trong tệp. Có thể mở bằng cách nhấp đúp.

## Công khai bằng GitHub Pages

1. Tạo kho lưu trữ mới trên GitHub (ví dụ: `valuation_without_revenue`, Public).
2. Tải lên toàn bộ tệp trong thư mục này. Nếu dùng terminal:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. Trong kho lưu trữ, vào **Settings → Pages**, đặt Source là `Deploy from a branch`, Branch là `main` / `(root)` rồi lưu.
4. Sau 1~2 phút, mục lục sẽ mở tại `https://adminmrobo.github.io/valuation_without_revenue/`.

## Thực hành Colab

1. Mở một sổ tay mới tại [colab.research.google.com](https://colab.research.google.com).
2. Ở mục **Thực hành bằng AI tạo sinh (Colab)** của từng tập, sao chép lời nhắc, dán vào AI tạo sinh và nhận mã.
3. Đối chiếu kết quả chạy với bảng **Kết quả mong đợi** trên trang. Nếu khác, so sánh với mã tham khảo trong thư mục `colab/`.

| Thực hành | Giá trị đại diện cần kiểm tra |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 kishi, 2020-yil daromadi 243 278 840 von |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (mẫu giả lập) |

Thực hành 3 cần `statsmodels`. Colab đã cài sẵn.

## Việc còn lại

- [ ] Ảnh bìa 3 tấm (+ bìa mục lục): tạo theo chỉ dẫn trong `docs/COVER_PROMPTS_valuation_series.md`, đặt vào `assets/img/` rồi cập nhật vào vị trí `<!-- lab-cover -->` của từng trang
- [ ] Quyết định giấy phép (khi đã quyết, ghi vào README này và trường `license` trong `page-meta` của từng trang)
- [ ] Khi đã có địa chỉ công khai, ghi vào trường `url` trong `page-meta` của từng trang
- [ ] Xác nhận nguyên văn các thống kê và tài liệu được trích từ tài liệu gốc (danh sách "cần kiểm tra" ở chân mỗi tập và trong bộ thư viện)

## Độ chính xác và hướng dẫn sử dụng

- Các con số trong trường hợp là giá trị ước tính·giả định trong tài liệu bài giảng; thống kê chính thức là giá trị tại thời điểm tiêu chuẩn của tài liệu gốc (2019). Khi lập kế hoạch kinh doanh thực tế, cần tính lại bằng thống kê mới nhất.
- Hình có con dấu vàng, phân bố theo khung giờ và sự kiện trong bảng điều khiển trực tiếp, các công ty ví dụ và dữ liệu công ty hư cấu ở tập 3 đều là mô hình minh họa.
- Loạt bài này chỉ phục vụ giảng dạy, **không phải tư vấn đầu tư**. Về xử lý kế toán và phán đoán thuế, hãy kiểm tra hệ thống chuẩn mực và ngày tiêu chuẩn, rồi trao đổi với chuyên gia.

## Nguồn

- Tài liệu bài giảng "Dù không có doanh thu vẫn có thể tạo ra giá trị doanh nghiệp — Ước lượng Fermi → KPI lưu lượng → Báo cáo lãi lỗ ước tính → Gọi vốn đầu tư" Phần 1·2 (2026)
- Nguồn trích từ tài liệu gốc: thống kê dịch vụ thông tin di động của Bộ Khoa học và ICT (2019.08), thống kê dân số (2019.09), Hiệp hội Đầu tư Tài chính (2013), Sở Giao dịch Hàn Quốc (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) v.v. — trích từ bảng nghiên cứu trước trong tài liệu gốc

Có thể tải ZIP gồm bản đồ khái niệm (JSON-LD, Turtle, CSV) và tài liệu tham khảo (BibTeX, RIS, CSL-JSON) từ **bộ Bản thể học·Thư mục** ở chân mỗi trang.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Компания без выручки тоже может создавать стоимость

> Дашборд-пояснение лаборатории · бухгалтерский учёт (основной) + менеджмент (вспомогательный) · часть 3
> Автор: Ан Сангсун (генеральный директор M-Robo)

Это интерактивная серия пояснений, в которой через оценку Ферми → KPI трафика → прогнозный отчёт о прибылях и убытках → метод VC строится **стоимость компании с нулевой выручкой**, а через модели дисконтирования дивидендов, денежных потоков, сверхприбыли и Олсона проверяется, **что определяет стоимость компании**. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в каждой части есть живой дашборд, эксперименты с ползунками, дуэль, практика с генеративным ИИ (Colab) и квиз.

**Открыть:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Если вы назовёте репозиторий иначе, достаточно поменять последнюю часть этого адреса.)

---

## Язык

Эту серию можно открыть в корейском оригинале и в шести переводах.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Состав

| Часть | Файлы | Содержание | Живой дашборд | Практика в Colab | Дуэль |
|---|---|---|---|---|---|
| Оглавление | [`index.html`](index.ru.html) | Введение в серию, карта обучения, сборник практик | Краткий обзор частей | — | — |
| Часть 1 | [`01_market_kpi.html`](01_market_kpi.ru.html) | ① Оценка Ферми (TAM·SAM·SOM) ② Формула выручки KPI трафика | День сервиса кейса A | Рыночный объём · выручка по годам · чувствительность к рычагам | Рычаг, сильнее всего поднявший выручку → победил АбаБот |
| Часть 2 | [`02_proforma_vc.html`](02_proforma_vc.ru.html) | ③ Прогнозный отчёт о прибылях и убытках · операционный рычаг ④ Метод VC (Post/Pre-money) | Гонка прибылей и убытков за 36 месяцев | Таблица прибылей и убытков · цена безубыточности · тепловая карта VC | 매출 기준 106만 vs 176만 → 조건부 |
| Часть 3 | [`03_value_models.html`](03_value_models.ru.html) | ⑤ DDM·DCF·RIM ⑥ Модель Олсона и сопутствующая информация | Три резервуара и электротабло курса акций | Проверка эквивалентности трёх моделей · регрессия Олсона | Стоимость компании с отрицательным FCF в первый год → победила дрозофила |

Кейс A — сервис уведомлений о свежих продуктах перед списанием в круглосуточном магазине, кейс B — стартап-информационный сервис, создающий роботов-журналистов на основе раскрытий.

## Папка

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Каждый HTML — **полностью самодостаточный файл**. Без внешних библиотек, подгружаются только шрифты (Google Fonts), изображения персонажей встроены в файл. Можно открыть двойным щелчком.

## Публикация через GitHub Pages

1. Создайте новый репозиторий на GitHub (например, `valuation_without_revenue`, Public).
2. Загрузите все файлы этой папки. Через терминал:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. В репозитории откройте **Settings → Pages** и сохраните: Source — `Deploy from a branch`, Branch — `main` / `(root)`.
4. Через 1–2 минуты оглавление откроется по адресу `https://adminmrobo.github.io/valuation_without_revenue/`.

## Практика в Colab

1. Откройте новый блокнот на [colab.research.google.com](https://colab.research.google.com).
2. В разделе **Практика с генеративным ИИ (Colab)** каждой части скопируйте промпт, вставьте его в генеративный ИИ и получите код.
3. Сверьте результат выполнения с таблицей **ожидаемых результатов** на странице. Если не совпадает, сравните с референсным кодом в папке `colab/`.

| Практика | Ключевые значения для проверки |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 чел., выручка 2020 — 243 278 840 вон |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1 731,1, R² 0,437 → 0,749 (условная выборка) |

Для практики 3 нужен `statsmodels`. В Colab он установлен по умолчанию.

## Оставшиеся задачи

- [ ] Обложки (3 изображения + обложка оглавления): создайте по инструкциям из `docs/COVER_PROMPTS_valuation_series.md`, поместите в `assets/img/` и подставьте вместо маркеров `<!-- lab-cover -->` на каждой странице
- [ ] Определить лицензию (после определения внести в этот README и в `license` блока `page-meta` каждой страницы)
- [ ] После определения публичного адреса внести его в `url` блока `page-meta` каждой страницы
- [ ] Проверить оригиналы статистики и литературы, приведённых в исходных материалах (список «требует проверки» в нижнем колонтитуле каждой части и в сборнике)

## Точность и порядок использования

- Цифры в кейсах — это оценки и допущения из лекционного материала, а официальная статистика соответствует базовому году исходного материала (2019). Для реального бизнес-плана их нужно пересчитать по актуальной статистике.
- Изображения с жёлтым штампом, временные распределения и события в живом дашборде, примерные компании и условные данные компаний в части 3 — это модели для пояснения.
- Эта серия предназначена для обучения и **не является инвестиционной консультацией**. По вопросам учёта и налогов сверяйтесь с системой стандартов и базовой датой и консультируйтесь со специалистом.

## Источник

- Лекционный материал «Можно создать стоимость компании без выручки — оценка Ферми → KPI трафика → прогнозный отчёт о прибылях и убытках → привлечение инвестиций», части 1 и 2 (2026)
- Статистика первоисточников: статистика беспроводных коммуникационных услуг Министерства науки и ИКТ (2019.08), демографическая статистика (2019.09), Ассоциация финансовых инвестиций (2013), Корейская биржа (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) и др. — по таблице ранних исследований в исходном материале

В разделе **Сборник онтологии и библиографии** внизу каждой страницы можно скачать ZIP с картой понятий (JSON-LD, Turtle, CSV) и списком литературы (BibTeX, RIS, CSL-JSON).

---

<a id="en"></a>

# Even with no revenue, firm value can be created

> Lab explainer dashboard · Accounting (main) + business administration (support) · Part 3
> Written by Ahn Sangsun (CEO, M-Robo Inc.)

Using Fermi estimation → traffic KPI → pro forma income statement → the VC method to build the **value of a company with zero revenue**, and using the dividend discount, discounted cash flow, residual income, and Ohlson models to check **what determines company value**, this is an interactive explainer series. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot guide the reader. Each part includes a live dashboard, slider experiments, a showdown, a generative AI (Colab) practice, and a comprehension quiz.

**Open it:** `https://adminmrobo.github.io/valuation_without_revenue/`
(If you give the repository a different name, just change the last part of this address.)

---

## Language

This series is available in the Korean original and in six translations.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: when you first open the Korean page, if your browser language is supported, it moves you to that language's version. If you open a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Translated files follow the pattern `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Structure

| Part | Files | What it covers | Live dashboard | Colab practice | Showdown |
|---|---|---|---|---|---|
| Contents | [`index.html`](index.en.html) | Series introduction, study guide, practice set | Part previews | — | — |
| Part 1 | [`01_market_kpi.html`](01_market_kpi.en.html) | ① Fermi estimation (TAM·SAM·SOM) ② traffic KPI revenue formula | A day in the life of Case A's service | Market size, annual revenue, lever sensitivity | Lever that raised revenue the most → AbaBot wins |
| Part 2 | [`02_proforma_vc.html`](02_proforma_vc.en.html) | ③ Pro forma income statement and operating leverage ④ VC method (post/pre-money) | 36-month P&L race | P&L table, break-even unit price, VC heatmap | Revenue basis 1.06 million vs 1.76 million → conditional |
| Part 3 | [`03_value_models.html`](03_value_models.en.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson model and other information | Three tanks and stock price board | Checking equivalence of the three models · Ohlson regression | Value of a company with negative first-year FCF → Fruit Fly wins |

Case A is a fresh-food alert service for convenience stores just before disposal; Case B is an investment information startup building robot journalism based on disclosures.

## Folder

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Each HTML file is **self-contained in one file**. It loads no external libraries, only a font (Google Fonts), and the character illustrations are embedded in the file. You can open it by double-clicking.

## Publishing with GitHub Pages

1. Create a new repository on GitHub (for example `valuation_without_revenue`, Public).
2. Upload all files in this folder. From a terminal:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. In the repository's **Settings → Pages**, set Source to `Deploy from a branch` and Branch to `main` / `(root)`, then save.
4. After 1–2 minutes the contents page opens at `https://adminmrobo.github.io/valuation_without_revenue/`.

## Colab practice

1. Open a new notebook at [colab.research.google.com](https://colab.research.google.com).
2. In each part's **Practice with generative AI (Colab)** section, copy the prompt, paste it into your generative AI, and get the code.
3. Match the run output to the **expected results** table on the page. If it differs, compare with the reference code in the `colab/` folder.

| Practice | Key values to check |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308 people, 2020 revenue 243,278,840 won |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (hypothetical sample) |

Practice 3 requires `statsmodels`. It is installed by default on Colab.

## Remaining tasks

- [ ] Cover illustrations (3 images + contents cover): create them from the prompts in `docs/COVER_PROMPTS_valuation_series.md`, put them in `assets/img/`, and reflect them in each page's `<!-- lab-cover -->` placeholder
- [ ] Decide on a license (once decided, enter it in this README and in each page's `license` in `page-meta`)
- [ ] Once the public address is set, enter it in each page's `url` in `page-meta`
- [ ] Verify the original text of statistics and literature cited from the source material (the "needs checking" list in each part's footer and in the package)

## Accuracy and usage notes

- The figures for the cases are estimates and assumed values from the lecture material; the official statistics are values from the source material's baseline date (2019). For a real business plan, recalculate with the latest statistics.
- The images with a yellow stamp, the time-of-day distribution and events on the live dashboard, and the example companies and hypothetical firm data in Part 3 are illustrative models.
- This series is for education only and is **not investment advice**. For accounting treatment and tax judgments, check the reporting framework and baseline date and consult an expert.

## Sources

- Lecture material "A company can create value with no revenue — Fermi estimation → traffic KPI → pro forma income statement → fundraising" Parts 1 and 2 (2026)
- Cited source statistics: Ministry of Science and ICT wireless telecom service statistics (2019.08), population statistics (2019.09), Financial Investment Association (2013), Korea Exchange (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999), etc. — cited from the prior-research table in the source material

From the **Ontology & bibliography package** at the bottom of each page, you can download the concept map (JSON-LD, Turtle, CSV) and the references (BibTeX, RIS, CSL-JSON) as a ZIP.

---

<a id="zh"></a>

# 没有收入也能创造企业价值

> 研究室解说仪表盘 · 会计学（主）+ 经营学（辅） · 第3篇
> 作者 安相善（M-Robo 公司 CEO）

通过费米估算 → 流量 KPI → 预估损益表 → VC 法，构建**收入为零的公司的价值**，并借助股利折现、现金流折现、剩余收益与 Ohlson 模型，确认**企业价值由什么决定**的互动解说系列。博士、助手（Haru）、果蝇研究员、算盘宝依次讲解，每篇都包含实时仪表盘、滑块实验、对决、生成式 AI（Colab）实践与随堂测验。

**直接查看：** `https://adminmrobo.github.io/valuation_without_revenue/`
（若仓库名不同，只需更改该地址的最后一部分。）

---

## 语言

本系列提供韩文原版与6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，则自动切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 篇 | 文件 | 内容概要 | 实时仪表盘 | Colab 实践 | 对决 |
|---|---|---|---|---|---|
| 目录 | [`index.html`](index.zh.html) | 系列简介、学习指南、实践合集 | 各篇预览 | — | — |
| 第1篇 | [`01_market_kpi.html`](01_market_kpi.zh.html) | ① 费米估算（TAM·SAM·SOM） ② 流量 KPI 收入公式 | 案例A服务的一天 | 市场规模·各年收入·杠杆敏感度 | 对收入提升最大的杠杆 → 算盘宝胜 |
| 第2篇 | [`02_proforma_vc.html`](02_proforma_vc.zh.html) | ③ 预估损益表·经营杠杆 ④ VC 法（Post/Pre-money） | 36个月损益竞赛 | 损益表·盈亏平衡单价·VC 热力图 | 收入基准 106万 vs 176万 → 有条件 |
| 第3篇 | [`03_value_models.html`](03_value_models.zh.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson 模型与附加信息 | 三个水箱与股价电子屏 | 三种模型等价性验证·Ohlson 回归 | 首年自由现金流为负的公司价值 → 果蝇胜 |

案例A是即将在便利店报废前提醒销售新鲜食品的服务，案例B是基于公告自动生成报道的投资信息初创公司。

## 文件夹

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

每个 HTML 都是**单文件、自成一体**的。不依赖外部库，只加载字体（Google Fonts），角色图片也内嵌于文件中。双击即可打开。

## 通过 GitHub Pages 发布

1. 在 GitHub 上新建仓库（例如 `valuation_without_revenue`，设为 Public）。
2. 将本文件夹中的所有文件上传。若使用终端：
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. 在仓库的 **Settings → Pages** 中将 Source 设为 `Deploy from a branch`，Branch 设为 `main` / `(root)` 并保存。
4. 1~2分钟后，在 `https://adminmrobo.github.io/valuation_without_revenue/` 即可打开目录。

## Colab 实践

1. 在 [colab.research.google.com](https://colab.research.google.com) 中新建笔记本。
2. 在各篇的 **用生成式 AI（Colab）实践** 部分复制提示词，粘贴给生成式 AI 并获取代码。
3. 将运行结果与页面中的 **预期结果** 表格对照。若不一致，可与 `colab/` 文件夹中的参考代码比较。

| 实践 | 需要确认的关键数值 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人，2020年收入 243,278,840韩元 |
| 2 | 2022年营业利润298,533,962韩元，投后估值 8.85 / 1.35 / 72.69亿韩元 |
| 3 | DDM = DCF = RIM = 1,731.1，R² 0.437 → 0.749（虚拟样本） |

实践3需要 `statsmodels`。Colab 中已默认安装。

## 待办事项

- [ ] 封面插图3张（+目录封面）：按 `docs/COVER_PROMPTS_valuation_series.md` 中的指令制作后放入 `assets/img/`，并在各页面的 `<!-- lab-cover -->` 位置替换
- [ ] 确定许可协议（确定后填入本 README 及各页面 `page-meta` 的 `license`）
- [ ] 公开地址确定后，填入各页面 `page-meta` 的 `url`
- [ ] 核对引用的原始资料统计与文献原文（各篇页脚与资料包中的“待核实”清单）

## 准确性与使用说明

- 案例中的数字为讲义中的估算与假设值，官方统计为原始资料基准日（2019年）的数值。实际商业计划书应使用最新统计重新计算。
- 带有黄色印章的图片、实时仪表盘中的时段分布与事件、第3篇中的示例公司与虚拟企业数据均为示意模型。
- 本系列仅供教育用途，**不构成投资建议**。会计处理与税务判断请先确认准则体系与基准日，并咨询专业人士。

## 出处

- 讲义《没有收入也能创造企业价值——费米估算 → 流量 KPI → 预估损益表 → 投资募集》第1部、第2部（2026）
- 原始资料引用：韩国科学技术信息通信部无线通信服务统计（2019.08）、人口统计（2019.09）、韩国金融投资协会（2013）、韩国交易所（2014）
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995)、Preinreich (1938)、Lev & Zarowin (1999) 等——引自原始资料中的先行研究表

每个页面底部的 **本体·文献包** 可以以 ZIP 形式下载概念图（JSON-LD、Turtle、CSV）与参考文献（BibTeX、RIS、CSL-JSON）。

---

<a id="ja"></a>

# 売上がなくても企業価値は作れる

> 研究室解説ダッシュボード · 会計学(主) + 経営学(補助) · 3話
> 執筆 · アン・サンソン（(株)M-Robo 代表）

フェルミ推定 → トラフィックKPI → 見積損益計算書 → VC法で**売上ゼロの会社の価値**を作り、配当割引・現金割引・超過利益・Ohlsonモデルで**企業価値が何によって決まるか**を確かめるインタラクティブ解説シリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、各話にライブダッシュボード、スライダー実験、対決、生成AI（Colab）実習、確認クイズが入っています。

**すぐ見る:** `https://adminmrobo.github.io/valuation_without_revenue/`
（リポジトリ名を変えた場合は、このアドレスの最後の部分だけ変えてください。）

---

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 話 | ファイル | 扱う内容 | ライブダッシュボード | Colab実習 | 対決 |
|---|---|---|---|---|---|
| 目次 | [`index.html`](index.ja.html) | シリーズ紹介、学習ガイド、実習集 | 各話のプレビュー | — | — |
| 第1話 | [`01_market_kpi.html`](01_market_kpi.ja.html) | ① フェルミ推定（TAM·SAM·SOM） ② トラフィックKPI売上式 | 事例Aサービスの一日 | 市場規模・年度別売上・レバー感度 | 売上を最も大きく上げたレバー → アバボットの勝ち |
| 第2話 | [`02_proforma_vc.html`](02_proforma_vc.ja.html) | ③ 見積損益計算書・営業レバレッジ ④ VC法（Post/Pre-money） | 36ヶ月の損益レース | 損益表・損益分岐単価・VCヒートマップ | 売上基準106万 vs 176万 → 条件付き |
| 第3話 | [`03_value_models.html`](03_value_models.ja.html) | ⑤ DDM·DCF·RIM ⑥ Ohlsonモデルと付随情報 | 3つのタンクと株価電光掲示板 | 3モデルの同値確認・Ohlson回帰 | 初年度FCFが負の会社の価値 → ショウジョウバエの勝ち |

事例Aはコンビニの廃棄直前の生鮮食品通知サービス、事例Bは公示をもとにロボット記者を作る投資情報提供スタートアップです。

## フォルダ

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

各HTMLは**ファイル1つで完結**しています。外部ライブラリは使わず、フォント（Google Fonts）だけを読み込み、キャラクターの絵はファイルの中に入っています。ダブルクリックで開いても構いません。

## GitHub Pagesで公開する

1. GitHubで新しいリポジトリを作る（例: `valuation_without_revenue`、Public）。
2. このフォルダのファイルをすべてアップロードする。ターミナルなら:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. リポジトリの**Settings → Pages**で、Sourceを `Deploy from a branch`、Branchを `main` / `(root)` にして保存する。
4. 1〜2分後に `https://adminmrobo.github.io/valuation_without_revenue/` で目次が開きます。

## Colab実習

1. [colab.research.google.com](https://colab.research.google.com)で新しいノートブックを開く。
2. 各話の**生成AI（Colab）で実習する**セクションでプロンプトをコピーし、生成AIに貼り付けてコードを受け取る。
3. 実行結果をページの**期待される結果**の表と照らし合わせる。違う場合は `colab/` フォルダの参考コードと比べる。

| 実習 | 確認すべき代表値 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人、2020売上 243,278,840ウォン |
| 2 | 2022年営業利益 298,533,962ウォン、Post-money 8.85 / 1.35 / 72.69億ウォン |
| 3 | DDM = DCF = RIM = 1,731.1、R² 0.437 → 0.749（仮想標本） |

実習3には `statsmodels` が必要です。Colabには標準でインストールされています。

## 残りの作業

- [ ] 表紙の絵3枚（+目次の表紙）: `docs/COVER_PROMPTS_valuation_series.md` の指示文で作成し、`assets/img/` に入れて各ページの `<!-- lab-cover -->` の場所に反映する
- [ ] ライセンスを決める（決めたらこのREADMEと各ページの `page-meta` の `license` に記入）
- [ ] 公開アドレスが決まったら、各ページの `page-meta` の `url` に記入する
- [ ] 原資料の引用統計・文献の原文確認（各話のフッターとフッターの「要確認」リスト）

## 正確性と利用上の注意

- 事例の数字は講義資料の推定・仮定値で、公式統計は原資料の基準日（2019年）の値です。実際の事業計画には最新の統計で計算し直す必要があります。
- 黄色のスタンプが押された絵、ライブダッシュボードの時間帯分布・イベント、第3話の例示企業と仮想企業データは説明用のモデルです。
- このシリーズは教育用であり、**投資助言ではありません**。会計処理・税務判断は基準体系と基準日を確認し、専門家と相談してください。

## 出典

- 講義資料「売上がなくても企業価値は作れる — フェルミ推定 → トラフィックKPI → 見積損益計算書 → 投資誘致」第1部・第2部（2026）
- 原資料からの引用: 科学技術情報通信部 無線通信サービス統計（2019.08）、人口統計（2019.09）、金融投資協会（2013）、韓国取引所（2014）
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995)、Preinreich (1938)、Lev & Zarowin (1999) など — 原資料の先行研究表から引用

各ページ最下部の**オントロジー・書誌パッケージ**から、概念マップ（JSON-LD、Turtle、CSV）と参考文献（BibTeX、RIS、CSL-JSON）をZIPでダウンロードできます。

---

<a id="uz"></a>

# Savdosi yo'q bo'lsa ham korxona qiymati yaratilishi mumkin

> Tadqiqot xonasi sharhi boshqaruv paneli · Buxgalteriya hisobi (asosiy) + menejment (yordamchi) · 3-qism
> Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

Fermi bahosi → trafik KPI → taxminiy foyda-zarar hisoboti → VC usuli orqali **daromadi nolga teng kompaniyaning qiymatini** hisoblaymiz, dividendlarni diskontlash, pul oqimini diskontlash, ortiqcha foyda va Ohlson modellari bilan esa **kompaniya qiymati nima bilan belgilanishini** koʻrib chiqamiz. Bu interaktiv sharh seriyasini Doktor, yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot olib boradi; har bir qismda jonli boshqaruv paneli, slayderli tajribalar, bellashuv, generativ AI (Colab) amaliyoti va tekshiruv savollari bor.

**Bu yerda koʻring:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Repozitoriy nomini boshqacha qilsangiz, bu manzilning oxirgi qismini oʻzgartiring.)

---

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi

| Qism | Fayllar | Qamrab olingan mavzular | Jonli boshqaruv paneli | Colab amaliyoti | Bellashuv |
|---|---|---|---|---|---|
| Mundarija | [`index.html`](index.uz.html) | Seriya kirishi, oʻquv yoʻl xaritasi, amaliyot toʻplami | Qismlar boʻyicha koʻrib chiqish | — | — |
| 1-qism | [`01_market_kpi.html`](01_market_kpi.uz.html) | ① Fermi bahosi (TAM·SAM·SOM) ② Trafik KPI daromad formulasi | A holat xizmatining bir kuni | Bozor hajmi·yillik daromad·omil sezgirligi | Daromadni eng koʻp oshirgan omil → AbaBot gʻolib |
| 2-qism | [`02_proforma_vc.html`](02_proforma_vc.uz.html) | ③ Taxminiy foyda-zarar hisoboti·operatsion leverij ④ VC usuli (Post/Pre-money) | 36 oylik foyda-zarar poygasi | Foyda-zarar jadvali·zararsizlik narxi·VC issiqlik xaritasi | 매출 기준 106만 vs 176만 → 조건부 |
| 3-qism | [`03_value_models.html`](03_value_models.uz.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson modeli va qoʻshimcha axborot | Uch idish va aksiya taxtasi | Uch modelning ekvivalentligi · Ohlson regressiyasi | Birinchi yil FCF manfiy boʻlgan kompaniya qiymati → Pashsha gʻolib |

A holat — doʻkon yopilishi arafasidagi yangi mahsulotlar haqida bildirishnoma xizmati, B holat — e'lonlarga asoslangan robot-muxbir yaratuvchi investitsiya axborot startapi.

## Papka

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Har bir HTML **bitta fayl sifatida toʻliq** ishlaydi. Tashqi kutubxonasiz, faqat shriftlar (Google Fonts) yuklanadi, personaj rasmlari faylning ichida. Ikki marta bosib ham ochish mumkin.

## GitHub Pages orqali ochiq qilish

1. GitHub da yangi repozitoriy yarating (masalan, `valuation_without_revenue`, Public).
2. Bu papkadagi barcha fayllarni yuklang. Terminal orqali:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. Repozitoriy **Settings → Pages** boʻlimida Source ni `Deploy from a branch`, Branch ni `main` / `(root)` qilib saqlang.
4. 1–2 daqiqadan keyin `https://adminmrobo.github.io/valuation_without_revenue/` da mundarija ochiladi.

## Colab amaliyoti

1. [colab.research.google.com](https://colab.research.google.com) da yangi notebook oching.
2. Har bir qismning **generativ AI (Colab) bilan amaliyot** boʻlimidagi so'rovni nusxalab, generativ AI ga qoʻying va kodni oling.
3. Ishga tushirish natijasini sahifadagi **kutilgan natija** jadvali bilan solishtiring. Farq boʻlsa, `colab/` papkasidagi yordamchi kod bilan taqqoslang.

| Amaliyot | Tekshiriladigan asosiy qiymatlar |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 kishi, 2020-yil daromadi 243 278 840 von |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (virtual namuna) |

3-amaliyot uchun `statsmodels` kerak. Colab da u odatda oldindan oʻrnatilgan.

## Qolgan ishlar

- [ ] Muqova rasmlari (3 ta + mundarija muqovasi): `docs/COVER_PROMPTS_valuation_series.md` dagi koʻrsatmalar bilan yaratilib, `assets/img/` ga joylanadi va har bir sahifadagi `<!-- lab-cover -->` oʻrniga qoʻyiladi
- [ ] Litsenziyani belgilash (belgilangach, bu README va har bir sahifaning `page-meta` dagi `license` ga kiritiladi)
- [ ] Ochiq manzil belgilangach, har bir sahifaning `page-meta` dagi `url` ga kiritiladi
- [ ] Asl manbadan keltirilgan statistika va adabiyotlarni asl matn bilan tekshirish (har bir qismning pastki qismi va toʻplamdagi "tekshirish kerak" roʻyxati)

## Aniqlik va foydalanish boʻyicha eslatma

- Misollardagi raqamlar dars materialidagi taxmin va farazlar boʻlib, rasmiy statistika asl manbaning hisob sanasi (2019 yil) qiymatlaridir. Haqiqiy biznes-rejada eng yangi statistika bilan qayta hisoblash kerak.
- Sariq muhr bilan belgilangan rasmlar, jonli boshqaruv panelidagi vaqt taqsimoti va voqealar, 3-qismdagi namunaviy kompaniyalar va virtual kompaniya ma'lumotlari tushuntirish uchun moʻljallangan modellardir.
- Bu seriya oʻquv maqsadida tayyorlangan va **investitsiya boʻyicha maslahat emas**. Buxgalteriya hisobi va soliq masalalarida hisob standartlari tizimi va hisobot sanasini tekshiring hamda mutaxassis bilan maslahatlashing.

## Manba

- Dars materiali «Daromad boʻlmasa ham kompaniya qiymatini yaratish mumkin — Fermi bahosi → trafik KPI → taxminiy foyda-zarar hisoboti → investitsiya jalb qilish» 1-qism va 2-qism (2026)
- Asl manbadan keltirilgan: Fan-texnologiya va axborot-kommunikatsiya vazirligining simsiz aloqa xizmatlari statistikasi (2019.08), aholi statistikasi (2019.09), Moliyaviy investitsiyalar assotsiatsiyasi (2013), Koreya birjasi (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) va boshqalar — asl manbadagi adabiyotlar jadvalidan keltirilgan

Har bir sahifaning pastki qismidagi **ontologiya va bibliografiya toʻplami** orqali tushuncha xaritasi (JSON-LD, Turtle, CSV) va adabiyotlar roʻyxati (BibTeX, RIS, CSL-JSON) ni ZIP shaklida yuklab olishingiz mumkin.

---

<a id="ru"></a>

# Компания без выручки тоже может создавать стоимость

> Дашборд-пояснение лаборатории · бухгалтерский учёт (основной) + менеджмент (вспомогательный) · часть 3
> Автор: Ан Сангсун (генеральный директор M-Robo)

Это интерактивная серия пояснений, в которой через оценку Ферми → KPI трафика → прогнозный отчёт о прибылях и убытках → метод VC строится **стоимость компании с нулевой выручкой**, а через модели дисконтирования дивидендов, денежных потоков, сверхприбыли и Олсона проверяется, **что определяет стоимость компании**. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в каждой части есть живой дашборд, эксперименты с ползунками, дуэль, практика с генеративным ИИ (Colab) и квиз.

**Открыть:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Если вы назовёте репозиторий иначе, достаточно поменять последнюю часть этого адреса.)

---

## Язык

Эту серию можно открыть в корейском оригинале и в шести переводах.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Состав

| Часть | Файлы | Содержание | Живой дашборд | Практика в Colab | Дуэль |
|---|---|---|---|---|---|
| Оглавление | [`index.html`](index.ru.html) | Введение в серию, карта обучения, сборник практик | Краткий обзор частей | — | — |
| Часть 1 | [`01_market_kpi.html`](01_market_kpi.ru.html) | ① Оценка Ферми (TAM·SAM·SOM) ② Формула выручки KPI трафика | День сервиса кейса A | Рыночный объём · выручка по годам · чувствительность к рычагам | Рычаг, сильнее всего поднявший выручку → победил АбаБот |
| Часть 2 | [`02_proforma_vc.html`](02_proforma_vc.ru.html) | ③ Прогнозный отчёт о прибылях и убытках · операционный рычаг ④ Метод VC (Post/Pre-money) | Гонка прибылей и убытков за 36 месяцев | Таблица прибылей и убытков · цена безубыточности · тепловая карта VC | 매출 기준 106만 vs 176만 → 조건부 |
| Часть 3 | [`03_value_models.html`](03_value_models.ru.html) | ⑤ DDM·DCF·RIM ⑥ Модель Олсона и сопутствующая информация | Три резервуара и электротабло курса акций | Проверка эквивалентности трёх моделей · регрессия Олсона | Стоимость компании с отрицательным FCF в первый год → победила дрозофила |

Кейс A — сервис уведомлений о свежих продуктах перед списанием в круглосуточном магазине, кейс B — стартап-информационный сервис, создающий роботов-журналистов на основе раскрытий.

## Папка

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Каждый HTML — **полностью самодостаточный файл**. Без внешних библиотек, подгружаются только шрифты (Google Fonts), изображения персонажей встроены в файл. Можно открыть двойным щелчком.

## Публикация через GitHub Pages

1. Создайте новый репозиторий на GitHub (например, `valuation_without_revenue`, Public).
2. Загрузите все файлы этой папки. Через терминал:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. В репозитории откройте **Settings → Pages** и сохраните: Source — `Deploy from a branch`, Branch — `main` / `(root)`.
4. Через 1–2 минуты оглавление откроется по адресу `https://adminmrobo.github.io/valuation_without_revenue/`.

## Практика в Colab

1. Откройте новый блокнот на [colab.research.google.com](https://colab.research.google.com).
2. В разделе **Практика с генеративным ИИ (Colab)** каждой части скопируйте промпт, вставьте его в генеративный ИИ и получите код.
3. Сверьте результат выполнения с таблицей **ожидаемых результатов** на странице. Если не совпадает, сравните с референсным кодом в папке `colab/`.

| Практика | Ключевые значения для проверки |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 чел., выручка 2020 — 243 278 840 вон |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1 731,1, R² 0,437 → 0,749 (условная выборка) |

Для практики 3 нужен `statsmodels`. В Colab он установлен по умолчанию.

## Оставшиеся задачи

- [ ] Обложки (3 изображения + обложка оглавления): создайте по инструкциям из `docs/COVER_PROMPTS_valuation_series.md`, поместите в `assets/img/` и подставьте вместо маркеров `<!-- lab-cover -->` на каждой странице
- [ ] Определить лицензию (после определения внести в этот README и в `license` блока `page-meta` каждой страницы)
- [ ] После определения публичного адреса внести его в `url` блока `page-meta` каждой страницы
- [ ] Проверить оригиналы статистики и литературы, приведённых в исходных материалах (список «требует проверки» в нижнем колонтитуле каждой части и в сборнике)

## Точность и порядок использования

- Цифры в кейсах — это оценки и допущения из лекционного материала, а официальная статистика соответствует базовому году исходного материала (2019). Для реального бизнес-плана их нужно пересчитать по актуальной статистике.
- Изображения с жёлтым штампом, временные распределения и события в живом дашборде, примерные компании и условные данные компаний в части 3 — это модели для пояснения.
- Эта серия предназначена для обучения и **не является инвестиционной консультацией**. По вопросам учёта и налогов сверяйтесь с системой стандартов и базовой датой и консультируйтесь со специалистом.

## Источник

- Лекционный материал «Можно создать стоимость компании без выручки — оценка Ферми → KPI трафика → прогнозный отчёт о прибылях и убытках → привлечение инвестиций», части 1 и 2 (2026)
- Статистика первоисточников: статистика беспроводных коммуникационных услуг Министерства науки и ИКТ (2019.08), демографическая статистика (2019.09), Ассоциация финансовых инвестиций (2013), Корейская биржа (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) и др. — по таблице ранних исследований в исходном материале

В разделе **Сборник онтологии и библиографии** внизу каждой страницы можно скачать ZIP с картой понятий (JSON-LD, Turtle, CSV) и списком литературы (BibTeX, RIS, CSL-JSON).

---

<a id="vi"></a>

# Dù không có doanh thu vẫn có thể tạo ra giá trị doanh nghiệp

> Bảng điều khiển giải thích phòng thí nghiệm · Kế toán học (chính) + Kinh doanh học (phụ) · Phần 3
> Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Đây là loạt giải thích tương tác, dùng ước lượng Fermi → KPI lưu lượng → báo cáo lãi lỗ ước tính → phương pháp VC để tạo ra **giá trị của công ty có doanh thu bằng 0**, rồi xác nhận **giá trị doanh nghiệp được quyết định bởi điều gì** qua chiết khấu cổ tức, chiết khấu dòng tiền, lợi nhuận vượt mức và mô hình Ohlson. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; mỗi tập có bảng điều khiển trực tiếp, thí nghiệm trượt, đối đầu, thực hành AI tạo sinh (Colab) và câu hỏi kiểm tra.

**Xem ngay:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Nếu đặt tên kho lưu trữ khác, chỉ cần đổi phần cuối của địa chỉ này.)

---

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| Tập | Tệp | Nội dung | Bảng điều khiển trực tiếp | Thực hành Colab | Đối đầu |
|---|---|---|---|---|---|
| Mục lục | [`index.html`](index.vi.html) | Giới thiệu loạt bài, bản đồ học tập, bộ thực hành | Xem trước từng tập | — | — |
| Tập 1 | [`01_market_kpi.html`](01_market_kpi.vi.html) | ① Ước lượng Fermi (TAM·SAM·SOM) ② Công thức doanh thu KPI lưu lượng | Một ngày của dịch vụ trường hợp A | Quy mô thị trường · doanh thu theo năm · độ nhạy đòn bẩy | Đòn bẩy làm doanh thu tăng mạnh nhất → AbaBot thắng |
| Tập 2 | [`02_proforma_vc.html`](02_proforma_vc.vi.html) | ③ Báo cáo lãi lỗ ước tính·đòn bẩy kinh doanh ④ Phương pháp VC (Post/Pre-money) | Cuộc đua lãi lỗ 36 tháng | Bảng lãi lỗ · đơn giá hòa vốn · bản đồ nhiệt VC | Theo doanh thu 1.06 triệu so với 1.76 triệu → có điều kiện |
| Tập 3 | [`03_value_models.html`](03_value_models.vi.html) | ⑤ DDM·DCF·RIM ⑥ Mô hình Ohlson và thông tin bổ sung | Ba bể chứa và bảng điện tử giá cổ phiếu | Kiểm tra tương đương ba mô hình · hồi quy Ohlson | Giá trị công ty có FCF âm năm đầu → Ruồi giấm thắng |

Trường hợp A là dịch vụ thông báo thực phẩm tươi sắp hết hạn từ cửa hàng tiện lợi, trường hợp B là startup cung cấp thông tin đầu tư tạo bản tin tự động từ công bố thông tin.

## Thư mục

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Mỗi tệp HTML **hoàn chỉnh trong một tệp**. Không dùng thư viện ngoài, chỉ tải phông chữ (Google Fonts); hình nhân vật nằm sẵn trong tệp. Có thể mở bằng cách nhấp đúp.

## Công khai bằng GitHub Pages

1. Tạo kho lưu trữ mới trên GitHub (ví dụ: `valuation_without_revenue`, Public).
2. Tải lên toàn bộ tệp trong thư mục này. Nếu dùng terminal:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. Trong kho lưu trữ, vào **Settings → Pages**, đặt Source là `Deploy from a branch`, Branch là `main` / `(root)` rồi lưu.
4. Sau 1~2 phút, mục lục sẽ mở tại `https://adminmrobo.github.io/valuation_without_revenue/`.

## Thực hành Colab

1. Mở một sổ tay mới tại [colab.research.google.com](https://colab.research.google.com).
2. Ở mục **Thực hành bằng AI tạo sinh (Colab)** của từng tập, sao chép lời nhắc, dán vào AI tạo sinh và nhận mã.
3. Đối chiếu kết quả chạy với bảng **Kết quả mong đợi** trên trang. Nếu khác, so sánh với mã tham khảo trong thư mục `colab/`.

| Thực hành | Giá trị đại diện cần kiểm tra |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 чел., выручка 2020 — 243 278 840 вон |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (mẫu giả lập) |

Thực hành 3 cần `statsmodels`. Colab đã cài sẵn.

## Việc còn lại

- [ ] Ảnh bìa 3 tấm (+ bìa mục lục): tạo theo chỉ dẫn trong `docs/COVER_PROMPTS_valuation_series.md`, đặt vào `assets/img/` rồi cập nhật vào vị trí `<!-- lab-cover -->` của từng trang
- [ ] Quyết định giấy phép (khi đã quyết, ghi vào README này và trường `license` trong `page-meta` của từng trang)
- [ ] Khi đã có địa chỉ công khai, ghi vào trường `url` trong `page-meta` của từng trang
- [ ] Xác nhận nguyên văn các thống kê và tài liệu được trích từ tài liệu gốc (danh sách "cần kiểm tra" ở chân mỗi tập và trong bộ thư viện)

## Độ chính xác và hướng dẫn sử dụng

- Các con số trong trường hợp là giá trị ước tính·giả định trong tài liệu bài giảng; thống kê chính thức là giá trị tại thời điểm tiêu chuẩn của tài liệu gốc (2019). Khi lập kế hoạch kinh doanh thực tế, cần tính lại bằng thống kê mới nhất.
- Hình có con dấu vàng, phân bố theo khung giờ và sự kiện trong bảng điều khiển trực tiếp, các công ty ví dụ và dữ liệu công ty hư cấu ở tập 3 đều là mô hình minh họa.
- Loạt bài này chỉ phục vụ giảng dạy, **không phải tư vấn đầu tư**. Về xử lý kế toán và phán đoán thuế, hãy kiểm tra hệ thống chuẩn mực và ngày tiêu chuẩn, rồi trao đổi với chuyên gia.

## Nguồn

- Tài liệu bài giảng "Dù không có doanh thu vẫn có thể tạo ra giá trị doanh nghiệp — Ước lượng Fermi → KPI lưu lượng → Báo cáo lãi lỗ ước tính → Gọi vốn đầu tư" Phần 1·2 (2026)
- Nguồn trích từ tài liệu gốc: thống kê dịch vụ thông tin di động của Bộ Khoa học và ICT (2019.08), thống kê dân số (2019.09), Hiệp hội Đầu tư Tài chính (2013), Sở Giao dịch Hàn Quốc (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) v.v. — trích từ bảng nghiên cứu trước trong tài liệu gốc

Có thể tải ZIP gồm bản đồ khái niệm (JSON-LD, Turtle, CSV) và tài liệu tham khảo (BibTeX, RIS, CSL-JSON) từ **bộ Bản thể học·Thư mục** ở chân mỗi trang.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Dù không có doanh thu vẫn có thể tạo ra giá trị doanh nghiệp

> Bảng điều khiển giải thích phòng thí nghiệm · Kế toán học (chính) + Kinh doanh học (phụ) · Phần 3
> Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Đây là loạt giải thích tương tác, dùng ước lượng Fermi → KPI lưu lượng → báo cáo lãi lỗ ước tính → phương pháp VC để tạo ra **giá trị của công ty có doanh thu bằng 0**, rồi xác nhận **giá trị doanh nghiệp được quyết định bởi điều gì** qua chiết khấu cổ tức, chiết khấu dòng tiền, lợi nhuận vượt mức và mô hình Ohlson. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; mỗi tập có bảng điều khiển trực tiếp, thí nghiệm trượt, đối đầu, thực hành AI tạo sinh (Colab) và câu hỏi kiểm tra.

**Xem ngay:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Nếu đặt tên kho lưu trữ khác, chỉ cần đổi phần cuối của địa chỉ này.)

---

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| Tập | Tệp | Nội dung | Bảng điều khiển trực tiếp | Thực hành Colab | Đối đầu |
|---|---|---|---|---|---|
| Mục lục | [`index.html`](index.vi.html) | Giới thiệu loạt bài, bản đồ học tập, bộ thực hành | Xem trước từng tập | — | — |
| Tập 1 | [`01_market_kpi.html`](01_market_kpi.vi.html) | ① Ước lượng Fermi (TAM·SAM·SOM) ② Công thức doanh thu KPI lưu lượng | Một ngày của dịch vụ trường hợp A | Quy mô thị trường · doanh thu theo năm · độ nhạy đòn bẩy | Đòn bẩy làm doanh thu tăng mạnh nhất → AbaBot thắng |
| Tập 2 | [`02_proforma_vc.html`](02_proforma_vc.vi.html) | ③ Báo cáo lãi lỗ ước tính·đòn bẩy kinh doanh ④ Phương pháp VC (Post/Pre-money) | Cuộc đua lãi lỗ 36 tháng | Bảng lãi lỗ · đơn giá hòa vốn · bản đồ nhiệt VC | Theo doanh thu 1.06 triệu so với 1.76 triệu → có điều kiện |
| Tập 3 | [`03_value_models.html`](03_value_models.vi.html) | ⑤ DDM·DCF·RIM ⑥ Mô hình Ohlson và thông tin bổ sung | Ba bể chứa và bảng điện tử giá cổ phiếu | Kiểm tra tương đương ba mô hình · hồi quy Ohlson | Giá trị công ty có FCF âm năm đầu → Ruồi giấm thắng |

Trường hợp A là dịch vụ thông báo thực phẩm tươi sắp hết hạn từ cửa hàng tiện lợi, trường hợp B là startup cung cấp thông tin đầu tư tạo bản tin tự động từ công bố thông tin.

## Thư mục

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Mỗi tệp HTML **hoàn chỉnh trong một tệp**. Không dùng thư viện ngoài, chỉ tải phông chữ (Google Fonts); hình nhân vật nằm sẵn trong tệp. Có thể mở bằng cách nhấp đúp.

## Công khai bằng GitHub Pages

1. Tạo kho lưu trữ mới trên GitHub (ví dụ: `valuation_without_revenue`, Public).
2. Tải lên toàn bộ tệp trong thư mục này. Nếu dùng terminal:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. Trong kho lưu trữ, vào **Settings → Pages**, đặt Source là `Deploy from a branch`, Branch là `main` / `(root)` rồi lưu.
4. Sau 1~2 phút, mục lục sẽ mở tại `https://adminmrobo.github.io/valuation_without_revenue/`.

## Thực hành Colab

1. Mở một sổ tay mới tại [colab.research.google.com](https://colab.research.google.com).
2. Ở mục **Thực hành bằng AI tạo sinh (Colab)** của từng tập, sao chép lời nhắc, dán vào AI tạo sinh và nhận mã.
3. Đối chiếu kết quả chạy với bảng **Kết quả mong đợi** trên trang. Nếu khác, so sánh với mã tham khảo trong thư mục `colab/`.

| Thực hành | Giá trị đại diện cần kiểm tra |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308명, 2020 매출 243,278,840원 |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (mẫu giả lập) |

Thực hành 3 cần `statsmodels`. Colab đã cài sẵn.

## Việc còn lại

- [ ] Ảnh bìa 3 tấm (+ bìa mục lục): tạo theo chỉ dẫn trong `docs/COVER_PROMPTS_valuation_series.md`, đặt vào `assets/img/` rồi cập nhật vào vị trí `<!-- lab-cover -->` của từng trang
- [ ] Quyết định giấy phép (khi đã quyết, ghi vào README này và trường `license` trong `page-meta` của từng trang)
- [ ] Khi đã có địa chỉ công khai, ghi vào trường `url` trong `page-meta` của từng trang
- [ ] Xác nhận nguyên văn các thống kê và tài liệu được trích từ tài liệu gốc (danh sách "cần kiểm tra" ở chân mỗi tập và trong bộ thư viện)

## Độ chính xác và hướng dẫn sử dụng

- Các con số trong trường hợp là giá trị ước tính·giả định trong tài liệu bài giảng; thống kê chính thức là giá trị tại thời điểm tiêu chuẩn của tài liệu gốc (2019). Khi lập kế hoạch kinh doanh thực tế, cần tính lại bằng thống kê mới nhất.
- Hình có con dấu vàng, phân bố theo khung giờ và sự kiện trong bảng điều khiển trực tiếp, các công ty ví dụ và dữ liệu công ty hư cấu ở tập 3 đều là mô hình minh họa.
- Loạt bài này chỉ phục vụ giảng dạy, **không phải tư vấn đầu tư**. Về xử lý kế toán và phán đoán thuế, hãy kiểm tra hệ thống chuẩn mực và ngày tiêu chuẩn, rồi trao đổi với chuyên gia.

## Nguồn

- Tài liệu bài giảng "Dù không có doanh thu vẫn có thể tạo ra giá trị doanh nghiệp — Ước lượng Fermi → KPI lưu lượng → Báo cáo lãi lỗ ước tính → Gọi vốn đầu tư" Phần 1·2 (2026)
- Nguồn trích từ tài liệu gốc: thống kê dịch vụ thông tin di động của Bộ Khoa học và ICT (2019.08), thống kê dân số (2019.09), Hiệp hội Đầu tư Tài chính (2013), Sở Giao dịch Hàn Quốc (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) v.v. — trích từ bảng nghiên cứu trước trong tài liệu gốc

Có thể tải ZIP gồm bản đồ khái niệm (JSON-LD, Turtle, CSV) và tài liệu tham khảo (BibTeX, RIS, CSL-JSON) từ **bộ Bản thể học·Thư mục** ở chân mỗi trang.

---

<a id="en"></a>

# Even with no revenue, firm value can be created

> Lab explainer dashboard · Accounting (main) + business administration (support) · Part 3
> Written by Ahn Sangsun (CEO, M-Robo Inc.)

Using Fermi estimation → traffic KPI → pro forma income statement → the VC method to build the **value of a company with zero revenue**, and using the dividend discount, discounted cash flow, residual income, and Ohlson models to check **what determines company value**, this is an interactive explainer series. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot guide the reader. Each part includes a live dashboard, slider experiments, a showdown, a generative AI (Colab) practice, and a comprehension quiz.

**Open it:** `https://adminmrobo.github.io/valuation_without_revenue/`
(If you give the repository a different name, just change the last part of this address.)

---

## Language

This series is available in the Korean original and in six translations.

- How to choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: when you first open the Korean page, if your browser language is supported, it moves you to that language's version. If you open a translated address, it opens as is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Translated files follow the pattern `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Structure

| Part | Files | What it covers | Live dashboard | Colab practice | Showdown |
|---|---|---|---|---|---|
| Contents | [`index.html`](index.en.html) | Series introduction, study guide, practice set | Part previews | — | — |
| Part 1 | [`01_market_kpi.html`](01_market_kpi.en.html) | ① Fermi estimation (TAM·SAM·SOM) ② traffic KPI revenue formula | A day in the life of Case A's service | Market size, annual revenue, lever sensitivity | Lever that raised revenue the most → AbaBot wins |
| Part 2 | [`02_proforma_vc.html`](02_proforma_vc.en.html) | ③ Pro forma income statement and operating leverage ④ VC method (post/pre-money) | 36-month P&L race | P&L table, break-even unit price, VC heatmap | Revenue basis 1.06 million vs 1.76 million → conditional |
| Part 3 | [`03_value_models.html`](03_value_models.en.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson model and other information | Three tanks and stock price board | Checking equivalence of the three models · Ohlson regression | Value of a company with negative first-year FCF → Fruit Fly wins |

Case A is a fresh-food alert service for convenience stores just before disposal; Case B is an investment information startup building robot journalism based on disclosures.

## Folder

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Each HTML file is **self-contained in one file**. It loads no external libraries, only a font (Google Fonts), and the character illustrations are embedded in the file. You can open it by double-clicking.

## Publishing with GitHub Pages

1. Create a new repository on GitHub (for example `valuation_without_revenue`, Public).
2. Upload all files in this folder. From a terminal:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. In the repository's **Settings → Pages**, set Source to `Deploy from a branch` and Branch to `main` / `(root)`, then save.
4. After 1–2 minutes the contents page opens at `https://adminmrobo.github.io/valuation_without_revenue/`.

## Colab practice

1. Open a new notebook at [colab.research.google.com](https://colab.research.google.com).
2. In each part's **Practice with generative AI (Colab)** section, copy the prompt, paste it into your generative AI, and get the code.
3. Match the run output to the **expected results** table on the page. If it differs, compare with the reference code in the `colab/` folder.

| Practice | Key values to check |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308 people, 2020 revenue 243,278,840 won |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (hypothetical sample) |

Practice 3 requires `statsmodels`. It is installed by default on Colab.

## Remaining tasks

- [ ] Cover illustrations (3 images + contents cover): create them from the prompts in `docs/COVER_PROMPTS_valuation_series.md`, put them in `assets/img/`, and reflect them in each page's `<!-- lab-cover -->` placeholder
- [ ] Decide on a license (once decided, enter it in this README and in each page's `license` in `page-meta`)
- [ ] Once the public address is set, enter it in each page's `url` in `page-meta`
- [ ] Verify the original text of statistics and literature cited from the source material (the "needs checking" list in each part's footer and in the package)

## Accuracy and usage notes

- The figures for the cases are estimates and assumed values from the lecture material; the official statistics are values from the source material's baseline date (2019). For a real business plan, recalculate with the latest statistics.
- The images with a yellow stamp, the time-of-day distribution and events on the live dashboard, and the example companies and hypothetical firm data in Part 3 are illustrative models.
- This series is for education only and is **not investment advice**. For accounting treatment and tax judgments, check the reporting framework and baseline date and consult an expert.

## Sources

- Lecture material "A company can create value with no revenue — Fermi estimation → traffic KPI → pro forma income statement → fundraising" Parts 1 and 2 (2026)
- Cited source statistics: Ministry of Science and ICT wireless telecom service statistics (2019.08), population statistics (2019.09), Financial Investment Association (2013), Korea Exchange (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999), etc. — cited from the prior-research table in the source material

From the **Ontology & bibliography package** at the bottom of each page, you can download the concept map (JSON-LD, Turtle, CSV) and the references (BibTeX, RIS, CSL-JSON) as a ZIP.

---

<a id="zh"></a>

# 没有收入也能创造企业价值

> 研究室解说仪表盘 · 会计学（主）+ 经营学（辅） · 第3篇
> 作者 安相善（M-Robo 公司 CEO）

通过费米估算 → 流量 KPI → 预估损益表 → VC 法，构建**收入为零的公司的价值**，并借助股利折现、现金流折现、剩余收益与 Ohlson 模型，确认**企业价值由什么决定**的互动解说系列。博士、助手（Haru）、果蝇研究员、算盘宝依次讲解，每篇都包含实时仪表盘、滑块实验、对决、生成式 AI（Colab）实践与随堂测验。

**直接查看：** `https://adminmrobo.github.io/valuation_without_revenue/`
（若仓库名不同，只需更改该地址的最后一部分。）

---

## 语言

本系列提供韩文原版与6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，则自动切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 篇 | 文件 | 内容概要 | 实时仪表盘 | Colab 实践 | 对决 |
|---|---|---|---|---|---|
| 目录 | [`index.html`](index.zh.html) | 系列简介、学习指南、实践合集 | 各篇预览 | — | — |
| 第1篇 | [`01_market_kpi.html`](01_market_kpi.zh.html) | ① 费米估算（TAM·SAM·SOM） ② 流量 KPI 收入公式 | 案例A服务的一天 | 市场规模·各年收入·杠杆敏感度 | 对收入提升最大的杠杆 → 算盘宝胜 |
| 第2篇 | [`02_proforma_vc.html`](02_proforma_vc.zh.html) | ③ 预估损益表·经营杠杆 ④ VC 法（Post/Pre-money） | 36个月损益竞赛 | 损益表·盈亏平衡单价·VC 热力图 | 收入基准 106万 vs 176万 → 有条件 |
| 第3篇 | [`03_value_models.html`](03_value_models.zh.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson 模型与附加信息 | 三个水箱与股价电子屏 | 三种模型等价性验证·Ohlson 回归 | 首年自由现金流为负的公司价值 → 果蝇胜 |

案例A是即将在便利店报废前提醒销售新鲜食品的服务，案例B是基于公告自动生成报道的投资信息初创公司。

## 文件夹

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

每个 HTML 都是**单文件、自成一体**的。不依赖外部库，只加载字体（Google Fonts），角色图片也内嵌于文件中。双击即可打开。

## 通过 GitHub Pages 发布

1. 在 GitHub 上新建仓库（例如 `valuation_without_revenue`，设为 Public）。
2. 将本文件夹中的所有文件上传。若使用终端：
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. 在仓库的 **Settings → Pages** 中将 Source 设为 `Deploy from a branch`，Branch 设为 `main` / `(root)` 并保存。
4. 1~2分钟后，在 `https://adminmrobo.github.io/valuation_without_revenue/` 即可打开目录。

## Colab 实践

1. 在 [colab.research.google.com](https://colab.research.google.com) 中新建笔记本。
2. 在各篇的 **用生成式 AI（Colab）实践** 部分复制提示词，粘贴给生成式 AI 并获取代码。
3. 将运行结果与页面中的 **预期结果** 表格对照。若不一致，可与 `colab/` 文件夹中的参考代码比较。

| 实践 | 需要确认的关键数值 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人，2020年收入 243,278,840韩元 |
| 2 | 2022年营业利润298,533,962韩元，投后估值 8.85 / 1.35 / 72.69亿韩元 |
| 3 | DDM = DCF = RIM = 1,731.1，R² 0.437 → 0.749（虚拟样本） |

实践3需要 `statsmodels`。Colab 中已默认安装。

## 待办事项

- [ ] 封面插图3张（+目录封面）：按 `docs/COVER_PROMPTS_valuation_series.md` 中的指令制作后放入 `assets/img/`，并在各页面的 `<!-- lab-cover -->` 位置替换
- [ ] 确定许可协议（确定后填入本 README 及各页面 `page-meta` 的 `license`）
- [ ] 公开地址确定后，填入各页面 `page-meta` 的 `url`
- [ ] 核对引用的原始资料统计与文献原文（各篇页脚与资料包中的“待核实”清单）

## 准确性与使用说明

- 案例中的数字为讲义中的估算与假设值，官方统计为原始资料基准日（2019年）的数值。实际商业计划书应使用最新统计重新计算。
- 带有黄色印章的图片、实时仪表盘中的时段分布与事件、第3篇中的示例公司与虚拟企业数据均为示意模型。
- 本系列仅供教育用途，**不构成投资建议**。会计处理与税务判断请先确认准则体系与基准日，并咨询专业人士。

## 出处

- 讲义《没有收入也能创造企业价值——费米估算 → 流量 KPI → 预估损益表 → 投资募集》第1部、第2部（2026）
- 原始资料引用：韩国科学技术信息通信部无线通信服务统计（2019.08）、人口统计（2019.09）、韩国金融投资协会（2013）、韩国交易所（2014）
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995)、Preinreich (1938)、Lev & Zarowin (1999) 等——引自原始资料中的先行研究表

每个页面底部的 **本体·文献包** 可以以 ZIP 形式下载概念图（JSON-LD、Turtle、CSV）与参考文献（BibTeX、RIS、CSL-JSON）。

---

<a id="ja"></a>

# 売上がなくても企業価値は作れる

> 研究室解説ダッシュボード · 会計学(主) + 経営学(補助) · 3話
> 執筆 · アン・サンソン（(株)M-Robo 代表）

フェルミ推定 → トラフィックKPI → 見積損益計算書 → VC法で**売上ゼロの会社の価値**を作り、配当割引・現金割引・超過利益・Ohlsonモデルで**企業価値が何によって決まるか**を確かめるインタラクティブ解説シリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、各話にライブダッシュボード、スライダー実験、対決、生成AI（Colab）実習、確認クイズが入っています。

**すぐ見る:** `https://adminmrobo.github.io/valuation_without_revenue/`
（リポジトリ名を変えた場合は、このアドレスの最後の部分だけ変えてください。）

---

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 話 | ファイル | 扱う内容 | ライブダッシュボード | Colab実習 | 対決 |
|---|---|---|---|---|---|
| 目次 | [`index.html`](index.ja.html) | シリーズ紹介、学習ガイド、実習集 | 各話のプレビュー | — | — |
| 第1話 | [`01_market_kpi.html`](01_market_kpi.ja.html) | ① フェルミ推定（TAM·SAM·SOM） ② トラフィックKPI売上式 | 事例Aサービスの一日 | 市場規模・年度別売上・レバー感度 | 売上を最も大きく上げたレバー → アバボットの勝ち |
| 第2話 | [`02_proforma_vc.html`](02_proforma_vc.ja.html) | ③ 見積損益計算書・営業レバレッジ ④ VC法（Post/Pre-money） | 36ヶ月の損益レース | 損益表・損益分岐単価・VCヒートマップ | 売上基準106万 vs 176万 → 条件付き |
| 第3話 | [`03_value_models.html`](03_value_models.ja.html) | ⑤ DDM·DCF·RIM ⑥ Ohlsonモデルと付随情報 | 3つのタンクと株価電光掲示板 | 3モデルの同値確認・Ohlson回帰 | 初年度FCFが負の会社の価値 → ショウジョウバエの勝ち |

事例Aはコンビニの廃棄直前の生鮮食品通知サービス、事例Bは公示をもとにロボット記者を作る投資情報提供スタートアップです。

## フォルダ

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

各HTMLは**ファイル1つで完結**しています。外部ライブラリは使わず、フォント（Google Fonts）だけを読み込み、キャラクターの絵はファイルの中に入っています。ダブルクリックで開いても構いません。

## GitHub Pagesで公開する

1. GitHubで新しいリポジトリを作る（例: `valuation_without_revenue`、Public）。
2. このフォルダのファイルをすべてアップロードする。ターミナルなら:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. リポジトリの**Settings → Pages**で、Sourceを `Deploy from a branch`、Branchを `main` / `(root)` にして保存する。
4. 1〜2分後に `https://adminmrobo.github.io/valuation_without_revenue/` で目次が開きます。

## Colab実習

1. [colab.research.google.com](https://colab.research.google.com)で新しいノートブックを開く。
2. 各話の**生成AI（Colab）で実習する**セクションでプロンプトをコピーし、生成AIに貼り付けてコードを受け取る。
3. 実行結果をページの**期待される結果**の表と照らし合わせる。違う場合は `colab/` フォルダの参考コードと比べる。

| 実習 | 確認すべき代表値 |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308人、2020売上 243,278,840ウォン |
| 2 | 2022年営業利益 298,533,962ウォン、Post-money 8.85 / 1.35 / 72.69億ウォン |
| 3 | DDM = DCF = RIM = 1,731.1、R² 0.437 → 0.749（仮想標本） |

実習3には `statsmodels` が必要です。Colabには標準でインストールされています。

## 残りの作業

- [ ] 表紙の絵3枚（+目次の表紙）: `docs/COVER_PROMPTS_valuation_series.md` の指示文で作成し、`assets/img/` に入れて各ページの `<!-- lab-cover -->` の場所に反映する
- [ ] ライセンスを決める（決めたらこのREADMEと各ページの `page-meta` の `license` に記入）
- [ ] 公開アドレスが決まったら、各ページの `page-meta` の `url` に記入する
- [ ] 原資料の引用統計・文献の原文確認（各話のフッターとフッターの「要確認」リスト）

## 正確性と利用上の注意

- 事例の数字は講義資料の推定・仮定値で、公式統計は原資料の基準日（2019年）の値です。実際の事業計画には最新の統計で計算し直す必要があります。
- 黄色のスタンプが押された絵、ライブダッシュボードの時間帯分布・イベント、第3話の例示企業と仮想企業データは説明用のモデルです。
- このシリーズは教育用であり、**投資助言ではありません**。会計処理・税務判断は基準体系と基準日を確認し、専門家と相談してください。

## 出典

- 講義資料「売上がなくても企業価値は作れる — フェルミ推定 → トラフィックKPI → 見積損益計算書 → 投資誘致」第1部・第2部（2026）
- 原資料からの引用: 科学技術情報通信部 無線通信サービス統計（2019.08）、人口統計（2019.09）、金融投資協会（2013）、韓国取引所（2014）
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995)、Preinreich (1938)、Lev & Zarowin (1999) など — 原資料の先行研究表から引用

各ページ最下部の**オントロジー・書誌パッケージ**から、概念マップ（JSON-LD、Turtle、CSV）と参考文献（BibTeX、RIS、CSL-JSON）をZIPでダウンロードできます。

---

<a id="uz"></a>

# Savdosi yo'q bo'lsa ham korxona qiymati yaratilishi mumkin

> Tadqiqot xonasi sharhi boshqaruv paneli · Buxgalteriya hisobi (asosiy) + menejment (yordamchi) · 3-qism
> Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

Fermi bahosi → trafik KPI → taxminiy foyda-zarar hisoboti → VC usuli orqali **daromadi nolga teng kompaniyaning qiymatini** hisoblaymiz, dividendlarni diskontlash, pul oqimini diskontlash, ortiqcha foyda va Ohlson modellari bilan esa **kompaniya qiymati nima bilan belgilanishini** koʻrib chiqamiz. Bu interaktiv sharh seriyasini Doktor, yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot olib boradi; har bir qismda jonli boshqaruv paneli, slayderli tajribalar, bellashuv, generativ AI (Colab) amaliyoti va tekshiruv savollari bor.

**Bu yerda koʻring:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Repozitoriy nomini boshqacha qilsangiz, bu manzilning oxirgi qismini oʻzgartiring.)

---

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi

| Qism | Fayllar | Qamrab olingan mavzular | Jonli boshqaruv paneli | Colab amaliyoti | Bellashuv |
|---|---|---|---|---|---|
| Mundarija | [`index.html`](index.uz.html) | Seriya kirishi, oʻquv yoʻl xaritasi, amaliyot toʻplami | Qismlar boʻyicha koʻrib chiqish | — | — |
| 1-qism | [`01_market_kpi.html`](01_market_kpi.uz.html) | ① Fermi bahosi (TAM·SAM·SOM) ② Trafik KPI daromad formulasi | A holat xizmatining bir kuni | Bozor hajmi·yillik daromad·omil sezgirligi | Daromadni eng koʻp oshirgan omil → AbaBot gʻolib |
| 2-qism | [`02_proforma_vc.html`](02_proforma_vc.uz.html) | ③ Taxminiy foyda-zarar hisoboti·operatsion leverij ④ VC usuli (Post/Pre-money) | 36 oylik foyda-zarar poygasi | Foyda-zarar jadvali·zararsizlik narxi·VC issiqlik xaritasi | Theo doanh thu 1.06 triệu so với 1.76 triệu → có điều kiện |
| 3-qism | [`03_value_models.html`](03_value_models.uz.html) | ⑤ DDM·DCF·RIM ⑥ Ohlson modeli va qoʻshimcha axborot | Uch idish va aksiya taxtasi | Uch modelning ekvivalentligi · Ohlson regressiyasi | Birinchi yil FCF manfiy boʻlgan kompaniya qiymati → Pashsha gʻolib |

A holat — doʻkon yopilishi arafasidagi yangi mahsulotlar haqida bildirishnoma xizmati, B holat — e'lonlarga asoslangan robot-muxbir yaratuvchi investitsiya axborot startapi.

## Papka

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Har bir HTML **bitta fayl sifatida toʻliq** ishlaydi. Tashqi kutubxonasiz, faqat shriftlar (Google Fonts) yuklanadi, personaj rasmlari faylning ichida. Ikki marta bosib ham ochish mumkin.

## GitHub Pages orqali ochiq qilish

1. GitHub da yangi repozitoriy yarating (masalan, `valuation_without_revenue`, Public).
2. Bu papkadagi barcha fayllarni yuklang. Terminal orqali:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. Repozitoriy **Settings → Pages** boʻlimida Source ni `Deploy from a branch`, Branch ni `main` / `(root)` qilib saqlang.
4. 1–2 daqiqadan keyin `https://adminmrobo.github.io/valuation_without_revenue/` da mundarija ochiladi.

## Colab amaliyoti

1. [colab.research.google.com](https://colab.research.google.com) da yangi notebook oching.
2. Har bir qismning **generativ AI (Colab) bilan amaliyot** boʻlimidagi so'rovni nusxalab, generativ AI ga qoʻying va kodni oling.
3. Ishga tushirish natijasini sahifadagi **kutilgan natija** jadvali bilan solishtiring. Farq boʻlsa, `colab/` papkasidagi yordamchi kod bilan taqqoslang.

| Amaliyot | Tekshiriladigan asosiy qiymatlar |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 kishi, 2020-yil daromadi 243 278 840 von |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (virtual namuna) |

3-amaliyot uchun `statsmodels` kerak. Colab da u odatda oldindan oʻrnatilgan.

## Qolgan ishlar

- [ ] Muqova rasmlari (3 ta + mundarija muqovasi): `docs/COVER_PROMPTS_valuation_series.md` dagi koʻrsatmalar bilan yaratilib, `assets/img/` ga joylanadi va har bir sahifadagi `<!-- lab-cover -->` oʻrniga qoʻyiladi
- [ ] Litsenziyani belgilash (belgilangach, bu README va har bir sahifaning `page-meta` dagi `license` ga kiritiladi)
- [ ] Ochiq manzil belgilangach, har bir sahifaning `page-meta` dagi `url` ga kiritiladi
- [ ] Asl manbadan keltirilgan statistika va adabiyotlarni asl matn bilan tekshirish (har bir qismning pastki qismi va toʻplamdagi "tekshirish kerak" roʻyxati)

## Aniqlik va foydalanish boʻyicha eslatma

- Misollardagi raqamlar dars materialidagi taxmin va farazlar boʻlib, rasmiy statistika asl manbaning hisob sanasi (2019 yil) qiymatlaridir. Haqiqiy biznes-rejada eng yangi statistika bilan qayta hisoblash kerak.
- Sariq muhr bilan belgilangan rasmlar, jonli boshqaruv panelidagi vaqt taqsimoti va voqealar, 3-qismdagi namunaviy kompaniyalar va virtual kompaniya ma'lumotlari tushuntirish uchun moʻljallangan modellardir.
- Bu seriya oʻquv maqsadida tayyorlangan va **investitsiya boʻyicha maslahat emas**. Buxgalteriya hisobi va soliq masalalarida hisob standartlari tizimi va hisobot sanasini tekshiring hamda mutaxassis bilan maslahatlashing.

## Manba

- Dars materiali «Daromad boʻlmasa ham kompaniya qiymatini yaratish mumkin — Fermi bahosi → trafik KPI → taxminiy foyda-zarar hisoboti → investitsiya jalb qilish» 1-qism va 2-qism (2026)
- Asl manbadan keltirilgan: Fan-texnologiya va axborot-kommunikatsiya vazirligining simsiz aloqa xizmatlari statistikasi (2019.08), aholi statistikasi (2019.09), Moliyaviy investitsiyalar assotsiatsiyasi (2013), Koreya birjasi (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) va boshqalar — asl manbadagi adabiyotlar jadvalidan keltirilgan

Har bir sahifaning pastki qismidagi **ontologiya va bibliografiya toʻplami** orqali tushuncha xaritasi (JSON-LD, Turtle, CSV) va adabiyotlar roʻyxati (BibTeX, RIS, CSL-JSON) ni ZIP shaklida yuklab olishingiz mumkin.

---

<a id="ru"></a>

# Компания без выручки тоже может создавать стоимость

> Дашборд-пояснение лаборатории · бухгалтерский учёт (основной) + менеджмент (вспомогательный) · часть 3
> Автор: Ан Сангсун (генеральный директор M-Robo)

Это интерактивная серия пояснений, в которой через оценку Ферми → KPI трафика → прогнозный отчёт о прибылях и убытках → метод VC строится **стоимость компании с нулевой выручкой**, а через модели дисконтирования дивидендов, денежных потоков, сверхприбыли и Олсона проверяется, **что определяет стоимость компании**. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в каждой части есть живой дашборд, эксперименты с ползунками, дуэль, практика с генеративным ИИ (Colab) и квиз.

**Открыть:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Если вы назовёте репозиторий иначе, достаточно поменять последнюю часть этого адреса.)

---

## Язык

Эту серию можно открыть в корейском оригинале и в шести переводах.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Состав

| Часть | Файлы | Содержание | Живой дашборд | Практика в Colab | Дуэль |
|---|---|---|---|---|---|
| Оглавление | [`index.html`](index.ru.html) | Введение в серию, карта обучения, сборник практик | Краткий обзор частей | — | — |
| Часть 1 | [`01_market_kpi.html`](01_market_kpi.ru.html) | ① Оценка Ферми (TAM·SAM·SOM) ② Формула выручки KPI трафика | День сервиса кейса A | Рыночный объём · выручка по годам · чувствительность к рычагам | Рычаг, сильнее всего поднявший выручку → победил АбаБот |
| Часть 2 | [`02_proforma_vc.html`](02_proforma_vc.ru.html) | ③ Прогнозный отчёт о прибылях и убытках · операционный рычаг ④ Метод VC (Post/Pre-money) | Гонка прибылей и убытков за 36 месяцев | Таблица прибылей и убытков · цена безубыточности · тепловая карта VC | Theo doanh thu 1.06 triệu so với 1.76 triệu → có điều kiện |
| Часть 3 | [`03_value_models.html`](03_value_models.ru.html) | ⑤ DDM·DCF·RIM ⑥ Модель Олсона и сопутствующая информация | Три резервуара и электротабло курса акций | Проверка эквивалентности трёх моделей · регрессия Олсона | Стоимость компании с отрицательным FCF в первый год → победила дрозофила |

Кейс A — сервис уведомлений о свежих продуктах перед списанием в круглосуточном магазине, кейс B — стартап-информационный сервис, создающий роботов-журналистов на основе раскрытий.

## Папка

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Каждый HTML — **полностью самодостаточный файл**. Без внешних библиотек, подгружаются только шрифты (Google Fonts), изображения персонажей встроены в файл. Можно открыть двойным щелчком.

## Публикация через GitHub Pages

1. Создайте новый репозиторий на GitHub (например, `valuation_without_revenue`, Public).
2. Загрузите все файлы этой папки. Через терминал:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. В репозитории откройте **Settings → Pages** и сохраните: Source — `Deploy from a branch`, Branch — `main` / `(root)`.
4. Через 1–2 минуты оглавление откроется по адресу `https://adminmrobo.github.io/valuation_without_revenue/`.

## Практика в Colab

1. Откройте новый блокнот на [colab.research.google.com](https://colab.research.google.com).
2. В разделе **Практика с генеративным ИИ (Colab)** каждой части скопируйте промпт, вставьте его в генеративный ИИ и получите код.
3. Сверьте результат выполнения с таблицей **ожидаемых результатов** на странице. Если не совпадает, сравните с референсным кодом в папке `colab/`.

| Практика | Ключевые значения для проверки |
|---|---|
| 1 | SOM·SAM·TAM 1 764 692 / 3 960 152 / 8 785 308 чел., выручка 2020 — 243 278 840 вон |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1 731,1, R² 0,437 → 0,749 (условная выборка) |

Для практики 3 нужен `statsmodels`. В Colab он установлен по умолчанию.

## Оставшиеся задачи

- [ ] Обложки (3 изображения + обложка оглавления): создайте по инструкциям из `docs/COVER_PROMPTS_valuation_series.md`, поместите в `assets/img/` и подставьте вместо маркеров `<!-- lab-cover -->` на каждой странице
- [ ] Определить лицензию (после определения внести в этот README и в `license` блока `page-meta` каждой страницы)
- [ ] После определения публичного адреса внести его в `url` блока `page-meta` каждой страницы
- [ ] Проверить оригиналы статистики и литературы, приведённых в исходных материалах (список «требует проверки» в нижнем колонтитуле каждой части и в сборнике)

## Точность и порядок использования

- Цифры в кейсах — это оценки и допущения из лекционного материала, а официальная статистика соответствует базовому году исходного материала (2019). Для реального бизнес-плана их нужно пересчитать по актуальной статистике.
- Изображения с жёлтым штампом, временные распределения и события в живом дашборде, примерные компании и условные данные компаний в части 3 — это модели для пояснения.
- Эта серия предназначена для обучения и **не является инвестиционной консультацией**. По вопросам учёта и налогов сверяйтесь с системой стандартов и базовой датой и консультируйтесь со специалистом.

## Источник

- Лекционный материал «Можно создать стоимость компании без выручки — оценка Ферми → KPI трафика → прогнозный отчёт о прибылях и убытках → привлечение инвестиций», части 1 и 2 (2026)
- Статистика первоисточников: статистика беспроводных коммуникационных услуг Министерства науки и ИКТ (2019.08), демографическая статистика (2019.09), Ассоциация финансовых инвестиций (2013), Корейская биржа (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) и др. — по таблице ранних исследований в исходном материале

В разделе **Сборник онтологии и библиографии** внизу каждой страницы можно скачать ZIP с картой понятий (JSON-LD, Turtle, CSV) и списком литературы (BibTeX, RIS, CSL-JSON).

---

<a id="vi"></a>

# Dù không có doanh thu vẫn có thể tạo ra giá trị doanh nghiệp

> Bảng điều khiển giải thích phòng thí nghiệm · Kế toán học (chính) + Kinh doanh học (phụ) · Phần 3
> Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

Đây là loạt giải thích tương tác, dùng ước lượng Fermi → KPI lưu lượng → báo cáo lãi lỗ ước tính → phương pháp VC để tạo ra **giá trị của công ty có doanh thu bằng 0**, rồi xác nhận **giá trị doanh nghiệp được quyết định bởi điều gì** qua chiết khấu cổ tức, chiết khấu dòng tiền, lợi nhuận vượt mức và mô hình Ohlson. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt; mỗi tập có bảng điều khiển trực tiếp, thí nghiệm trượt, đối đầu, thực hành AI tạo sinh (Colab) và câu hỏi kiểm tra.

**Xem ngay:** `https://adminmrobo.github.io/valuation_without_revenue/`
(Nếu đặt tên kho lưu trữ khác, chỉ cần đổi phần cuối của địa chỉ này.)

---

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/valuation_without_revenue/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| Tập | Tệp | Nội dung | Bảng điều khiển trực tiếp | Thực hành Colab | Đối đầu |
|---|---|---|---|---|---|
| Mục lục | [`index.html`](index.vi.html) | Giới thiệu loạt bài, bản đồ học tập, bộ thực hành | Xem trước từng tập | — | — |
| Tập 1 | [`01_market_kpi.html`](01_market_kpi.vi.html) | ① Ước lượng Fermi (TAM·SAM·SOM) ② Công thức doanh thu KPI lưu lượng | Một ngày của dịch vụ trường hợp A | Quy mô thị trường · doanh thu theo năm · độ nhạy đòn bẩy | Đòn bẩy làm doanh thu tăng mạnh nhất → AbaBot thắng |
| Tập 2 | [`02_proforma_vc.html`](02_proforma_vc.vi.html) | ③ Báo cáo lãi lỗ ước tính·đòn bẩy kinh doanh ④ Phương pháp VC (Post/Pre-money) | Cuộc đua lãi lỗ 36 tháng | Bảng lãi lỗ · đơn giá hòa vốn · bản đồ nhiệt VC | Theo doanh thu 1.06 triệu so với 1.76 triệu → có điều kiện |
| Tập 3 | [`03_value_models.html`](03_value_models.vi.html) | ⑤ DDM·DCF·RIM ⑥ Mô hình Ohlson và thông tin bổ sung | Ba bể chứa và bảng điện tử giá cổ phiếu | Kiểm tra tương đương ba mô hình · hồi quy Ohlson | Giá trị công ty có FCF âm năm đầu → Ruồi giấm thắng |

Trường hợp A là dịch vụ thông báo thực phẩm tươi sắp hết hạn từ cửa hàng tiện lợi, trường hợp B là startup cung cấp thông tin đầu tư tạo bản tin tự động từ công bố thông tin.

## Thư mục

```
.
├── index.html                 시리즈 목차
├── 01_market_kpi.html         1편
├── 02_proforma_vc.html        2편
├── 03_value_models.html       3편
├── colab/                     코랩 실습 참고 코드 (페이지의 프롬프트와 같은 내용을 실행한 코드)
│   ├── practice1_market_kpi.py
│   ├── practice2_proforma_vc.py
│   └── practice3_value_models.py
├── docs/                      제작 문서
│   ├── COVER_PROMPTS_valuation_series.md   표지 그림 생성 지시문 3장
│   ├── IMG_01~03_*.md                      편별 이미지 제작 명세서
│   ├── KG_00_registry_additions_valuation.json   시리즈 등록부 추가분
│   └── cover_status_entry.json             표지 현황 사이트용 항목
├── assets/img/                표지 그림을 받으면 넣을 자리 (지금은 비어 있음)
└── .nojekyll
```

Mỗi tệp HTML **hoàn chỉnh trong một tệp**. Không dùng thư viện ngoài, chỉ tải phông chữ (Google Fonts); hình nhân vật nằm sẵn trong tệp. Có thể mở bằng cách nhấp đúp.

## Công khai bằng GitHub Pages

1. Tạo kho lưu trữ mới trên GitHub (ví dụ: `valuation_without_revenue`, Public).
2. Tải lên toàn bộ tệp trong thư mục này. Nếu dùng terminal:
   ```bash
   git init
   git add .
   git commit -m "매출이 없어도 기업가치는 만들 수 있다 — 3편과 목차"
   git branch -M main
   git remote add origin https://github.com/adminmrobo/valuation_without_revenue.git
   git push -u origin main
   ```
3. Trong kho lưu trữ, vào **Settings → Pages**, đặt Source là `Deploy from a branch`, Branch là `main` / `(root)` rồi lưu.
4. Sau 1~2 phút, mục lục sẽ mở tại `https://adminmrobo.github.io/valuation_without_revenue/`.

## Thực hành Colab

1. Mở một sổ tay mới tại [colab.research.google.com](https://colab.research.google.com).
2. Ở mục **Thực hành bằng AI tạo sinh (Colab)** của từng tập, sao chép lời nhắc, dán vào AI tạo sinh và nhận mã.
3. Đối chiếu kết quả chạy với bảng **Kết quả mong đợi** trên trang. Nếu khác, so sánh với mã tham khảo trong thư mục `colab/`.

| Thực hành | Giá trị đại diện cần kiểm tra |
|---|---|
| 1 | SOM·SAM·TAM 1,764,692 / 3,960,152 / 8,785,308명, 2020 매출 243,278,840원 |
| 2 | 2022 영업이익 298,533,962원, Post-money 8.85 / 1.35 / 72.69억 원 |
| 3 | DDM = DCF = RIM = 1,731.1, R² 0.437 → 0.749 (mẫu giả lập) |

Thực hành 3 cần `statsmodels`. Colab đã cài sẵn.

## Việc còn lại

- [ ] Ảnh bìa 3 tấm (+ bìa mục lục): tạo theo chỉ dẫn trong `docs/COVER_PROMPTS_valuation_series.md`, đặt vào `assets/img/` rồi cập nhật vào vị trí `<!-- lab-cover -->` của từng trang
- [ ] Quyết định giấy phép (khi đã quyết, ghi vào README này và trường `license` trong `page-meta` của từng trang)
- [ ] Khi đã có địa chỉ công khai, ghi vào trường `url` trong `page-meta` của từng trang
- [ ] Xác nhận nguyên văn các thống kê và tài liệu được trích từ tài liệu gốc (danh sách "cần kiểm tra" ở chân mỗi tập và trong bộ thư viện)

## Độ chính xác và hướng dẫn sử dụng

- Các con số trong trường hợp là giá trị ước tính·giả định trong tài liệu bài giảng; thống kê chính thức là giá trị tại thời điểm tiêu chuẩn của tài liệu gốc (2019). Khi lập kế hoạch kinh doanh thực tế, cần tính lại bằng thống kê mới nhất.
- Hình có con dấu vàng, phân bố theo khung giờ và sự kiện trong bảng điều khiển trực tiếp, các công ty ví dụ và dữ liệu công ty hư cấu ở tập 3 đều là mô hình minh họa.
- Loạt bài này chỉ phục vụ giảng dạy, **không phải tư vấn đầu tư**. Về xử lý kế toán và phán đoán thuế, hãy kiểm tra hệ thống chuẩn mực và ngày tiêu chuẩn, rồi trao đổi với chuyên gia.

## Nguồn

- Tài liệu bài giảng "Dù không có doanh thu vẫn có thể tạo ra giá trị doanh nghiệp — Ước lượng Fermi → KPI lưu lượng → Báo cáo lãi lỗ ước tính → Gọi vốn đầu tư" Phần 1·2 (2026)
- Nguồn trích từ tài liệu gốc: thống kê dịch vụ thông tin di động của Bộ Khoa học và ICT (2019.08), thống kê dân số (2019.09), Hiệp hội Đầu tư Tài chính (2013), Sở Giao dịch Hàn Quốc (2014)
- Ohlson, J. A. (1995). Earnings, Book Values, and Dividends in Equity Valuation. *Contemporary Accounting Research*.
- Feltham & Ohlson (1995), Preinreich (1938), Lev & Zarowin (1999) v.v. — trích từ bảng nghiên cứu trước trong tài liệu gốc

Có thể tải ZIP gồm bản đồ khái niệm (JSON-LD, Turtle, CSV) và tài liệu tham khảo (BibTeX, RIS, CSL-JSON) từ **bộ Bản thể học·Thư mục** ở chân mỗi trang.

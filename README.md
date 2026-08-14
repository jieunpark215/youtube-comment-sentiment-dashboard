# YouTube 댓글 감성 분석 대시보드

YouTube Data API를 활용하여 국내 대표 예능 프로그램의 댓글을 수집하고, 한국어 감성 분석 모델을 적용하여 프로그램별 시청자 반응을 비교·분석한 대시보드입니다.

---

## 사용 기술

| 구분 | 기술 |
| --- | --- |
| 언어 | Python |
| 데이터 수집 | YouTube Data API v3 |
| 데이터 처리 | Pandas |
| 자연어 처리 | Hugging Face Transformers |
| 텍스트 분석 | Word Cloud, Keyword Frequency Analysis |
| 시각화 | Matplotlib, Seaborn |
| 대시보드 | Streamlit |
| 협업 | GitHub, Notion |

---

## 분석 대상

| 프로그램 | 플랫폼 |
| --- | --- |
| 유 퀴즈 온 더 블럭 | YouTube |
| 런닝맨 | YouTube |
| 놀면 뭐하니? | YouTube |

---

## 분석 결과

### 댓글 수집 및 전처리

<p align="center">
<img src="images/data_collection.png" width="900">
</p>

---

### 감성 분석

<p align="center">
<img src="images/sentiment_analysis.png" width="900">
</p>

---

### 대시보드

<p align="center">
<img src="images/dashboard1.png" width="900">
</p>

<p align="center">
<img src="images/dashboard2.png" width="900">
</p>

<p align="center">
<img src="images/dashboard3.png" width="900">
</p>

---

## 프로젝트 목적

본 프로젝트는 국내 대표 예능 프로그램의 YouTube 댓글을 자동으로 수집하고, 한국어 감성 분석 모델을 활용하여 프로그램별 시청자 반응을 비교·분석하기 위해 수행되었습니다.

댓글 데이터를 전처리한 후 감성 분류와 키워드 분석을 수행하고, 결과를 Streamlit 기반 대시보드로 시각화하여 프로그램별 여론과 감성 분포를 직관적으로 확인할 수 있도록 구현했습니다.

---

## 프로젝트 정보

**팀 프로젝트 (6인)**

### 담당 역할

- YouTube 댓글 데이터 전처리
- 한국어 텍스트 정제 및 토큰화
- 데이터 품질 개선 및 분석용 데이터셋 구축
- GitHub 기반 협업 및 코드 관리

---

## 만든 사람

**박지은**

GitHub: https://github.com/jieunpark215

Velog: https://velog.io/@parkjieun

---

## 참고 자료

- YouTube Data API v3
- Hugging Face Transformers
- Streamlit
- Pandas
- Matplotlib
- Seaborn
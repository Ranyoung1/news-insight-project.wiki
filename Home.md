# 📰 News Insight Explorer Wiki

> AI 기반 글로벌 뉴스 분석 및 인사이트 탐색 플랫폼

---

## 📌 페이지 목록

| 페이지 | 설명 |
|--------|------|
| [[기능-소개]] | 서비스의 주요 기능 상세 설명 |
| [[기술-스택]] | 사용된 기술 및 라이브러리 |
| [[API-엔드포인트]] | 백엔드 API 명세 |
| [[로컬-실행-방법]] | 개발 환경 설정 및 실행 가이드 |
| [[알려진-이슈-및-해결방법]] | 트러블슈팅 가이드 |

---

## 🗂 프로젝트 개요

**News Insight Explorer**는 국내외 뉴스, SNS 게시글, 영상 콘텐츠를 AI로 번역·요약·분석하고, 관심 키워드 기반 맞춤형 정보를 제공하는 웹 플랫폼입니다.

- **프론트엔드**: React (Vite) + Vanilla CSS
- **백엔드**: FastAPI + Google Gemini API
- **인증**: Firebase Authentication
- **AI**: Gemini 1.5, Whisper STT

---

## 🚀 빠른 시작

```bash
# 백엔드
cd backend && pip install -r requirements.txt
python -m uvicorn main:app --host 127.0.0.1 --port 8000

# 프론트엔드
cd frontend && npm install && npm run dev
```

자세한 내용은 [[로컬-실행-방법]] 참고
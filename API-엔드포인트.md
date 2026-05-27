# 🔌 API 엔드포인트

베이스 URL: `http://localhost:8000`

---

## 📰 뉴스

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/api/news` | 전체 뉴스 목록 조회 (필터 지원) |
| GET | `/api/news/{id}` | 단일 기사 조회 |
| POST | `/api/news/{id}/translate` | 기사 번역 요청 |

### GET /api/news 쿼리 파라미터

| 파라미터 | 타입 | 설명 |
|---------|------|------|
| `query` | string | 키워드 검색 (스페이스 구분 복수 키워드 가능) |
| `category` | string | 카테고리 필터 (AI, 로봇, 경제, IT, 기타) |
| `region` | string | `korea` / `global` |
| `type` | string | `news` / `sns` |

**응답 예시:**
```json
[
  {
    "id": 1,
    "title": "Google unveils Fitbit Air wearable device",
    "category": ["로봇", "AI"],
    "keywords": ["Google", "Fitbit", "AI"],
    "image_url": "/media/images/1.jpg",
    "source": "TechCrunch",
    "region": "global",
    "type": "news"
  }
]
```

---

## 🔍 분석

| 메서드 | 경로 | 설명 |
|--------|------|------|
| POST | `/api/ocr` | 이미지 OCR + AI 요약 |
| POST | `/api/url` | 웹 URL 크롤링 + 요약 |
| POST | `/api/video/youtube` | 유튜브 STT + 요약 |
| POST | `/api/video/upload` | 영상 파일 STT + 요약 |

### POST /api/video/youtube 요청 바디
```json
{
  "url": "https://www.youtube.com/watch?v=xxxxx"
}
```

---

## 🤖 챗봇

| 메서드 | 경로 | 설명 |
|--------|------|------|
| POST | `/api/chatbot` | AI 챗봇 응답 생성 |

### 요청 바디
```json
{
  "news_id": 1,
  "question": "이 기사의 핵심 인사이트는?"
}
```

### 응답 예시
```json
{
  "answer": "이 기사의 핵심 인사이트는..."
}
```

---

## 📝 기사 번역

### POST /api/news/{id}/translate

| 쿼리 파라미터 | 타입 | 설명 |
|--------------|------|------|
| `target_lang` | string | 번역 대상 언어 (기본값: `ko`) |

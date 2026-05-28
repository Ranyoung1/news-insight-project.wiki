# ⚙️ 시스템 구조 및 데이터 파이프라인

## 🏗 시스템 아키텍처

```mermaid
graph TD
    Client[Frontend (React/Vite)] -->|REST API| Server(Backend - FastAPI)
    
    subgraph Data Processing
        Server --> |News Data| JSON[news.json]
        Server --> |Web Scraping| BS4(BeautifulSoup)
        Server --> |Image Processing| OCR(Tesseract OCR)
        Server --> |Video/Audio Processing| YTDLP(yt-dlp) & Whisper(OpenAI STT)
    end
    
    subgraph AI Integration
        Server <--> |Prompt & Context| Gemini(Google Gemini API)
    end
    
    subgraph Auth & Storage
        Client <--> |Auth Token| Firebase(Firebase Auth)
    end
```

<br>

## 🔌 API 연동 방식 설계

안정적인 통신과 확장을 고려하여 RESTful 원칙을 따르는 API를 설계했습니다.

*   **뉴스 메타데이터 연동**: `news.json`을 데이터베이스처럼 활용하여 읽기/필터링 최적화
*   **외부 서비스 연동**:
    *   **Google Gemini API**: 프롬프트 엔지니어링을 통해 단순 텍스트 번역뿐만 아니라 '카테고리 자동 분류', '핵심 요약', '인사이트 도출' 등 역할별로 특화된 요청 전송
    *   **YouTube 연동**: `yt-dlp`를 활용해 영상의 메타데이터(썸네일 등)와 오디오 스트림만 효율적으로 추출하여 서버 부하 최소화

<br>

## 📊 데이터 처리 파이프라인

다양한 비정형 데이터를 유의미한 정보로 가공하는 과정입니다.

1.  **데이터 수집 및 매핑**: 
    *   JSON 형태의 초기 기사 데이터에 누락된 이미지(`image_url`)를 Unsplash API를 활용해 주제(Keyword) 기반으로 자동 매핑
2.  **멀티모달 데이터 파싱**:
    *   `Image` -> Tesseract OCR -> `Text`
    *   `Video (MP4/YouTube)` -> ffmpeg 오디오 추출 -> OpenAI Whisper -> `Text`
    *   `Web URL` -> BeautifulSoup 크롤링 -> `Text`
3.  **AI 컨텍스트 주입**:
    *   파싱된 텍스트와 기사 메타데이터를 결합하여 Gemini API의 프롬프트로 전달
    *   예: `"다음 텍스트를 분석하고, [AI, 경제] 관점에서 요약해줘."`
4.  **클라이언트 렌더링**:
    *   정제된 JSON 응답을 React 컴포넌트에 바인딩하여 시각화 (예: 마인드맵 노드 생성)

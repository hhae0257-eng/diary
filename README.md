# 📖 나의 일기장

> 심플하고 감성적인 로컬 일기 웹앱 — 설치 없이 브라우저에서 바로 사용

**[▶ 지금 바로 사용하기](https://hhae0257-eng.github.io/diary/)**

---

## ✨ 기능

| 기능 | 설명 |
|------|------|
| 📝 일기 작성 | 제목 · 본문 · 날짜 · 감정 기록 |
| ⚡ 자동 저장 | 타이핑 멈추면 1.2초 후 자동 저장 |
| 🖼️ 사진 삽입 | 사진 업로드 · 클릭해서 크게 보기 |
| 🎨 그림 그리기 | 펜 · 선 · 도형 · 색상 선택, 일기에 삽입 |
| 🔍 검색 | 제목 · 내용으로 일기 검색 |
| 💾 파일 저장소 | `diary_data.json` 으로 영구 저장 (캐시 무관) |
| 📤 내보내기 | TXT / HTML / JSON / PDF 4가지 형식 |
| 📥 백업 복원 | JSON 파일로 언제든 복원 |

## 🚀 사용 방법

1. **[웹에서 바로 열기](https://hhae0257-eng.github.io/diary/)** — 설치 불필요
2. 또는 `index.html` 파일을 다운로드해서 브라우저로 열기

## 💾 데이터 저장 방식

```
처음 실행 시: "저장 파일 지정하기" 버튼으로 diary_data.json 위치 지정
이후 저장:    내 PC의 diary_data.json에 직접 저장 (캐시 삭제해도 안전)
추가 백업:    날짜별 JSON 파일로 자동 백업 (선택)
```

> **Chrome / Edge 권장** — File System Access API 사용 (Firefox 미지원)

## 🛠️ 기술 스택

- Vanilla HTML / CSS / JavaScript (외부 라이브러리 없음)
- File System Access API — 파일 직접 저장
- IndexedDB — 파일 핸들 영구 보관
- localStorage — 캐시 백업
- Canvas API — 그리기 도구

## 📝 라이선스

MIT License — 자유롭게 사용, 수정, 배포 가능

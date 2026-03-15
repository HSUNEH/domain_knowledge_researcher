# domain_knowledge_researcher

도메인 지식을 검색, 수집, 분석해주는 Claude Code 확장 툴.

YouTube 영상을 검색하고, NotebookLM에 넣어 AI로 심층 분석할 수 있습니다.

## 설치

```bash
git clone https://github.com/HSUNEH/domain_knowledge_researcher.git
cd domain_knowledge_researcher
bash domain_knowledge_researcher/setup.sh
notebooklm login  # Google 계정 인증
```

## 사용법

```
/yt-search "AI agents"                          # YouTube 검색
/notebooklm-add "리서치" URL1 URL2              # 노트북에 소스 추가
/notebooklm ask "핵심 내용을 요약해줘"            # 심층 분석
```

### 파이프라인

```
/yt-search → URL 선택 → /notebooklm-add → /notebooklm ask
```

### yt-search 옵션

| 플래그 | 기본값 | 설명 |
|--------|--------|------|
| `--count N` | 20 | 결과 수 |
| `--months N` | 6 | 최근 N개월 필터 |
| `--no-date-filter` | - | 전체 기간 |

## 요구사항

- Python 3.11+
- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- [notebooklm-py](https://github.com/nichochar/notebooklm-py)

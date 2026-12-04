# herdr-video-note

「무료로 만드는 에이전트 군단, 허더 사용법, herdr」 (코난쌤 conanssam, 2026-11-22) 영상을
`rea-video`로 해부하고, 장면 캡처와 해설을 한 장짜리 정적 페이지로 정리한 프로젝트입니다.

- 라이브: https://dogebi.github.io/herdr-video-note/
- 원본 영상: https://youtu.be/Xf2RLF6K5LQ

## 구성

```
site/
  index.html   # 단일 페이지
  style.css    # 외부 스타일시트 (빌드 없음)
  img/         # 영상에서 추출한 프레임 7~15장
out/ref/       # rea-video decompose 산출물 (분석 근거, 배포 제외)
ref/           # 원본 영상 + 한국어 자막
```

## 만든 방식

1. `yt-dlp`로 720p 본편 + 한국어 자동 자막 수집
2. `rea-video decompose --lang en --no-stems`으로 샷 분해 · 화면 유형 판정 · 패키징 분석
   - 10분 영상 실측 854초. stems(demucs)를 켜면 CPU에서 15분 이상 추가로 잡히므로 `--no-stems` 필수
   - 첫 실행은 ASR 모델(sherpa-onnx SenseVoice, ~160MB) 자동 다운로드에 3~4분 더 걸린다
3. 타임코드별 프레임을 ffmpeg로 뽑아 직접 확인 후 캡션 작성
4. 자막 전문을 근거로 서사 구조(설치 → 무료 모델 → 반장/워커 → 보안 스킬 → 병렬 작업) 재구성
5. 정적 HTML/CSS, 외부 의존성 없음

## 배포

`dogebi.github.io` 저장소의 `herdr-video-note/` 하위 폴더로 `site/` 내용을 복사해 push.
GitHub Pages(사용자 사이트)가 그대로 서빙합니다.

## 권리

영상 장면 캡처는 원본 영상 인용이며, 해설·요약 텍스트는 이 저장소의 것입니다.
영상 내용의 정확성과 의견은 원본 제작자에게 있습니다.

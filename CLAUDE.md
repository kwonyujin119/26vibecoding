# 공마일(0MILE) 작업 규칙

## 이미지 생성 (GPT)
- 기존 test0 세션에서 정한 설정을 따른다: `kwonyujin119/test0`의 `tools/image-prompting/GUIDE.md`, `tools/gpt-image/server.py`.
- 모델: 그 도구의 기본 모델(`gpt-image-2.6-sunburst`).
- 품질: **`quality: low`** (test0 도구 `server.py`의 기본값). medium·high·xhigh·max로 올리려면 먼저 사용자에게 묻는다(비용이 몇 배).
  - 참고: GUIDE.md의 용도별 추천(초안 low, 일반 삽화 medium, 글자 많은 그림 high)은 추천일 뿐 기본값이 아니다.
- 크기: 가로 `1536x1024`, 정사각 `1024x1024` (가이드 크기 표 기준).
- 이미 통과한 이미지는 같은 내용으로 다시 만들지 않는다(비용).
- 그림 안에 글자·숫자·로고·워터마크·사람 얼굴 금지, 인주색(#C43F15) 포인트는 한 곳만. 위반이면 다시 생성(슬롯당 최대 3회).
- 결과물: `assets/img/<slot>.webp` + `data/images.json`의 `slots` 목록.
- OpenAI 키는 "기본 클라우드 환경"의 네트워크 비밀값에만 있다. 키가 없는 환경에서는 그 환경으로 새 세션을 열어 이미지 작업만 맡긴다.

## 참고: 47플랫폼 SACHIL AI 프로필 (사용자 요청으로 기억)
- 47플랫폼(SACHIL:47) = 사용자의 `kwonyujin119/test` 레포. 주소 https://sachil47.com → https://kwonyujin119.github.io/test/
- SACHIL AI = 47플랫폼 상단 "AI assistant" 탭의 AI 도우미. 메뉴에 첨부된 SOP·계획·교재를 근거로 답하고 근거 쪽을 바로 열어 줌. 서버(sachil47.com) 연결 시 Gemini로 스트리밍 답변, 미연결 시 검색 색인 안내 모드.
- 프로필 이미지: `img/3d/ai-agent.webp` (256×256, https://kwonyujin119.github.io/test/img/3d/ai-agent.webp). 사본: 이 레포 `docs/ref/sachil-ai-agent.webp`.
  - 모습: 남색 둥근 사각형 테두리 안의 로봇 소방관. 흰 헬멧에 하늘색으로 빛나는 눈, 헤드셋, 노란 방화복, 무전기, 머리 위 경광등.
- 공마일에 AI 기능을 넣을 때는 새로 만들기보다 SACHIL AI 서버와 이 프로필을 재사용하는 방향을 먼저 검토한다.

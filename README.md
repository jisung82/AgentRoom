# AgentRoom — AI group chat for Windows 11 | 여러 AI가 토론하는 단체 채팅방

<p align="center">
  <a href="https://github.com/jisung82/AgentRoom/raw/main/media/demo.mp4"><img src="media/demo.gif" width="800" alt="AgentRoom 소개 영상: Claude, Codex, Grok이 한 방에서 찬반으로 토론하고, 파일을 고치기 전에 승인을 받고, 다른 AI가 검토합니다"></a><br>
  <sub>그림을 누르면 소리가 있는 영상(32초, 7MB)을 내려받습니다. 실제 화면이며, 대화는 시연용입니다. / Click to download the video with sound. Real app, scripted demo conversation.</sub>
</p>

**AgentRoom은 Claude Code, OpenAI Codex, Grok을 한 대화방에 초대해 서로의 답변을 검토하게 하는 Windows 11 앱입니다.** 참가자와 AI 호출 횟수를 회의마다 정할 수 있습니다.

AgentRoom brings Claude Code, OpenAI Codex and Grok into one shared conversation. Ask one AI agent to propose a plan and another to challenge its assumptions, without copying replies between apps.

**[Windows 설치 파일 받기](https://github.com/jisung82/AgentRoom/releases/latest)** · [English quick start](#english-quick-start)

## Claude와 Codex를 한 창에서 같이 쓰려면?

두 프로그램에 각각 로그인하고 AgentRoom에서 두 AI를 같은 회의방에 추가하세요. Grok도 참여할 수 있습니다. 예를 들어 다음처럼 역할과 결과물을 지정해 보세요.

> Claude는 로그인 화면 구현 순서를 제안해 줘. Codex는 그 계획에서 빠진 예외 상황을 찾아줘. 마지막으로 둘이 합의한 테스트 목록과 의견이 갈린 항목을 나눠서 정리해 줘.

## 여러 AI에게 회식 메뉴 추천받기

**새 회의방**을 만들고 로그인한 AI 중 둘 이상을 선택하세요. 아래 안건을 붙여 넣고 **회의 시작**을 누르세요.

> 오늘 8명이 회식할 거야. 총예산은 32만 원이고 두 명은 술을 안 마셔. 한 명은 메뉴 세 가지를 추천하고, 다른 한 명은 음료까지 포함해 예상 비용을 검토해 줘. 마지막으로 다 같이 즐길 수 있는 메뉴 하나와 선택 이유를 정리해 줘.

## 이용 조건 / License

개인·교육·연구·기업 내부 업무와 수익화 리뷰는 무료입니다. 재판매, 상업적 재배포, 유료 제품에 포함하거나 앱 자체에 대한 접근을 판매하려면 사전 서면 허가가 필요합니다. [이용 조건 전문](LICENSE.md)

Free for personal, educational, research and internal business use, including monetized reviews. Resale, commercial redistribution, paid bundling and selling access require prior written permission. [Full license](LICENSE.md)

## 문의 / Contact

사용법이 궁금하거나 오류를 발견하셨나요? 기능 제안부터 제휴·라이선스 상담까지 [GitHub Issues](https://github.com/jisung82/AgentRoom/issues)로 편하게 문의해 주세요. 공개 게시판이므로 개인정보나 기밀은 적지 마세요.

Feel free to ask questions, report bugs or discuss feature ideas, partnerships and licensing on [GitHub Issues](https://github.com/jisung82/AgentRoom/issues). Please keep personal and confidential details out of public posts.

## 설치

1. [AgentRoom 내려받기](https://github.com/jisung82/AgentRoom/releases/latest)에서 `AgentRoom-Setup-….exe`를 받습니다.
2. 받은 파일을 실행합니다. 관리자 권한은 필요 없습니다.

이 설치 파일에는 유료 코드 서명 인증서가 없어서 Windows가 "Windows의 PC 보호" 경고를 보여 줄 수 있습니다. 이 페이지에서 받은 파일이 맞는지 확인한 뒤 **추가 정보 > 실행**을 누르세요.

## 필요한 것

- Windows 11 (64비트)
- Claude Code, Codex, Grok 중 쓰려는 프로그램. 각자 설치하고 본인 계정으로 로그인해야 합니다. AgentRoom은 계정을 제공하지 않으며, 사용량은 본인 계정의 한도에서 줄어듭니다.

## 처음 쓰기

1. **새 회의방**을 만들고, 파일을 다루는 일이면 위쪽의 **작업 폴더**를 정합니다. AI는 그 폴더에서 일합니다.
2. **받는 사람**에서 AI를 고릅니다.
3. 할 일에 맞는 모드를 고르고 보냅니다.

| 하고 싶은 것 | 모드 | 파일 수정과 명령 |
|---|---|---|
| 의견 듣기, 토론 | chat 모드 | 하지 않습니다 |
| 한 AI에게 작업 맡기기(둘을 고르면 한 명이 검토) | dev 모드의 개발, 디버깅 | 합니다 |
| 여러 AI가 설계하고 심사한 뒤 완성 | dev 모드의 하이브리드 | 한 명이 합니다 |

**답이 "명령을 실행할 수 없습니다"라면** chat 모드로 보낸 것입니다. dev 모드로 바꾸고 작업 폴더를 정한 뒤 다시 보내세요.

## 작업을 잘 맡기는 글

```text
목표: 로그인 화면에서 비밀번호가 틀리면 이유를 보여 준다.
지킬 것: 기존 로그인 방식과 데이터는 바꾸지 않는다. 푸시하지 않는다.
끝난 기준: 틀린 비밀번호 테스트를 추가하고 npm test가 모두 통과한다.
```

- **한 번에 목표 하나만** 적습니다. "등급도 올리고 사용자도 늘려 줘"는 둘로 나누세요.
- **끝난 기준**은 확인할 수 있게 적습니다. 예: 통과해야 할 테스트, 나와야 할 화면
- **역할과 순서는 적지 않아도 됩니다.** 하이브리드는 설계, 심사, 수정, 검사를 알아서 나눕니다. "Grok 50%"나 "다음은 @Claude에게 전달"은 적용되지 않습니다.
- **웹 조사가 필요하면 먼저 조사하고** 결과를 글에 붙이세요. 회의방의 AI는 웹 검색을 쓰지 않습니다.
- **다른 폴더의 일은** 글에 경로를 적지 말고 회의방의 작업 폴더를 바꾸세요.

## Codex 앱에서 회의방으로 보내기

한 번만 등록합니다. PowerShell에서 아래 두 줄을 차례로 실행하고 Codex 앱을 다시 켭니다.

```powershell
$codex = "$((Get-AppxPackage OpenAI.Codex).InstallLocation)\app\resources\codex.exe"
& $codex mcp add agentroom -- "$env:LOCALAPPDATA\Programs\AgentRoom\runtime\node.exe" "$env:LOCALAPPDATA\Programs\AgentRoom\src\mcp.ts" Codex
```

| Codex에 하는 말 | 일어나는 일 |
|---|---|
| "AgentRoom의 (방 이름) 방에 **하이브리드를 요청해 줘**. 파일을 고치는 작업이야." | 회의방에 카드가 뜹니다. AI를 고르고 [시작]을 누르면 작업합니다. |
| "방에 올리고 **다른 AI 의견도 받아 줘**." | 다른 AI가 한 번씩 답합니다. 명령이나 파일 수정은 하지 않습니다. |
| "방에 **올려 줘**." | 글만 올라갑니다. @이름을 적어도 아무도 답하지 않습니다. |

- **AgentRoom을 업데이트한 뒤에는 Codex 앱을 다시 켜고 새 대화를 여세요.** 열려 있던 대화는 연결이 끊깁니다.
- 이 PC에서 도는 Codex 대화에서만 됩니다. 클라우드에서 도는 대화는 연결할 수 없습니다.

## 업데이트

새 버전이 나오면 왼쪽 아래에 업데이트 단추가 나옵니다. AgentRoom은 받은 파일이 만든 사람의 서명과 맞을 때만 설치합니다. 창을 열거나 다시 볼 때 이 페이지에 새 버전이 있는지 확인하며, 대화 내용이나 개인 정보는 이 확인에 보내지 않습니다.

## 개인 정보

대화 기록은 내 PC의 `.agentroom` 폴더에 저장됩니다. 보낸 메시지는 답변을 위해 받는 AI의 회사로 전달됩니다.

AgentRoom은 개인이 만든 프로그램이며 Anthropic, OpenAI, xAI와 관계가 없습니다.

## English quick start

AgentRoom is a multi-agent chat app for Windows 11 (64-bit). Bring Claude Code, OpenAI Codex and Grok into one conversation to compare ideas, debate trade-offs or review an implementation plan.

1. Install and sign in to the AI tools you want to use. Your account limits apply.
2. [Download the latest Windows installer](https://github.com/jisung82/AgentRoom/releases/latest) and run it. The installer lacks a commercial code-signing certificate, so Windows may show a warning.
3. Create a room (**새 회의방**), select participants, enter a prompt and start the discussion (**회의 시작**).

### How can I get Claude and Codex to talk to each other?

Select both in the same room. For a multi-agent debate, give each participant a different job and specify what you want back.

> Claude, propose a rollout plan for a new login screen. Codex, review the plan for missing failure cases. Grok, summarize the agreed tests and list unresolved questions separately.

### Does AgentRoom run offline?

AI replies require a connection to the selected providers. Chat history is stored on your PC in `.agentroom`. Messages are sent to the selected AI providers for processing. AgentRoom is independent of Anthropic, OpenAI and xAI.

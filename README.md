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

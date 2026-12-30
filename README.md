# AgentRoom — Claude Code, Codex, Grok을 한 창에 모은 AI 회의실

Windows 11에서 여러 AI에게 같은 질문을 던지고, 서로의 의견을 검토하게 해 보세요. 회의방마다 참가자를 선택하고 AI 호출 횟수를 제한할 수 있습니다.

**[Windows 설치 파일 받기](https://github.com/jisung82/AgentRoom/releases/latest)** · [English quick start](#english-quick-start)

## 첫 회의 열기

**새 회의방**을 만들고 로그인한 AI 중 둘 이상을 선택하세요. 아래 안건을 붙여 넣고 **회의 시작**을 누르세요.

> 오늘 8명이 회식할 거야. 총예산은 32만 원이고 두 명은 술을 안 마셔. 한 명은 메뉴 세 가지를 추천하고, 다른 한 명은 음료까지 포함해 예상 비용을 검토해 줘. 마지막으로 다 같이 즐길 수 있는 메뉴 하나와 선택 이유를 정리해 줘.

개발 계획을 검토할 때는 **“한 명은 구현 순서를 제안하고 다른 한 명은 빠진 테스트를 찾아줘”**처럼 역할을 나눠 보세요.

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

Chat history is stored on your PC in `.agentroom`. Messages are sent to the selected AI providers for processing. AgentRoom is independent of Anthropic, OpenAI and xAI.

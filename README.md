<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="On Your Times — All Your Moments Fit to Print. 사진 한 장을 신문 1면 기사로 만들어 주는 앱. 01 사진, 02 취재 메모, 03 1면 완성.">
</p>

<p align="center">
  오늘 찍은 사진 몇 장과 짧은 취재 메모를 넣으면, 편집국이 기사를 쓰고 진짜 신문 1면처럼 짜 드립니다.<br>
  사진은 AI로 다시 그리지 않고 그대로 쓰며, 기사에 들어가는 사실은 내가 적은 메모에서만 가져옵니다.
</p>

> **[App Store에서 받기](https://apps.apple.com/kr/app/on-your-times/id6832809731)** · 2026년 12월 23일에 출시했어요. 아이폰(iOS 16.4 이상)에서 쓸 수 있고, 매달 기사 3건은 무료예요.
>
> 이 저장소는 앱을 소개하는 곳이고, 앱의 소스 코드는 비공개 저장소에서 개발하고 있어요.

## 이렇게 생겼어요

<p align="center">
  <img src="./assets/readme/showcase.png" width="100%" alt="앱 화면 시안 네 장: 사진·취재 메모·1면 완성 세 단계를 안내하는 첫 화면, 흑백 하프톤 사진과 기사가 놓인 지면 미리보기, 누가·어디서·무슨 일·한마디를 적는 취재 수첩, 기사 작성 중 화면">
</p>

<p align="center"><sub>화면 시안이에요. 시안 속 사진과 이름은 예시예요.</sub></p>

- **사진** — 오늘의 장면을 1~4장 고릅니다. 첫 장이 1면 톱 사진이 됩니다.
- **취재 메모** — 누가, 어디서, 무슨 일이 있었는지, 그 순간 한마디를 적습니다. 사진에 위치 정보가 있으면 미리 채워 둡니다.
- **1면 완성** — 기사를 쓰고 지면으로 조판합니다. 지면 형식은 정통 일간지, 1990년대, 스포츠지 세 가지이고, 사진은 신문 망점·흑백 보도사진·원본 중에서 고릅니다.
- **저장** — 인스타용(4:5)과 인쇄용(A4)으로 저장합니다.

## 기사는 이렇게 만들어져요

<p align="center">
  <img src="./assets/readme/workflow.svg" width="100%" alt="앱이 사진 축소본과 취재 메모를 서버로 보내면, Cloudflare Workers 서버가 Claude Haiku 5.5에 기사 작성을 요청하고, 앱이 받은 기사를 신문 지면으로 조판합니다.">
</p>

- 모델은 문체만 바꿉니다. 사실은 취재 메모와 사진의 촬영 정보(시각·장소)에서만 가져옵니다.
- AI 키는 서버에만 두고 앱에는 넣지 않습니다.
- 지면은 앱 안에서 Skia로 조판합니다.

## 만든 방식

- **앱:** Expo, React Native, TypeScript, Skia
- **기사 작성 서버:** Cloudflare Workers + Claude Haiku 5.5
- **글꼴:** 제호는 [Chomsky](https://github.com/ctrlcctrlv/chomsky), 본문은 나눔명조·나눔고딕 (모두 SIL Open Font License 1.1)

---

<sub>이 저장소의 그림과 문구는 On Your Times 제작자에게 저작권이 있어요.</sub>

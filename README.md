<p align="center">
  <br>
  <a href="https://github.com/pinnyangdev/lubit-engine">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/public/lubit-logo-dark-mode.webp">
      <source media="(prefers-color-scheme: light)" srcset="docs/public/lubit-logo-light-mode.webp">
      <img src="docs/public/lubit-logo-light-mode.webp" alt="Lubit Engine" width="500">
    </picture>
  </a>
</p>

<h1 align="center">Lubit Engine</h1>
<p align="center">내 PC에서 여는 가장 쉬운 마인크래프트 서버</p>

<p align="center">
  <a href="package.json">
    <img src="https://img.shields.io/badge/version-0.5.3--2-green.svg" alt="Version">
  </a>
  <a href="https://discord.gg/3tpscUy32u">
    <img src="https://img.shields.io/discord/1558718330611703828?logo=discord" alt="Discord">
  </a>
  <a href="https://github.com/pinnyangdev/lubit-engine/commits/main">
    <img src="https://img.shields.io/github/last-commit/pinnyangdev/lubit-engine" alt="GitHub last commit">
  </a>
  <a href="https://github.com/pinnyangdev/lubit-engine/graphs/commit-activity">
    <img src="https://img.shields.io/github/commit-activity/w/pinnyangdev/lubit-engine" alt="GitHub commit activity">
  </a>
</p>

## 소개

루빗 엔진은 마인크래프트 서버를 켜고 관리하는 데스크톱 프로그램입니다.
서버를 만들 때 필요한 파일과 자바를 알아서 준비하고, 포트포워딩 없이 친구가 접속할 수 있는 주소를 만들어 줍니다.

- 다운로드: <https://lubit.kr/engine>
- 요금제: <https://store.lubit.kr/>
- 홈페이지: <https://lubit.kr>

## 주요 기능

- **간편 생성** — 이름과 버전을 고르면 필요한 파일과 자바를 자동으로 준비합니다.
- **자동 자바 준비** — 서버와 모드가 요구하는 버전에 맞는 자바가 없으면 Adoptium JRE를 내려받아 설치합니다.
- **중계 접속** — 포트포워딩 없이 공유할 수 있는 주소를 만듭니다. 중계 서버를 거치므로 내 PC의 IP가 드러나지 않고, 몰려드는 트래픽은 중계 단계에서 먼저 막습니다.
- **원격 제어** — 집 밖에서도 서버 상태를 보고 켜고 끌 수 있습니다.
- **콘솔 · 로그** — 실행 화면과 로그를 실시간으로 보여 줍니다.
- **오류 원인 분석** — 콘솔 로그를 읽고 서버가 왜 멈췄는지 짚어 줍니다.
- **백업 · 되돌리기** — 수동·자동 백업을 만들고, 백업해 둔 시점으로 서버를 되돌립니다.
- **자동화** — 자주 하는 일을 정해 두면 구동기가 알아서 처리합니다. 자동 재시작도 들어 있습니다.
- **플러그인 · 모드 · 모드팩** — 서버 종류에 맞는 플러그인과 모드를 설치하고 모드팩 서버를 열 수 있습니다.
- **얼리 액세스** — Pro 등급은 마인크래프트 스냅샷 버전을 목록에서 골라 내려받고 사용할 수 있습니다.

## 서버 종류

| 종류 | 설명 |
| --- | --- |
| 바닐라 | 마인크래프트 기본 서버 |
| Paper · Purpur | 플러그인을 쓰는 서버 |
| Fabric · Quilt · Forge · NeoForge | 모드를 쓰는 서버 |
| Velocity | 여러 서버를 잇는 프록시 |
| Bedrock | 베드락 전용 서버 |
| Arclight · Cardboard | 플러그인과 모드를 함께 쓰는 서버 |
| 모드팩 | 모드팩 파일로 만드는 서버 |

## 요금제

서버 수, 동시 실행 서버 수, 중계 접속 인원은 등급과 상관없이 제한이 없습니다.

| | 무료 | Lubit Plus | Lubit Pro |
| --- | --- | --- | --- |
| 가격 | 무료 | 30,000원 · 1회 결제 | 12,000원 · 31일 이용 |
| 중계 월 트래픽 | 50GB | 150GB | 250GB |
| 디도스 방어 트래픽 | 50GB | 150GB | 250GB |
| 오류 자동 분석 | 하루 20번 | 하루 300번 | 하루 500번 |
| 램 지원 | — | — | +1GB |
| 클라우드 백업 | — | 10GB | 100GB |
| 얼리 액세스 (스냅샷) | — | — | 지원 |
| 1:1 기술 지원 | — | — | 신청 가능 |

Pro 는 31일 이용이고 자동 결제가 없습니다.

## 사용 순서

1. [다운로드](https://lubit.kr/engine)에서 설치 파일을 받아 실행합니다.
2. 구동기를 열고 서버 이름과 버전을 고릅니다.
3. 서버를 시작하고, 만들어진 주소를 복사해 친구에게 알려 줍니다.

## 개발

Rust(Tauri 2)로 만든 구동기와 웹 UI, Electron 기반 콘솔로 구성되어 있습니다.

### 요구 사항

- Windows 10 이상 (x64)
- Rust 1.77 이상
- Node.js

### 실행

```bash
cargo run -p engine-design

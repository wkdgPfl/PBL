# ERC-3009 토큰 프로젝트

## 프로젝트 개요

EIP-712 서명 기반 가스리스 전송을 지원하는 ERC-3009 토큰 구현 및 테스트 앱.

## 기술 스택

- Solidity 0.8.20
- Hardhat + Ethers.js v6
- TypeScript
- OpenZeppelin Contracts 5.x
- Node.js 20

## 주요 명령어

- 컴파일: `npx hardhat compile`
- 테스트: `npx hardhat test`
- 로컬 노드 실행: `npx hardhat node`
- 배포 (로컬): `npx hardhat run scripts/deploy.ts --network localhost`

## 디렉토리 구조

- `contracts/` — Solidity 컨트랙트
- `test/` — Hardhat 테스트
- `scripts/` — 배포 스크립트
- `frontend/` — 테스트용 웹 UI

## 코딩 규칙

- 변수명: camelCase
- 이벤트명: PascalCase
- 주석: 한국어로 작성
- 커밋 메시지: `[타입] 내용` 형식 (feat / fix / test / docs)
- 함수마다 NatSpec 주석 필수

## 보안 규칙

- 외부 호출 전 nonce 검증 필수
- ecrecover 결과 zero-address 체크 필수
- validAfter / validBefore 시간 범위 검증 필수
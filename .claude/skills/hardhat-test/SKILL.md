---
name: hardhat-test
description: |
  스마트컨트랙트 테스트, Hardhat 테스트 파일 작성, 테스트 케이스 추가를 요청할 때 사용합니다.
---

# Hardhat 테스트 작성 규칙

## 구조

- describe 블록: 컨트랙트 이름 또는 함수명
- it 블록: "should + 기대 동작" 형식으로 작성
- beforeEach: 공통 setup (배포, 서명 준비)

## ERC-3009 테스트 필수 항목

1. 정상 transferWithAuthorization 실행
2. 만료된 서명 거부 (validBefore 초과)
3. 미래 서명 거부 (validAfter 미도달)
4. nonce 재사용 거부
5. 잘못된 서명자 거부
6. receiveWithAuthorization caller 검증

## 코드 스타일

- TypeScript 사용
- ethers.js v6 기준
- 모든 테스트에 한국어 주석 포함
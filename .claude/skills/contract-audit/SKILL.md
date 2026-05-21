---
name: contract-audit
description: |
  Solidity 스마트컨트랙트 보안 감사, 취약점 검토, 코드 리뷰를 요청할 때 사용합니다.
  ERC-3009, EIP-712, OpenZeppelin 관련 컨트랙트에 자동으로 적용됩니다.
---

# 스마트컨트랙트 보안 감사

대상 파일을 읽고 아래 순서대로 점검하세요.

## 1. 서명 검증

- [ ] ecrecover 결과가 zero-address인지 확인
- [ ] EIP-712 도메인 분리자(domain separator) 올바르게 구성
- [ ] nonce 재사용 방지 로직

## 2. 타임스탬프 검증

- [ ] validAfter: block.timestamp >= validAfter
- [ ] validBefore: block.timestamp < validBefore
- [ ] 시간 조작 가능성 (miner manipulation)

## 3. 접근 제어

- [ ] onlyOwner / Role 기반 권한 누락 여부
- [ ] receiveWithAuthorization의 caller 검증 (msg.sender == to)

## 4. 공통 취약점

- [ ] 재진입 공격 (reentrancy)
- [ ] 정수 오버플로우 (Solidity 0.8+ 자동 방지이나 unchecked 블록 확인)
- [ ] 민감 정보 하드코딩

## 결과 형식

각 항목을 [✅ OK / ⚠️ 경고 / 🚨 위험] 으로 표시하고 수정 방안을 제시하세요.
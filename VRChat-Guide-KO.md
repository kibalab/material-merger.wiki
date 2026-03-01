[English](VRChat-Guide) | [한국어](VRChat-Guide-KO) | [日本語](VRChat-Guide-JA)

# VRChat Guide

이 문서는 VRChat 아바타 프로젝트에서 Material Merger를 사용하는 방법을 설명합니다.

## NDMF 사용

### 2) 프로필 기반 자동화 전환

`MaterialMergeProfile` 인스펙터에서 NDMF 설정을 켭니다.

- `Enable merge in NDMF build`
- `Use temporary output folder` (기본 권장)

## NDMF 옵션 설명

| 옵션 | 설명 | 권장 |
| --- | --- | --- |
| Enable merge in NDMF build | NDMF 빌드 단계(Optimizing)에서 자동 병합 수행 | ON |
| Use temporary output folder | NDMF 임시 생성 폴더에 결과 저장 | ON |

## 동작 조건

NDMF 자동 병합은 아래 조건을 모두 만족해야 실행됩니다.

1. 빌드 대상 루트에 `MaterialMergeProfile` 존재
2. 프로필에서 `ndmfEnabled` 활성화
3. NDMF 패키지가 프로젝트에 설치되어 통합 플러그인이 활성화됨

조건 미충족 시 자동 병합은 스킵됩니다.

## 팁

1. 처음엔 Clone Apply로 안전하게 검증하고, 이후 워크플로우를 고정하세요.
2. 아바타별로 프로필을 분리해 두면 유지보수가 쉬워집니다.
3. 빌드 결과가 예상과 다르면 먼저 [Troubleshooting](Troubleshooting-KO)을 확인하세요.


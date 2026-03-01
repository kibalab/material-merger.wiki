# VRChat Guide

이 문서는 VRChat 아바타 프로젝트에서 Material Merger를 사용하는 방법을 설명합니다.

## 대상

- VRChat 아바타 최적화를 위해 머티리얼 병합을 적용하려는 사용자
- NDMF 빌드 파이프라인에서 자동 병합을 쓰려는 사용자

## 준비 사항

- VRChat SDK가 설치된 Unity 프로젝트
- NDMF 사용 시 `nadena.dev.ndmf` 패키지 설치
- 아바타 루트 GameObject에 `MaterialMergeProfile` 컴포넌트 추가

이미지 파일명: `images/vrchat/add-material-merge-profile.png`

![아바타 루트 오브젝트 Inspector에서 MaterialMergeProfile 컴포넌트를 추가한 화면](images/vrchat/add-material-merge-profile.png)

## 추천 워크플로우

### 1) 먼저 수동으로 플랜 확정

1. `K13A > Material Merger` 창 열기
2. 아바타 루트 지정 후 `Scan`
3. 그룹/프로퍼티 액션 조정
4. `Build & Apply`로 결과 검증

이미지 파일명: `images/vrchat/manual-plan-validation.png`

![VRChat 아바타 루트를 대상으로 Scan 후 그룹과 프로퍼티를 조정해 수동 검증하는 화면](images/vrchat/manual-plan-validation.png)

### 2) 프로필 기반 자동화 전환

`MaterialMergeProfile` 인스펙터에서 NDMF 설정을 켭니다.

- `Enable merge in NDMF build`
- `Use temporary output folder` (기본 권장)

이미지 파일명: `images/vrchat/ndmf-settings-on-profile.png`

![MaterialMergeProfile Inspector에서 NDMF 자동 병합 토글과 임시 출력 폴더 토글을 활성화한 화면](images/vrchat/ndmf-settings-on-profile.png)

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

이미지 파일명: `images/vrchat/ndmf-build-log-or-result.png`

![NDMF 빌드 시 Material Merger 단계가 실행되고 결과 에셋이 생성된 것을 확인할 수 있는 화면](images/vrchat/ndmf-build-log-or-result.png)

## VRChat 사용자 팁

1. 처음엔 Clone Apply로 안전하게 검증하고, 이후 워크플로우를 고정하세요.
2. 아바타별로 프로필을 분리해 두면 유지보수가 쉬워집니다.
3. 빌드 결과가 예상과 다르면 먼저 [Troubleshooting](Troubleshooting)을 확인하세요.

<img width="1920" alt="MaterialMerger" src="https://github.com/user-attachments/assets/8059d0b4-048e-4d23-97d3-e9c07c079d74" />

# Welcome to Material Merger Wiki

Material Merger는 Unity에서 여러 머티리얼/텍스처를 **계획적으로 병합**해 아틀라스 기반으로 정리하는 에디터 도구입니다.

- Unity 일반 프로젝트에서 머티리얼 정리와 관리 단순화에 사용할 수 있습니다.
- VRChat 아바타 프로젝트에서는 NDMF 연동으로 빌드 시 자동 병합 흐름을 구성할 수 있습니다.

## 누구를 위한 문서인가요?

### Unity 사용자 (기본)

- 머티리얼 그룹 스캔
- 그룹별 머지 플랜 편집
- 아틀라스 생성 + 씬 적용

먼저 [Unity Quick Start](Unity-Quick-Start)를 읽는 것을 권장합니다.

### VRChat 사용자 (별도 가이드)

VRChat에서 바로 적용 가능한 절차는 [VRChat Guide](VRChat-Guide)에 정리되어 있습니다.

- `MaterialMergeProfile` 컴포넌트 기반 설정
- NDMF 자동 병합 옵션
- 빌드 단계에서의 동작 방식

## 빠른 링크

1. [Installation](Installation)
2. [Unity Quick Start](Unity-Quick-Start)
3. [Material Plan Guide](Material-Plan-Guide)
4. [VRChat Guide](VRChat-Guide)
5. [Troubleshooting](Troubleshooting)
6. [Screenshot Checklist](Screenshot-Checklist)

## 핵심 개념

| 개념 | 설명 |
| --- | --- |
| Root | 스캔/적용 대상 GameObject 루트 |
| Material Plan(Group) | 같은 기준(셰이더/키워드/렌더큐/투명도)으로 묶인 머티리얼 그룹 |
| Property Action | 각 셰이더 프로퍼티에 대해 아틀라싱/굽기/리셋 여부를 지정하는 규칙 |
| Build & Apply | 아틀라스/머티리얼/메시 에셋 생성 후 씬 렌더러에 반영 |

## 도구 열기

- Unity 메뉴: `K13A > Material Merger`
- UI 언어: 한국어 / English / 日本語 전환 지원

## 이미지 삽입 위치

### 1) 메인 창 전체 구성

파일명: `images/welcome/window-overview.png`

![Material Merger 메인 창에서 Root 필드, Scan 버튼, Build & Apply 버튼, 그룹 목록이 함께 보이는 전체 화면](images/welcome/window-overview.png)

### 2) 스캔 후 그룹 목록 예시

파일명: `images/welcome/scan-result-groups.png`

![Scan 실행 후 Material Plan 그룹이 여러 개 생성되어 Page와 MultiMat 정보가 표시되는 화면](images/welcome/scan-result-groups.png)

### 3) 빌드 확인 창 예시

파일명: `images/welcome/build-confirmation.png`

![Build & Apply 실행 직전 Confirm 창에서 실행 대상 그룹과 스킵 대상 그룹이 함께 표시되는 화면](images/welcome/build-confirmation.png)

> 참고: 문서는 현재 패키지 소스 기준으로 작성되었습니다.

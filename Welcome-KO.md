<img width="1920" alt="MaterialMerger" src="https://github.com/user-attachments/assets/8059d0b4-048e-4d23-97d3-e9c07c079d74" />

# Welcome to Material Merger Wiki

[English](Welcome) | [한국어](Welcome-KO) | [日本語](Welcome-JA)

Material Merger는 Unity에서 여러 머티리얼/텍스처를 **계획적으로 병합**해 아틀라스 기반으로 정리하는 에디터 도구입니다.

- Unity 일반 프로젝트에서 머티리얼 정리와 관리 단순화에 사용할 수 있습니다.
- VRChat 아바타 프로젝트에서는 NDMF 연동으로 빌드 시 자동 병합 흐름을 구성할 수 있습니다.

## 누구를 위한 문서인가요?

### Unity 사용자 (기본)

- 머티리얼 그룹 스캔
- 그룹별 머지 플랜 편집
- 아틀라스 생성 + 씬 적용

먼저 [Unity Quick Start](Unity-Quick-Start-KO)를 읽는 것을 권장합니다.

### VRChat 사용자 (별도 가이드)

VRChat에서 바로 적용 가능한 절차는 [VRChat Guide](VRChat-Guide-KO)에 정리되어 있습니다.

- `MaterialMergeProfile` 컴포넌트 기반 설정
- NDMF 자동 병합 옵션
- 빌드 단계에서의 동작 방식

## 빠른 링크

1. [Installation](Installation-KO)
2. [Unity Quick Start](Unity-Quick-Start-KO)
3. [Material Plan Guide](Material-Plan-Guide-KO)
4. [VRChat Guide](VRChat-Guide-KO)
5. [Troubleshooting](Troubleshooting-KO)
6. [Screenshot Checklist](Screenshot-Checklist-KO)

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
<img width="1174" src="https://github.com/user-attachments/assets/2df205ae-0e29-404a-8086-498f5fbdd4cf" />

### 2) 스캔 후 그룹 목록 예시
<img width="1171" src="https://github.com/user-attachments/assets/ca9c667c-f48b-4e0e-a05c-25e60de529fb" />


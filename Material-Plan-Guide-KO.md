[English](Material-Plan-Guide) | [한국어](Material-Plan-Guide-KO) | [日本語](Material-Plan-Guide-JA)

# Material Plan Guide

이 문서는 스캔 결과(Material Plan)와 프로퍼티 액션의 의미를 설명합니다.

<img width="1465" src="https://github.com/user-attachments/assets/d76d8429-e8a5-4588-9abc-d3934699a5cf" />

## 그룹이 나뉘는 기준

한 그룹은 기본적으로 **셰이더** 기준이며, 옵션에 따라 추가 분리됩니다.

- Shader (항상)
- Shader Keywords (`Group by Keywords`)
- RenderQueue (`Group by RenderQueue`)
- Opaque/Transparent (`Split Opaque/Transparent`)

## 그룹 헤더 읽는 법

- 체크박스: 이 그룹을 빌드 대상으로 포함
- `Page`: 해당 그룹에서 생성될 아틀라스 페이지 수
- `MultiMat N`: 같은 렌더러에서 그룹 내 서로 다른 머티리얼을 함께 쓰는 경우(일부 스킵 가능)
- `Single`: 머티리얼 1개 그룹(병합 필요 없음)

## 그룹 목록 기능

- `Expand/Collapse All`
- `Enable/Disable All`
- 드래그 핸들(`::`)로 순서 변경
- 그룹을 다른 그룹 위로 드롭하면 플랜 병합

## 프로퍼티 테이블

열 의미:

- `Property`: 셰이더 프로퍼티 이름
- `Type`: Texture / Color / Float / Range / Vector
- `Action`: 수행할 작업
- `Target`: 굽기/곱 결과가 들어갈 텍스처 슬롯
- `Info`: 텍스처/값 차이 정보

## Bake Mode 요약

| 타입 | 가능한 모드 | 의미 |
| --- | --- | --- |
| Texture(TexEnv) | Texture Atlas(체크) | 텍스처 아틀라스에 포함 |
| Color | Reset / Bake Color / Multiply Color | 색상을 기본값 리셋 또는 텍스처로 굽기/곱 |
| Float, Range | Reset / Bake Scalar | 스칼라를 그레이 텍스처로 굽기 |
| Vector | Reset | 셰이더 기본값으로 리셋 |

## Diff Policy

| 정책 | 동작 |
| --- | --- |
| Stop if Unresolved | 미해결 차이가 있으면 해당 플랜 스킵 |
| Use First Material | 첫 번째 머티리얼 값을 기준으로 진행 |
| Use Sample Material | 지정한 샘플 머티리얼 값을 기준으로 진행 |

## 팁

1. 먼저 텍스처 프로퍼티만 정리하고 빌드합니다.
2. 이후 Color/Float/Range를 단계적으로 Bake 적용합니다.
3. 예상과 다른 출력이 나오면 `Info` 컬럼의 `diff:N`, `tex:N`, `ST:N` 값을 먼저 확인합니다.


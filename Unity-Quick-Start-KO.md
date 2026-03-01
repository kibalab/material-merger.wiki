[English](Unity-Quick-Start) | [한국어](Unity-Quick-Start-KO) | [日本語](Unity-Quick-Start-JA)

# Unity Quick Start

이 문서는 Unity 사용자를 위한 기본 작업 흐름을 설명합니다.

## 1. 창 열기

- 메뉴: `K13A > Material Merger`

<img width="221" src="https://github.com/user-attachments/assets/40c1c1f3-8303-413d-8259-6b1159113dc4" />

## 2. Root 지정

- `Root` 필드에 스캔/적용 대상 GameObject를 지정합니다.
- 일반적으로 캐릭터/프리팹의 최상위 루트를 사용합니다.

<img width="300" src="https://github.com/user-attachments/assets/01920dbb-6cba-4327-85aa-896eb7ccda52" />

## 3. Scan 실행

- `Scan` 버튼으로 루트 하위 렌더러/머티리얼을 분석합니다.
- 스캔 결과는 Material Plan(그룹) 목록으로 표시됩니다.

<img width="350" src="https://github.com/user-attachments/assets/72f875cb-4c7e-4082-b6aa-f1703b5dd5b4" />

## 4. 전역 설정 확인

`Global Settings`에서 주요 항목을 먼저 정합니다.

- Grouping Rules: `Group by Keywords`, `Group by RenderQueue`, `Split Opaque/Transparent`
- Application Method: `Clone Root on Apply`, `Deactivate Original Root`, `Keep Prefab on Clone`
- Atlas: `Atlas Size`, `Grid`, `Padding`
- Policy: `Unresolved Diff Policy`, 필요 시 `Sample Material`

<img width="685" src="https://github.com/user-attachments/assets/77582eb0-92da-4c0b-8818-7a56357d3385" />

## 5. 그룹별 플랜 조정

각 그룹에서 아래를 확인합니다.

- 그룹 활성/비활성
- Output Material Name
- 텍스처 프로퍼티 아틀라스 포함 여부
- 스칼라/색상 프로퍼티의 Bake Mode 및 Target 텍스처

자세한 의미는 [Material Plan Guide](Material-Plan-Guide-KO)를 참고하세요.

<img width="1468" src="https://github.com/user-attachments/assets/55df8a92-e494-4095-b59d-24d4e4b241e3" />

## 6. Build & Apply

1. `Build & Apply` 클릭
2. 확인 창에서 실행 대상/스킵 대상 검토
3. `Execute` 실행

완료 후 생성 로그 경로가 다이얼로그에 표시됩니다.

<img width="885" src="https://github.com/user-attachments/assets/b59bdc0a-b4f5-4649-9a2f-62eb4905bb2d" />

## 생성 결과(기본)

기본 출력 폴더는 `Assets/_Generated/MultiAtlas`입니다.

```text
Assets/_Generated/MultiAtlas/
  MultiAtlasLog_YYYYMMDD_HHMMSS.asset
  <PlanFolder>/
    <Property>.png
    <MergedMaterial>.mat
  _Meshes/
    <RemappedMesh>.asset
```

<img width="182" src="https://github.com/user-attachments/assets/69b93374-5529-4d5d-b2e0-56c317a0ae29" />

## 권장 시작 설정

- 처음에는 `Clone Root on Apply`를 켜고 테스트합니다.
- 품질/호환성 확인 후 Direct Apply(원본 직접 반영) 사용 여부를 결정합니다.


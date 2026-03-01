# Unity Quick Start

이 문서는 Unity 사용자를 위한 기본 작업 흐름을 설명합니다.

## 1. 창 열기

- 메뉴: `K13A > Material Merger`

이미지 파일명: `images/unity-quick-start/step1-open-window.png`

![Unity 메뉴에서 K13A 그리고 Material Merger를 클릭해 창을 여는 화면](images/unity-quick-start/step1-open-window.png)

## 2. Root 지정

- `Root` 필드에 스캔/적용 대상 GameObject를 지정합니다.
- 일반적으로 캐릭터/프리팹의 최상위 루트를 사용합니다.

이미지 파일명: `images/unity-quick-start/step2-select-root.png`

![Material Merger 창의 Root 필드에 대상 아바타 또는 오브젝트 루트를 지정한 화면](images/unity-quick-start/step2-select-root.png)

## 3. Scan 실행

- `Scan` 버튼으로 루트 하위 렌더러/머티리얼을 분석합니다.
- 스캔 결과는 Material Plan(그룹) 목록으로 표시됩니다.

이미지 파일명: `images/unity-quick-start/step3-scan-result.png`

![Scan 버튼 실행 후 그룹 목록이 채워지고 각 그룹의 Page 정보가 나타난 화면](images/unity-quick-start/step3-scan-result.png)

## 4. 전역 설정 확인

`Global Settings`에서 주요 항목을 먼저 정합니다.

- Grouping Rules: `Group by Keywords`, `Group by RenderQueue`, `Split Opaque/Transparent`
- Application Method: `Clone Root on Apply`, `Deactivate Original Root`, `Keep Prefab on Clone`
- Atlas: `Atlas Size`, `Grid`, `Padding`
- Policy: `Unresolved Diff Policy`, 필요 시 `Sample Material`

이미지 파일명: `images/unity-quick-start/step4-global-settings.png`

![Global Settings 영역에서 그룹 규칙, 적용 방식, Atlas, Policy 설정이 한 화면에 보이는 장면](images/unity-quick-start/step4-global-settings.png)

## 5. 그룹별 플랜 조정

각 그룹에서 아래를 확인합니다.

- 그룹 활성/비활성
- Output Material Name
- 텍스처 프로퍼티 아틀라스 포함 여부
- 스칼라/색상 프로퍼티의 Bake Mode 및 Target 텍스처

자세한 의미는 [Material Plan Guide](Material-Plan-Guide)를 참고하세요.

이미지 파일명: `images/unity-quick-start/step5-group-and-property-edit.png`

![한 그룹을 펼쳐서 프로퍼티 테이블에서 Action과 Target을 조정하는 화면](images/unity-quick-start/step5-group-and-property-edit.png)

## 6. Build & Apply

1. `Build & Apply` 클릭
2. 확인 창에서 실행 대상/스킵 대상 검토
3. `Execute` 실행

완료 후 생성 로그 경로가 다이얼로그에 표시됩니다.

이미지 파일명: `images/unity-quick-start/step6-build-confirm-and-complete.png`

![Build Confirmation 창과 완료 다이얼로그에서 로그 경로가 표시되는 화면](images/unity-quick-start/step6-build-confirm-and-complete.png)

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

이미지 파일명: `images/unity-quick-start/output-folder-structure.png`

![Project 창에서 Assets 하위 MultiAtlas 출력 폴더와 생성된 PNG MAT MESH LOG 에셋이 보이는 화면](images/unity-quick-start/output-folder-structure.png)

## 권장 시작 설정

- 처음에는 `Clone Root on Apply`를 켜고 테스트합니다.
- 품질/호환성 확인 후 Direct Apply(원본 직접 반영) 사용 여부를 결정합니다.

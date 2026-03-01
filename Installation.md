# Installation

## 요구 환경

- Unity `2022.3` 이상
- 패키지: `com.kibalab.materialmerger`
- VRChat 워크플로우 사용 시: VRChat SDK + NDMF(선택)

## 설치 방법

### 1) 이미 프로젝트에 포함된 경우

프로젝트에 `Packages/com.kibalab.materialmerger` 폴더가 있다면 설치가 완료된 상태입니다.

### 2) Unity Package Manager로 추가

`Window > Package Manager > + > Add package from disk...`에서 패키지의 `package.json`을 선택합니다.

예시 경로:

```text
F:\Unity\material-merger\Packages\com.kibalab.materialmerger\package.json
```

### 3) VRChat Creator Companion(VCC)로 추가 (VRChat 사용자)

- 레포지토리 등록: [https://vpm.kiba.red/vcc](https://vpm.kiba.red/vcc)
- 등록 후 패키지 목록에서 Material Merger를 프로젝트에 추가

## 설치 확인

1. Unity 메뉴에서 `K13A > Material Merger`가 보이는지 확인
2. 창이 열리고 `Scan`, `Build & Apply` 버튼이 보이는지 확인
3. 루트 오브젝트를 지정할 수 있으면 정상

## 이미지 삽입 위치

### 1) Package Manager에서 disk 패키지 추가

파일명: `images/installation/upm-add-from-disk.png`

![Unity Package Manager에서 Add package from disk를 선택하고 package.json을 지정하는 화면](images/installation/upm-add-from-disk.png)

### 2) VCC 레포지토리 등록 또는 패키지 추가

파일명: `images/installation/vcc-repo-or-package.png`

![VRChat Creator Companion에서 KIBA VPM 레포지토리를 추가하거나 Material Merger 패키지를 선택하는 화면](images/installation/vcc-repo-or-package.png)

### 3) 설치 후 Unity 메뉴 확인

파일명: `images/installation/unity-menu-k13a-material-merger.png`

![Unity 상단 메뉴에서 K13A 하위에 Material Merger 메뉴가 표시되는 화면](images/installation/unity-menu-k13a-material-merger.png)

## 다음 단계

- Unity 일반 사용: [Unity Quick Start](Unity-Quick-Start)
- VRChat 사용: [VRChat Guide](VRChat-Guide)

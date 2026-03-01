[English](Installation) | [한국어](Installation-KO) | [日本語](Installation-JA)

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

## 다음 단계

- Unity 일반 사용: [Unity Quick Start](Unity-Quick-Start-KO)
- VRChat 사용: [VRChat Guide](VRChat-Guide-KO)


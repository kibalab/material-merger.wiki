# Troubleshooting

## 자주 발생하는 문제

| 증상 | 원인 | 해결 방법 |
| --- | --- | --- |
| `Build & Apply` 버튼이 비활성화됨 | Root 미지정 또는 스캔 결과 없음 | Root 지정 후 `Scan` 실행 |
| `No scan results` | 스캔 데이터가 없음 | 먼저 `Scan` 수행 |
| `No enabled Material Plans` | 모든 그룹이 비활성화됨 | 그룹 체크박스 또는 `Enable All` 사용 |
| `Output folder` 관련 오류 | Assets 외부 폴더 선택 | `Assets/...` 하위로 다시 선택 |
| `Sample material is required...` | Diff Policy가 Sample인데 샘플 미지정 | Sample Material 지정 또는 정책 변경 |
| NDMF 자동 병합이 동작하지 않음 | Profile 없음/비활성 또는 NDMF 미설치 | 루트에 `MaterialMergeProfile` 추가 + NDMF 옵션 확인 |

## 결과가 이상할 때 점검 순서

1. 스캔을 다시 실행해 최신 상태 반영
2. 그룹별 `enabled` 상태 확인
3. 프로퍼티 `Action/Target` 설정 확인
4. Diff Policy 확인
5. 출력 폴더의 생성 결과와 로그 에셋 확인

## 로그 확인

- 툴 하단 `Log Console`에서 단계별 로그 확인
- 출력 폴더에 `MultiAtlasLog_*.asset` 생성

이미지 파일명: `images/troubleshooting/log-console.png`

![Material Merger 하단 Log Console에서 단계별 Info Warning Error 로그를 확인하는 화면](images/troubleshooting/log-console.png)

## 대표 오류 화면 예시

이미지 파일명: `images/troubleshooting/output-folder-error-dialog.png`

![출력 폴더를 Assets 바깥으로 선택했을 때 Assets 폴더 내부만 가능하다는 에러 다이얼로그 화면](images/troubleshooting/output-folder-error-dialog.png)

이미지 파일명: `images/troubleshooting/sample-material-warning.png`

![Diff Policy를 Sample Material로 설정했지만 샘플 머티리얼이 비어 있어 경고가 표시되는 화면](images/troubleshooting/sample-material-warning.png)

## 안전한 리셋 방법

1. 출력 폴더(`Assets/_Generated/MultiAtlas` 또는 사용자 지정 폴더) 정리
2. 대상 루트에서 다시 `Scan`
3. 최소 설정으로 `Build & Apply` 재검증

## 관련 문서

- [Unity Quick Start](Unity-Quick-Start)
- [Material Plan Guide](Material-Plan-Guide)
- [VRChat Guide](VRChat-Guide)

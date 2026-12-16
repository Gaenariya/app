# Flutter 앱 실습 모음

챕터별 Flutter 실습 앱을 모아 둔 저장소입니다. 4챕터는 저장소 맨 위에, 5챕터부터는 챕터별 폴더에 있습니다. 각각 독립된 Flutter 프로젝트라서 안드로이드 스튜디오에서 하나씩 열어 실행합니다.

| 폴더 | 챕터 | 앱 |
|---|---|---|
| 저장소 맨 위 (`lib/`, `android/` 등) | 4챕터 | 성격 유형(MBTI) 테스트 앱 |
| `chapter5_budongsan/` | 5챕터 | 부동산 지도 앱 (Google Maps + Firestore) |
| `chapter6_music/` | 6챕터 | 클래식 음악 플레이어 앱 |
| `chapter7_honeybee/` | 7챕터 | 취미 SNS 앱 「허니비」 |
| `data/chapter5_firestore/` | 5챕터 | Firestore로 가져올 데이터 백업 (`budongsan`, `wydmu17me`) |

## 실행 방법

```bash
cd chapter5_budongsan   # 실행할 챕터 폴더로 이동
flutter pub get
flutter run
```

## 직접 넣어야 하는 파일

보안 문제로 아래 파일은 저장소에 올리지 않습니다. 본인 Firebase 프로젝트에서 받아서 넣어 주세요.

- `android/app/google-services.json`
- `ios/Runner/GoogleService-Info.plist`
- 5챕터: `android/app/src/main/AndroidManifest.xml`의 `com.google.android.geo.API_KEY` 값에 Google Maps API 키 입력

Firebase 설정을 새로 만들려면 해당 챕터 폴더에서 다음을 실행합니다.

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

# APSSPMediationADOP

`ADOP` 미디에이션 어댑터 변경 이력

> **각 항목의 제목이 SPM 설치 시 입력하는 버전(태그)입니다.**
> SemVer 3자리 제약으로 어댑터 버전이 인코딩되어 발행됩니다. (`8.1.7.0` → `8010700.0.0`)

---

## 최소 요구사항

| 항목 | 요구 버전 |
|---|---|
| **APSSPSDK (코어)** | `3.4.0` 이상 |
| **iOS Deployment Target** | **`15.0` 이상** |
| Swift Tools | `5.9` 이상 |
| 네트워크 SDK | `GoogleMobileAds` |

**설치**

```swift
.package(url: "https://github.com/IGAWorksDev/ap-APSSPSDK-APSSPMediationADOPAdapter-SPM.git",
         exact: "13130000.0.2")
```

> `Other Linker Flags` 에 **`-ObjC`** 추가 필수. 미설정 시 어댑터가 런타임에 인식되지 않습니다.

---

> **iOS 15 전환 안내 (2026-12-07)**
> APSSPSDK 3.4.5 부터 최소 iOS 가 15.0 으로 변경되었습니다.
> - APSSPSDK **3.4.5+** 사용 시 → **`.0.2`** 태그를 선택하세요.
> - APSSPSDK **3.4.4 이하** 사용 시 → 기존 **`.0.0`** / **`.0.1`** 태그를 그대로 사용하세요.
> - 이후 신규 네트워크 SDK 버전은 **`.0.0`** 태그로 배포되며, iOS 15 이상을 요구합니다.


## 13130000.0.2

GoogleMobileAds `13.13.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 13130000.0.0

GoogleMobileAds `13.13.0` 대응
어댑터 버전 `13.13.0.0`
APSSPSDK `3.4.0` 이상

2026-11-24

## 13120000.0.2

GoogleMobileAds `13.12.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 13120000.0.0

GoogleMobileAds `13.12.0` 대응
어댑터 버전 `13.12.0.0`
APSSPSDK `3.4.0` 이상

2026-11-24

## 13110000.0.2

GoogleMobileAds `13.11.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 13110000.0.0

GoogleMobileAds `13.11.0` 대응
어댑터 버전 `13.11.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 13100000.0.2

GoogleMobileAds `13.10.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 13100000.0.0

GoogleMobileAds `13.10.0` 대응
어댑터 버전 `13.10.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 13090000.0.2

GoogleMobileAds `13.9.0` 대응 · SPM 개별 배포 시작
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 13090000.0.1

GoogleMobileAds `13.9.0` 대응
어댑터 버전 `13.9.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 13090000.0.0

GoogleMobileAds `13.9.0` 대응 · SPM 개별 배포 시작
어댑터 버전 `13.9.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 13080000.0.2

GoogleMobileAds `13.8.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 13080000.0.1

GoogleMobileAds `13.8.0` 대응
어댑터 버전 `13.8.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 13080000.0.0

GoogleMobileAds `13.8.0` 대응
어댑터 버전 `13.8.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 13070000.0.2

GoogleMobileAds `13.7.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 13070000.0.1

GoogleMobileAds `13.7.0` 대응
어댑터 버전 `13.7.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 13070000.0.0

GoogleMobileAds `13.7.0` 대응
어댑터 버전 `13.7.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 13060000.0.2

GoogleMobileAds `13.6.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 13060000.0.1

GoogleMobileAds `13.6.0` 대응
어댑터 버전 `13.6.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 13060000.0.0

GoogleMobileAds `13.6.0` 대응
어댑터 버전 `13.6.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 13050000.0.2

GoogleMobileAds `13.5.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 13050000.0.1

GoogleMobileAds `13.5.0` 대응
어댑터 버전 `13.5.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 13050000.0.0

GoogleMobileAds `13.5.0` 대응
어댑터 버전 `13.5.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 13040000.0.2

GoogleMobileAds `13.4.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 13040000.0.1

GoogleMobileAds `13.4.0` 대응
어댑터 버전 `13.4.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 13040000.0.0

GoogleMobileAds `13.4.0` 대응
어댑터 버전 `13.4.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 13030000.0.2

GoogleMobileAds `13.3.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 13030000.0.1

GoogleMobileAds `13.3.0` 대응
어댑터 버전 `13.3.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 13030000.0.0

GoogleMobileAds `13.3.0` 대응
어댑터 버전 `13.3.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 13020000.0.2

GoogleMobileAds `13.2.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 13020000.0.1

GoogleMobileAds `13.2.0` 대응
어댑터 버전 `13.2.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 13020000.0.0

GoogleMobileAds `13.2.0` 대응
어댑터 버전 `13.2.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 13010000.0.2

GoogleMobileAds `13.1.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 13010000.0.1

GoogleMobileAds `13.1.0` 대응
어댑터 버전 `13.1.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 13010000.0.0

GoogleMobileAds `13.1.0` 대응
어댑터 버전 `13.1.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 13000000.0.2

GoogleMobileAds `13.0.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 13000000.0.1

GoogleMobileAds `13.0.0` 대응
어댑터 버전 `13.0.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 13000000.0.0

GoogleMobileAds `13.0.0` 대응
어댑터 버전 `13.0.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 12140000.0.2

GoogleMobileAds `12.14.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 12140000.0.1

GoogleMobileAds `12.14.0` 대응
어댑터 버전 `12.14.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 12140000.0.0

GoogleMobileAds `12.14.0` 대응
어댑터 버전 `12.14.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 12130000.0.2

GoogleMobileAds `12.13.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 12130000.0.1

GoogleMobileAds `12.13.0` 대응
어댑터 버전 `12.13.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 12130000.0.0

GoogleMobileAds `12.13.0` 대응
어댑터 버전 `12.13.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 12120000.0.2

GoogleMobileAds `12.12.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 12120000.0.1

GoogleMobileAds `12.12.0` 대응
어댑터 버전 `12.12.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 12120000.0.0

GoogleMobileAds `12.12.0` 대응
어댑터 버전 `12.12.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 12110000.0.2

GoogleMobileAds `12.11.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 12110000.0.1

GoogleMobileAds `12.11.0` 대응
어댑터 버전 `12.11.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 12110000.0.0

GoogleMobileAds `12.11.0` 대응
어댑터 버전 `12.11.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 12100000.0.2

GoogleMobileAds `12.10.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 12100000.0.1

GoogleMobileAds `12.10.0` 대응
어댑터 버전 `12.10.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 12100000.0.0

GoogleMobileAds `12.10.0` 대응
어댑터 버전 `12.10.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31


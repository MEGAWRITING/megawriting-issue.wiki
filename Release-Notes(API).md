## 2.4.6
November 11, 2024

**Security Patch**
* 보고된 `CVE-2024-47764` 보안 취약점을 해결하였습니다. (Severity: Low)

**Something Trivial**

* 개발 환경을 개선하였습니다.

<br>

## 2.4.5
September 22, 2024

**Security Patch**

* 보고된 `CVE-2024-45590` 보안 취약점을 해결하였습니다. (Severity: High)
* 보고된 `CVE-2024-45296` 보안 취약점을 해결하였습니다. (Severity: High)
* 보고된 `CVE-2024-43796` 보안 취약점을 해결하였습니다. (Severity: Moderate)
* 보고된 `CVE-2024-43799` 보안 취약점을 해결하였습니다. (Severity: Moderate)
* 보고된 `CVE-2024-43800` 보안 취약점을 해결하였습니다. (Severity: Moderate)

<br>

## 2.4.4
September 8, 2024

**Something Trivial**

* 체계적이고 효율적인 서버 운용을 위한 서버 교체 작업을 수행하였습니다.

<br>

## 2.4.3
August 17, 2024

**Security Patch**

* 보고된 `CVE-2024-41818` 보안 취약점을 해결하였습니다. (Severity: High)

<br>

## 2.4.2
July 9, 2024

**New Features**

* 메시지 웹훅 API를 일부 개선하였습니다.

<br>

## 2.4.1
July 6, 2024

**New Features**

* 미확인 알림 개수 조회 API의 응답에서 최신 버전명 정보가 삭제되었습니다.

**Bug Fixes**

* 로그 조회 API에서 `CLASSROOM` 카테고리 로그의 상세 정보가 잘못 표기되는 오류를 해결하였습니다.
* 사소한 오류를 해결하였습니다.

<br>

## 2.4.0
July 4, 2024

**New Features**

* 과제(`assignment`) 관련 API가 추가되었습니다.
* 미확인 알림 개수 조회 API의 응답에 최신 버전명 정보가 추가되었습니다.
* 기타 사소한 개선을 이루었습니다.

<br>

## 2.3.3
June 17, 2024

**New Features**

* 개발 환경을 개선하였습니다.

**Security Patch**

* 보고된 `CVE-2024-4068` 보안 취약점을 해결하였습니다. (Severity: High)

<br>

## 2.3.2
June 13, 2024

**New Features**

* 보안 토큰 발급 API에서 보안 토큰 발급 시 혼동의 우려가 있는 문자(e.g. `I`와 `l`, `0`과 `O` 등)가 포함되지 않도록 하였습니다.

**Security Patch**

* 보고된 `CVE-2024-21512` 보안 취약점을 해결하였습니다. (Severity: High)

<br>

## 2.3.1
June 3, 2024

**Bug Fixes**

* 로그 조회 API에서 `CLASSROOM` 카테고리 로그의 상세 정보가 잘못 표기되는 오류를 해결하였습니다.

<br>

## 2.3.0
June 3, 2024

**New Features**

* 학급(`classroom`) 관련 API가 추가되었습니다.

**Security Patch**

* 보고된 `CVE-2024-21512` 보안 취약점을 해결하였습니다. (Severity: High)

<br> 

## 2.2.4
April 25, 2024

**New Features**

* `robots.txt`를 추가하여 불필요한 크롤링을 예방합니다.

**Security Patch**

* 보고된 `CVE-2024-21511` 보안 취약점을 해결하였습니다. (Severity: Critical)

<br>


## 2.2.3
April 13, 2024

**Security Patch**

* 보고된 `CVE-2024-21507` 보안 취약점을 해결하였습니다. (Severity: Moderate)
* 보고된 `CVE-2024-21508` 보안 취약점을 해결하였습니다. (Severity: Critical)
* 보고된 `CVE-2024-21509` 보안 취약점을 해결하였습니다. (Severity: Moderate)

<br>

## 2.2.2
April 1, 2024

**New Features**

* 구버전인 제1 버전 API가 만료되어 제거되었습니다.
* 기타 사소한 개선을 이루었습니다.

<br>

## 2.2.1
March 31, 2024

**Bug Fixes**

* (v2)아티클 목록 조회 API의 에러 응답에 존재하던 오타를 정정하였습니다.
* 사소한 오류들을 해결하고 서비스를 개선하였습니다.

**Security Patch**

* 보고된 `CVE-2024-29041` 보안 취약점을 해결하였습니다. (Severity: Moderate)

<br>

## 2.2.0
March 17, 2024

**New Features**

* (v2)아티클 게시 API와 (v2)아티클 수정 API, (v2)아티클 댓글 게시 API에서 파라미터의 글자수 제한이 적용됩니다.
* API 요청 시 응답 데이터가 압축되어 더 빠른 속도와 적은 데이터량을 소모합니다.
* 제1 버전 API가 `Deprecated` 단계에 도입했습니다. 4월 1일부로 삭제되어 사용할 수 없게 됩니다.

**Bug Fixes**

* (v2)아티클 댓글 게시 API에서 `body` 값에 빈 문자열을 담을 경우 파라미터 미충족 에러가 응답되는 오류를 해결하였습니다.

<br>

## 2.1.1
March 6, 2024

**Bug Fixes**

* (v2)회원 목록 조회 API에서 최근 활동 시각인 `recent`를 기준으로 정렬하여 조회할 경우, 회원 본인이거나 본인보다 낮은 등급의 회원이 아닌 회원을 가장 후순위로 정렬되도록 하였습니다.

<br>

## 2.1.0
March 5, 2024

**New Features**

* (v2)알림 생성 API와 (v2)알림 생성 내역 조회 API, (v2)알림 철회 API가 추가되었습니다.
* 알림의 코드 부여 방식을 개정하고, 기존 알림의 코드 또한 개정된 부여 방식에 따라 재부여하였습니다.
* (v2)회원 목록 조회 API의 응답에 조회된 회원의 최근 활동 시각을 추가하였습니다.
* (v2)회원 목록 조회 API 요청 시 특정 항목을 기준으로 정렬할 수 있도록 기능을 추가하였습니다.

<br>

## 2.0.2
February 8, 2024

**Bug Fixes**

* (v2)로그 조회 API에서 발생한 사소한 오류를 해결하였습니다.

<br>

## 2.0.1
February 2, 2024

**Bug Fixes**

* (v1)회원 정보 변경 API와 (v2)회원 정보 변경 API에서 회원의 아이디를 변경할 수 없는 오류를 해결하였습니다.

<br>

## 2.0.0
January 30, 2024

**New Features**

* PUT이나 DELETE와 같은 메소드와 Path 파리미터 등 RESTful한 요소들을 포함한 제2 버전의 API를 출시하였습니다.
* 기타 사소한 개선을 이루었습니다.

**Bug Fixes**

* (v1)업적 조회하기 API의 일부 에러 응답에 존재하던 오타를 해결하였습니다.

<br>

## 1.1.7
January 11, 2024

**New Features**

* 로그 가져오기 API 명세의 권한 관련 부분을 개정하였습니다.
* 기타 사소한 개선을 이루었습니다.

**Bug Fixes**

* 메시지 전송 웹훅 API에서 웹훅이 정상적으로 처리되지 않는 오류를 해결하였습니다.

<br>

## 1.1.6
January 10, 2024

**Bug Fixes**

* 연락처 조회 API에서 일부 적절한 요청에 권한 없음 에러 응답이 표출되는 오류를 해결하였습니다.
* 연락처 조회 API에서 발생하는 중대한 오류를 해결하였습니다.
* 영작문 링크 전송 요청 API에서 에러 응답이 표출될 때 발생하는 중대한 오류를 해결하였습니다.

<br>

## 1.1.5
January 10, 2024

**New Features**

* 개발 환경을 개선하였습니다.

**Bug Fixes**

* CI/CD 과정 내 더 이상 사용되지 않는(deprecated) 패키지를 현행되는 것으로 교체하였습니다.
* 로그 가져오기 API에서 `WRITING/SEND` 로그가 표출될 때 `mid` 항목이 누락되는 오류를 해결하였습니다.

<br>

## 1.1.4
December 27, 2023

**Bug Fixes**

* 날짜와 시간 정보 표출 시 잘못된 시간대가 적용되는 오류를 해결하였습니다.

<br>

## 1.1.3
December 24, 2023

**New Features**

* 쿠키(Cookie) 관련 설정을 구성하였습니다.
* 기타 사소한 개선을 이루었습니다.

**Bug Fixes**

* 사소한 오류들을 해결하고 서비스를 개선하였습니다.

<br>

## 1.1.2
December 24, 2023

**New Features**

* 세션 인증의 보안을 강화하기 위한 코드를 적용하였습니다.
* CI/CD 파이프라인을 구축하였습니다.
* 에러 핸들링 부분을 개선하였습니다.
* 기타 사소한 개선을 이루었습니다.

**Bug Fixes**

* 모든 API를 전수조사하여 수십 개의 오류들을 탐지하고 이를 해결하였습니다.

<br>

## 1.1.1
November 19, 2023

첫 릴리즈 버전입니다!
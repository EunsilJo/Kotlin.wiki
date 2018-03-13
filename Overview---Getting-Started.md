# Overview
## Kotlin for Android

1. 호환성
* JDK 6, Android 빌드 시스템과 호환
* Android Studio 지원

2. 성능
* Java와 매우 유사한 바이트 코드 구조를 지님
* 인라인 함수 지원
* lambdas를 사용하는 코드는 Java 코드 보다 더 빠르게 실행될 수 있음

3. 상호 운용성(Interoperability)
* Java와 100% 상호운용 가능
* 기존 모든 Android 라이브러리 사용 가능
* annotation processing 지원, 데이터 바인딩, Dagger 역시 동작함

4. Footprint
* 컴팩트한 런타임 라이브러리를 가짐, ProGuard를 통해 더 줄일 수 있음
* 실제 어플리케이션에서 Kotlin 런타임은 단 몇 백 메소드들과 100K 미만의 .apk 파일을 추가함

5. 컴파일 시간
* incremental 컴파일 지원
* 클린 빌드에서는 오버헤드가 있을 수 있지만, 일반적으로 incremental 컴파일은 빠르며, Java 보다 빠름

6. 학습 곡선
* Java 개발자에게 Kotlin 시작은 매우 쉬움
* Kotlin plugin에서 자동으로 Java를 Kotlin으로 바꿔주는 컨버터를 지원함
* [Kotlin Koans](https://kotlinlang.org/docs/tutorials/koans.html)에서 핵심 기능 가이드함

### Kotlin for Android Case Studies
Kotlin 사용하는 주요 기업
* Pinterest
* Basecamp's Android app
* Keepsafe's App Lock app

### Tools for Android Development
* Kotlin Android Extensions - findViewById() 사용을 synthetic compiler-generated 속성으로 대체 가능
* Anko - Android APIs 중심의 Kotlin-friendly wrapper들을 제공하는 라이브러리, layout.xml 파일을 Kotlin 코드로 대체할 수 있게 해주는 DSL을 제공하는 라이브러리

## What's New in 1.1

## What's New in 1.2

# Getting Started
## Basic Syntax
### Defining packages
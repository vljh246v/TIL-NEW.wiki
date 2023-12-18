![gradle-basic-1](https://github.com/vljh246v/TIL-NEW/assets/10368262/8107b872-9da6-40d2-9941-7ca5359f5f45)

# Gradle 핵심 개념

## 프로젝트
* Gradle 프로젝트는 응용 프로그램이나 라이브러리처럼 빌드할 수 있는 소프트웨어입니다. 단일 프로젝트 빌드는 루트 프로젝트 하나를 포함하며, 다중 프로젝트 빌드는 루트 프로젝트와 여러 하위 프로젝트를 포함합니다

## 빌드 스크립트
* 빌드 스크립트는 프로젝트를 빌드하기 위해 Gradle이 수행해야 할 단계를 상세하게 설명합니다. 각 프로젝트는 하나 이상의 빌드 스크립트를 포함할 수 있습니다.

## 의존성 관리
* 프로젝트에 필요한 외부 리소스를 선언하고 해결하는 자동화된 기술입니다.

## 작업
* 작업은 코드를 컴파일하거나 테스트를 실행하는 것과 같은 기본 작업 단위입니다.

## 플러그인
* 플러그인은 Gradle의 기능을 확장하고 프로젝트에 작업을 제공하는 데 사용됩니다.


# Gradle 프로젝트 구조
많은 개발자들이 기존 프로젝트를 통해 처음으로 Gradle과 상호작용합니다.  
프로젝트의 루트 디렉토리에 'gradlew'와 'gradle.bat' 파일이 있는 것은 Gradle이 사용되고 있다는 명확한 지표입니다.  
Gradle 프로젝트의 구조는 대략 다음과 같습니다  
```
project
├── gradle                              --- 1
│   ├── libs.versions.toml              --- 2
│   └── wrapper
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── gradlew                             --- 3
├── gradlew.bat                         --- 3
├── settings.gradle(.kts)               --- 4
├── subproject-a
│   ├── build.gradle(.kts)              --- 5
│   └── src                             --- 6
└── subproject-b
    ├── build.gradle(.kts)              --- 5
    └── src                             --- 6
```

1. Gradle 디렉토리: 래퍼 파일 등을 저장합니다.  
2. Gradle 버전 카탈로그: 의존성 관리용입니다.  
3. Gradle 래퍼 스크립트: 빌드를 위한 스크립트입니다.  
4. Gradle 설정 파일: 루트 프로젝트와 하위 프로젝트를 정의합니다.  
5. 두 하위 프로젝트의 Gradle 빌드 스크립트: 'subproject-a'와 'subproject-b'의 스크립트입니다.  
6. 소스 코드 및 추가 파일: 프로젝트에 필요한 코드와 파일이 포함됩니다. 

# Gradle 호출 
## IDE
Gradle은 Android Studio, IntelliJ IDEA, Visual Studio Code, Eclipse, NetBeans 등 많은 IDE에 내장되어 있습니다.  
IDE에서 앱을 빌드, 정리, 또는 실행할 때 Gradle은 자동으로 호출됩니다.  
Gradle의 사용 및 구성에 대해 더 자세히 알고 싶다면 사용하는 IDE의 매뉴얼을 참고하는 것이 좋습니다.   
## Command line
Gradle은 설치 후 명령줄에서 호출할 수 있습니다.
```
$ gradle build

```
> 대부분의 프로젝트는 설치된 버전의 Gradle을 사용하지 않습니다.
## Gradle Wrapper
Wrapper는 선언된 버전의 Gradle을 호출하는 스크립트로, Gradle 빌드를 실행하는 권장 방법입니다.  
프로젝트의 루트 디렉토리에서 'gradlew' 또는 'gradle.bat' 파일로 찾을 수 있습니다.
```
$ gradlew build     // Linux or OSX
$ gradle.bat build  // Windows
```
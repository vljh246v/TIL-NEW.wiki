Gradle 빌드를 실행하는 데 권장되는 방법은 Gradle Wrapper를 사용하는 것입니다.\
![gradle-basic-2](https://github.com/vljh246v/TIL-NEW/assets/10368262/6cc2a8cd-df4b-4ff7-9761-e88c0acbfa5e)

Wrapper 스크립트는 이미 정의된 버전의 Gradle을 실행 및 호출하고, 필요한 경우 미리 다운로드합니다.

![wrapper-workflow](https://github.com/vljh246v/TIL-NEW/assets/10368262/6f0cc6b0-6263-47f8-ab97-17287909ed77)

Wrapper는 'gradlew' 또는 'gradle.bat' 파일로 제공됩니다. Wrapper의 장점은 다음과 같습니다  
1. 프로젝트를 특정 Gradle 버전으로 표준화합니다.
2. 다양한 사용자에게 동일한 Gradle 버전을 제공합니다.
3. 다른 실행 환경(IDE, CI 서버 등)에서도 Gradle 버전을 제공합니다.
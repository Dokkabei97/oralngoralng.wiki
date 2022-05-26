안녕하세요 올랑올랑 프로젝트 팀장 Dokkabei97입니다.

이번 프로젝트 백엔드를 Kotlin과 Spring 조합으로 하면서
테스트 코드를 junit이 아닌 kotest를 사용하기로 하였고 kotest를 적용하던 과정에 있었던 이슈 2가지를 적고자 합니다.

---

## 첫 번째는 Kotest실행이 안 되는 이슈입니다.   
처음 Kotest를 추가하고 테스트 코드를 작성 후 실행을 하기 위해 ctrl + f10을 눌러도 실행이 안 되는 이슈가 있었습니다.   

찾아보니 Kotest를 실행하기 위해서는 플러그인이 필요했습니다.   
인텔리제이 플러그인에서 Kotest 플러그인을 추가하면 아래 사진과 같이 실행 버튼이 생기고 실행이 됩니다. 

![](https://postfiles.pstatic.net/MjAyMjA1MjNfMjc2/MDAxNjUzMzEzMzYxMjIx.8wJE5JpDp9cB9riTTzylyZfJgpIjVGClWTJqoj9omUog.dXJnOOZZP2A10L_tnos7SjikeCfcRpBaCIIGE-F8yAEg.PNG.wkdrn970/%EC%BA%A1%EC%B2%98.PNG?type=w966)

---

## 두 번째는 Kotest를 실행하면 ClassNotFoundException이 일어났던 이슈입니다.   
이 이슈는 Kotest 버전하고 상관이 있는데 
Kotest가 kotlin-coroutines를 필요로 하는 버전이 달라서 생겼던 문제입니다.

개발 환경은 SpringBoot 2.6.7 버전에 Kotest 5.3.0 버전이였는데   
Kotest 5.3.0 버전은 kotlin-coroutines 1.6.1 버전 이상을 필요로 하는데    
SpringBoot 2.6.7 버전은 kotlin-coroutines이 1.5.2 버전을 사용하고 있어서 버전이 안 맞아 생겼던 이슈였습니다.   

해결 방안은 SpringBoot를 2.7.0 이상 버전을 사용하거나
build.gradle.kts에 아래 코드를 추가하면 해결이 됩니다.
```gradle
extra["kotlin-coroutines.version"] = "1.6.1"
```
---
참고:
- https://techblog.woowahan.com/5825/
- https://github.com/kotest/kotest/issues/2666

이 이슈는 제 [네이버 기술블로그](https://blog.naver.com/wkdrn970/222743629055)에도 포스팅 하였습니다.
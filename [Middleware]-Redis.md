# Redis 

```
In-memory Database인 Redis 에 대해 알아보고 프로젝트에 적용하기  
```
## 레디스란?
Redis는 메모리 서버의 역할을 하는 **키-값 형태의 데이터 스토어**이다. <br>

흔히 사용하는 관계형 데이터베이스(RDS)나 MongoDB 보다 더 빠르고 가볍게 동작한다. <br>

서비스단에서는 요청이 들어오면 우선적으로 레디스에 요청을 전달하여 요구하는 데이터가 있는지 확인한다. <br>

레디스에 해당 데이터가 저장되어 있다면, DB를 거치지 않고 레디스에서 데이터를 전송하여 요청을 처리한다. <br>

레디스에 해당 데이터가 없다면, 서비스단에서 DB로 다시 요청을 전송하여 데이터를 요청하게 된다. <br>

![redis](https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/87284220/4fc560ba-c574-4573-ab08-83eab04570f9)

## 캐싱 

## Refresh Token 저장


***
### 참고문서
[레디스(Redis)는 언제 어떻게 사용하는 게 좋을까](https://brunch.co.kr/@skykamja24/575)
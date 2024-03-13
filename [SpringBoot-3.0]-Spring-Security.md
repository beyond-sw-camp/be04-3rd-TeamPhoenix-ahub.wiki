# Spring Security
> Spring Security를 사용한 세션 기반 인증 방식으로 회원가입, 로그인, 로그아웃 기능을 구현하기 위한 개념 정리
```
Spring security는 스프링 기반 어플리케이션의 보안(인증, 권한, 인가)을 담당하는
스프링 하위 프레임워크로, 보안과 관련한 옵션을 제공한다.
```

## 1. 용어 정리
### 1.1. 인증(Authentication)
사용자의 인증 정보를 저장하는 토큰 개념(인증 객체)으로 **인증 용도**와 **인증 후 세션에 담기 위한 용도**로 사용한다.

* 인증 용도 <br>
 인증 시 id와 password를 담고 인증 검증을 위해 전달되어 사용된다.<br><br>
* 인증 후 세션에 담기 위한 용도 <br>
 인증 후 최종 인증 결과(user객체, 권한정보 리스트)를 담고 Security Context에 저장되어 아래와 같은 코드로 전역적 참조가 가능하다.<br>
```
Authentication authentication =
SecurityContext.Holder.getContext().getAutentication();
```
<br>

### 1.2. 인가(Authorization)
인증된 사용자가 사이트의 특정 부분으로 접근을 요청할 때, 해당 권한이 있는지 확인하는 절차이다.<br>
<br>

### 1.3. UserDetailsService
Spring Security에서 제공하는 DB에서 유저의 정보를 가져오는 인터페이스로, **UserDetails를 리턴타입** 으로 갖는다. <br>
구현해야하는 기본 오버라이딩 메소드는 다음과 같다.<br>
```
* loadUserByUser()
DB에서 유저의 정보를 불러와서 UserDetails로 리턴
리턴타입: UserDetails
```

### 1.4. UserDetails
Spring Security에서 사용자의 정보를 담는 인터페이스이다. <br>
사용자 정보를 불러오기 위해 제공되는 기본 오버라이드 메소드는 다음과 같다. <br>

```
* getAuthorities()
계정의 권한 목록을 리턴하는 메소드
리턴타입: Collection<? extends GrantedAuthority>

* getPassword()
계정의 비밀번호를 리턴하는 메소드
리턴타입: String

* getUsername()
계정의 고유한 값을 리턴(ex. DB의 PK값, 중복이 없는 이메일 값 등)
리턴타입: String

* getAccountNonExpired()
계정의 만료 여부 리턴
리턴타입: boolean(기본값=true, 만료안됨)

* isAccountNonLocked()
계정의 잠김 여부 리턴
리턴타입: boolean(기본값=true, 잠기지 않음)

* isCredentialsNonExpired()
비밀번호 만료 여부 리턴
리턴타입: boolean(기본값=ture, 만료 안됨)

* isEnabled()
계정의 활성화 여부 리턴
리턴타입: boolean(기본값=true, 활성화 됨)
```



<br>
<br>

## 2. Spring Security 동작 원리
![spring security 동작원리](https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/87284220/342cd3dc-2d22-4b4d-843c-85fddbe5e07d)
<br>
1. **HTTP 요청 수신** <br>
사용자가 form에 id와 password를 입력하면 HTTPServletRequest에 아이디와 비밀번호 정보가 전달된다. <br>
이때, AuthenticationFilter가 넘어온 아이디와 비밀번호를 받아 유효성 검사를 실행한다. <br>
<br>

2. **토큰(인증 객체) 생성** <br>
유효성 검사가 끝나면 UsernamePasswordAuthenticationToken에서 사용자의 아이디와 암호화된 비밀번호를 담은 인증 객체(토큰)를 생성한다. <br>
<br>

3. **AuthenticationFilter로부터 인증 객체 넘겨 받기** <br>
AuthenticationManager는 인증 객체 처리 권한을 위임받는다. <br>
여기서 AuthenticationManager는 Provider를 리스트 형체로 가지고 있는 인터페이스이다. <br>
<br>

4. **요청을 처리할 Authentication Provider로 객체 전달** <br>
인증 객체를 확인하여 해당 요청(인증)을 처리할 수 있는 Provider로 인증 객체를 다시 전달한다. <br>
<br>

5. **DB에서 사용자 정보 가져오기** <br>
사용자 아이디를 UserDetailsService에 전달하여 loadUserByUsername() 메소드로 DB에서 해당 유저의 정보를 가져온다. <br>
<br>

6. **UserDetails 객체에 사용자 정보 담기**<br>
사용자 아이디로 찾은 유저 정보를 UserDetails 객체에 담아 AuthenticationProvider에 전달한다.<br>
<br>

7. **정보 비교 후 인증 처리**<br>
사용자가 입력한 Authentication(인증 객체)과 UserDetails의 값을 비교하여 일치하는 경우 인증 처리를 진행한다.<br>
<br>

8. **인증 처리가 완료된 객체 전달**<br>
인증 처리가 성공적으로 완료되면 사용자가 입력했던 Authentication 인증 객체는 폐기되고, DB에서 가져온 UserDetails의 값을 전달한다.
<br>

9. **인증 처리가 완료된 객체 전달**<br>
<br>

10. **SecurityContextHolder에 인증 완료된 객체 저장** <br>
SecurityContextHolder에 전달받은 UserDetails 값을 Authentication(인증 객체)에 저장한다. <br>
인증이 성공한 경우 AuthenticationSuccessHandler를, 실패한 경우 AuthenticationFailureHandler를 실행한다. <br>

<br>
<br>

## 3. Security Filter
![spring security filter chain](https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/87284220/73cebc2a-d1cc-4ab3-bfe4-b83ffc3d013a)

> Spring Security는 위와 같이 다양한 필터들로 나누어져 있으며 필터의 흐름에 따라 인증, 인가와 관련된 작업을 처리한다. <br>
<br>

### 3.1. 필터의 동작 순서
SecurityContextPersistenceFilter부터 맨 아랫단의 FilterSecurityInterceptor까지 순서대로 필터를 거친다. <br>

필터를 실행할 때에는 화살표로 연결된 오른쪽 박스의 클래스를 거치며 실행한다.<br>

가장 중점적으로 봐야할 필터는 아래와 같다.<br><br>

```
1. UsernamePasswordAuthenticationFilter
아이디와 패스워드가 넘어오면 인증 요청을 위임하는 인증 관리자 역할을 수행

2. FilterSecurityInterceptor
권한 부여 처리를 위임해 접근 제어 결정을 하는 접근 결정 관리자 역할을 수행
```
<br>

### 3.2. 각 필터에 대한 설명
![spring security filter chain 설명](https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/87284220/ab6b6a85-02f7-464c-bf9b-9cbba08a7606)
<br><br><br>

***

### 참고문서
+ 도서 <br>
신선영, (2023), _스프링부트 3 백엔드 개발자되기 자바편_, GOLDENRABBIT

+ 사이트<br>
[Spring Security UserDetails, UserDetailsService란?](https://programmer93.tistory.com/68) <br>
[Spring Security 동작 원리](https://velog.io/@kyungwoon/Spring-Security-%EB%8F%99%EC%9E%91-%EC%9B%90%EB%A6%AC) <br>
[SpringSecurity란? 사용하는 이유](https://www.elancer.co.kr/blog/view?seq=235)
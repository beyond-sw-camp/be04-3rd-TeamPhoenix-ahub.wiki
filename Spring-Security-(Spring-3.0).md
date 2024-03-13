# Spring Security

```
Spring security는 스프링 기반 어플리케이션의 보안(인증, 권한, 인가)을 담당하는
스프링 하위 프레임워크로, 보안과 관련한 옵션을 제공한다.
```

## 1. 용어 정리
### 1.1. 인증(Authentication)
사용자의 인증 정보를 저장하는 토큰 개념(인증 객체)으로 **인증 용도**와 **인증 후 세션에 담기 위한 용도**로 사용한다.

 &nbsp; **1. 인증 용도** <br>
&nbsp;&nbsp;인증 시 id와 password를 담고 인증 검증을 위해 전달되어 사용된다.<br><br>
&nbsp; **2. 인증 후 세션에 담기 위한 용도** <br>
&nbsp;&nbsp; 인증 후 최종 인증 결과(user객체, 권한정보 리스트)를 담고 Security Context에 저장되어 아래와 같은 코드로 전역적 참조가 가능하다.<br>

```
Authentication authentication =
SecurityContext.Holder.getContext().getAutentication();
```

## 2. Spring Security 동작 원리
![spring security 동작원리](https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/87284220/342cd3dc-2d22-4b4d-843c-85fddbe5e07d)
<br>
1. 사용자가 form에 id와 password를 입력하면 HTTPServletRequest에 아이디와 비밀번호 정보가 전달된다. <br>
&nbsp; 이때, AuthenticationFilter가 넘어온 아이디와 비밀번호를 받아 유효성 검사를 실행한다. <br>
<br>
2. 유효성 검사가 끝나면 UsernamePasswordAuthenticationToken에서 사용자의 아이디와 암호화된 비밀번호를 담은 인증 객체(토큰)를 생성한다. <br>



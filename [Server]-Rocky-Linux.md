# Rocky Linux 8.9

```
Red Hat 계열 리눅스 중 CentOS의 대체제인 **Rocky Linux**에 대해서 정리. <br>
현재(2024.03.13) 기준으로 RHEL 9의 포킹인 9.3 까지 나와있지만,   
LTS 버전인 CentOS 7에서 마이그레이션 한다고 가정하고 가장 차이가 적은 8 버전을 기준으로 알아 본다. 
```

***

## 1. Install 
### 1-1. Download

아래 링크에서 Rocky Linux 8.x 버전 이미지를 받을 수 있다. <br>
[Rocky Linux download ](https://rockylinux.org/ko/download) <br>
<img src="https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/108782390/f01bf229-0a13-4de7-a364-2cdd43fa2acc" alt="image" width=50% height=50%>

### 1-2. Virtual BOX
**1. ISO 이미지를 선택한다.**  <br>
다운로드 받은 ISO 이미지를 선택해준다. <br>
RHEL의 포크인 만큼 Red Hat 리눅스가 선택 되는 것을 확인할 수 있다. <br>
무인 설치 건너뛰기를 체크, 이후 메모리나 디스크 크기는 필요한 만큼 지정해준다.<br>
<img src="https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/108782390/7e3ff5ae-0be2-4b2e-9b58-c0afb82f06ff" alt="image" width=50% height=50%>  <br>



**2. 언어, OS 설정을 진행한다.**<br>
기본적으로 root 유저 비밀번호 지정, 디스크 파티셔닝 작업을 해준다. <br>
필요한 경우 새로운 유저를 생성하거나 네트워크 설정 추가, 설치 소프트웨어 지정 등을 할 수도 있다. <br>
<img src="https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/108782390/a2d627b6-13ae-4320-9a93-c288aefc97af" alt="image" width=50% height=50%>  <br>
<img src="https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/108782390/dc2f4a52-6846-4c21-a1de-b60f2d8e84e7" alt="image" width=50% height=50%>  <br>
<img src="https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/108782390/512d969e-46f1-46cc-9436-758447e2582d" alt="image" width=50% height=50%>  <br>
<img src="https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/108782390/4f6948d1-8ac7-4885-a373-d9a82b0ee183" alt="image" width=50% height=50%>  <br>

**3. 설치가 완료되면 restart**<br>
설정한 root id/pwd를 사용해 로그인 할 수 있다. <br>
<img src="https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/108782390/e2d219ba-cce1-4d52-a086-36aff7afae30" alt="image" width=50% height=50%>  <br>
<img src="https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/108782390/635d4626-88b7-4a8e-ba4d-ae038e151046" alt="image" width=50% height=50%>  <br><br>

***

## 2. How to Use 
### 2-1. static IP <br>
별도의 네트워크 설정을 하지 않았기 때문에 네트워크 연결이 안되어 있을 것이다. <br>
Static IP를 설정하고 외부와 통신할 수 있게 해보자.
 
**1. ip addr로 ip 확인** <br>
![image](https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/108782390/b069d5ee-ec61-4b6b-abef-68638df0206e) 
<br> 아무 IP도 할당되지 않은 것을 확인할 수 있다. 
<br>

**2. cd /etc/sysconfig/network-script/** <br>
/etc/sysconfig 는 시스템과 네트워크 설정 파일을 관리하는 디렉토리다. <br>
sysconfig 아래의 network-script 디렉토리에는 랜 카드별 네트워크 설정 파일과 bonding에 필요한 파일들이 저장될 수 있다. <br>    
![image](https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/108782390/49e69f4c-bf45-41e0-8f21-0443a50f1cfa)
<br> 

**3. vi 편집기를 사용해 네트워크 파일을 수정한다.** <br>
BOOTPROTO = none <br>
IPV6INIT 주석 처리 <br> 
ONBOOT=yes <br>
IPADDR=할당된 IP <br>
PREFIX=할당된 IP의 서브넷 마스크 <br>
GATEWAY=게이트웨이 IP 주소 <br>
![image](https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/108782390/234d3b57-ad98-413b-acb5-277c00bba59a) <br>
![image](https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/108782390/32fedd8c-a846-4d23-b542-419d61fab416) <br>

**4. systemctl restart NetworkManager** <br>
네트워크 매니저를 재시작해서 변경된 네트워크 설정을 적용한다. (reboot해도 됨) <br>
![image](https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/108782390/45455818-9e1a-4607-adf2-4009de442430) <br>

**5. ip addr로 설정한 ip가 잘 설정되었는지 확인 후 ping 테스트 해보기** <br> 
ip도 제대로 들어가 있고 ping도 잘 된다. 이제  패키지 인스톨 명령어를 사용해 다른 패키지들을 받을 수 있다. <br>
![image](https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/108782390/69e016bd-2146-4d66-9f4b-5514765161fc)


### 2-2. bonding  
대역폭을 늘려야 할 경우 bonding을 사용해 대역폭을 늘릴 수 있다. 다음에 VM 머신 랜카드 추가해서 설치할 때 정리해봄...

### 2-3. ssh  

### 2-4. ftp

### 2-4. firewalld 

## Errors 
```
사용중 or 설치시에 발생했던 error 정리
```

### Error: Failed to downloa metadata for repo 'appstream' : Cannot prepare internal mirrorlist~
![image](https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/108782390/a497c9dc-d070-4a40-887c-178feaca698a) <br>
패키지 설치 시 미러 사이트에 접속하지 못하거나 DNS설정이 안되어 있어서 발생하는 에러. <br>
minimal 버전으로 설치해보니 resolv.conf 파일이 없어서 dns 설정이 안되어있었음. <br>
`ping google.com` 으로 ping 테스트 후 실패한다면 resolv.conf 설정을 손 봐주면 된다. <br>
여기서는 /etc/resolv.conf 파일 자체가 없으므로 파일을 생성하고 네임서버를 추가해준다. <br>
`echo 'nameserver 8.8.8.8' > /etc/resolv.conf` <br>
![image](https://github.com/beyond-sw-camp/be04-3rd-TeamPhoenix-ahub/assets/108782390/3a930516-c54b-4bb0-a606-f7dbe3712750) <br>
커맨드 실행 후 ping 테스트 해보면 정상적으로 핑이 가는 것을 확인할 수 있다. 핑 확인 후 패키지를 다시 설치해 준다.  

 


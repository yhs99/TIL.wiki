# 문제
aws EC2 프리티어를 사용하다 보면 메모리가 1GB밖에 되지 않아 메모리 부족 현상을 겪을 수 있는데, 이를 해결해 보자<br>
보통 **swap memory는 할당된 램 메모리의 2배 또는 그 이상을 추천**하고 있다<br>
단 swap 메모리는 완전히 RAM을 대체하는 것이라고 하기 어려운데, 디스크 용량을 할당하여 RAM을 대체하는 것이기 때문이다. <br>
_**이러한 이유로 메모리에 접근하는 것보다 속도가 현저히 느리다**_

# 방법

## 1. Swapfile 메모리를 할당한다.
```bash
sudo dd if=/dev/zero of=/swapfile bs=128M count=16
```
dd 명령어는 파일 복사 및 변환 관련 유닉스 명령 유틸리티다.<br>
/dev/zero는 데잍터 스토리지 초기화 관련 파일이라고 한다.<br>
bs=128M * count=16 으로 총 2GB 용량의 swapfile 크기를 설정해주었다.<br>
만약 4GB로 설정하고싶다면 count=32로 변경해주면된다.

## 2. Swapfile 접근 권한을 설정한다.
```bash
sudo chmod 600 /swapfile
```
읽기 쓰기가 가능하도록 chmod 600으로 설정해주자
![image](https://github.com/user-attachments/assets/5e1b369e-6007-46ba-a169-4efc024394ae)

## 3. mkswap 명령어로 swapfile을 추가할 swap 공간을 생성한다.
```bash
sudo mkswap /swapfile
```
mkswap은 **Make swap**의 약자다

## 4. swapon 명령어를 통해 swapfile을 swap ememory에 추가한다.
```bash
sudo swapon /swapfile
```
swap 공간에 swapfile을 추가하여 즉시 사용할 수 있도록 한다

## 5. /etc/fstab 세팅
```bash
각자 맞는 에디터를 사용하자
sudo nano /etc/fstab 
sudo vi /etc/fstab
```

```bash
파일의 맨 끝 다음줄에 아래 텍스틀 작성해준다.
/swapfile swap swap defaults 0 0
```
etc/fstab은 파일시스템 정보를 저장하는 곳이다.<br>
**파티션 변경 및 디스크 추가 시에는 이 파일에 등록해야 자동으로 마운트가 가능하다.** 
## 6. 확인하기
```bash
free
```
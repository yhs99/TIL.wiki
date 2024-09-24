패키지 인덱스를 업데이트한다.
```linux
sudo apt-get update
```
openjdk 8 버전을 다운로드한다.
```linux
sudo apt install openjdk-8-jdk
```
자바 버전확인 (openjdk version "1.8.0_###")
```linux
java -version
```
루트 사용자 아래에서 Tomcat을 실행하면 보안 위험이 있습니다. Tomcat 서비스를 실행할 홈 디렉토리 /opt/tomcat을 사용하여 새 시스템 사용자와 그룹을 생성합니다. 이렇게 하려면 다음 명령을 입력합니다
```linux
sudo useradd -m -U -d /opt/tomcat -s /bin/false tomcat
```
Tomcat 다운로드
https://archive.apache.org/dist/tomcat/
톰캣의 아카이브를 확인하여 내가 원하는 버전의 톰캣을 다운로드 받아준다
우리는 tomcat9.0.95 버전이다
```linux
wget https://archive.apache.org/dist/tomcat/tomcat-9/v9.0.95/bin/apache-tomcat-9.0.95.tar.gz
```
다운로드가 완료되면 tar 파일을 /opt/tomcat 경로에 압축을 풀어주자
```linux
sudo tar -xf apache-tomcat-9.0.95.tar.gz -C /opt/tomcat
```
Tomcat의 bin 디렉토리 내에 있는 셸 스크립트는 다음과 같이 실행 가능해야 합니다.
```
sudo sh -c 'chmod +x /opt/tomcat/latest/bin/*.sh'
```

방화벽구성\n
서버가 방화벽으로 보호되고 외부에서 액세스 하려면 포트를 오픈해야합니다.
```
sudo ufw allow 8080/tcp
```
tomcat 시작, 중지 명령어
```
/{TOMCAT_DIR}/bin/startup.sh
/{TOMCAT_DIR}/bin/shutdown.sh
```


이 글은 EC2 Ubuntu 환경에 Tomcat9을 설치하였음을 가정합니다.
Tomcat 설치는 이전 글을 [linux tomcat9 설치과정](https://github.com/yhs99/TIL/wiki/linux-tomcat9-%EC%84%A4%EC%B9%98%EA%B3%BC%EC%A0%95) 을 보고 설치후에 봐주세요

# 시스템 아키텍쳐
![image](https://github.com/user-attachments/assets/2c890844-fd65-4fee-a19a-b1d7444a3e17)



# Tomcat service 등록
Tomcat을 서비스로 실행하려면 텍스트 편집기로 tomcat.service를 등록해야 합니다.
```
sudo nano[vi] /etc/systemd/system/tomcat.service
```
파일 편집기를 연 후
아래 내용을 복 붙 해줍니다.
```vim
[Unit]
Description=Tomcat 9 servlet container
After=network.target

[Service]
Type=forking

Environment="JAVA_HOME=/usr/lib/jvm/jre"
Environment="JRE_HOME=/usr"
Environment="CATALINA_HOME=/opt/tomcat/apache-tomcat-9.0.95"
Environment="CATALINA_BASE=/opt/tomcat/apache-tomcat-9.0.95"
Environment="CATALINA_OPTS="
Environment="CATALINA_TMPDIR=/opt/tomcat/apache-tomcat-9.0.95/temp"
Environment="CLASSPATH=/opt/tomcat/apache-tomcat-9.0.95/bin/bootstrap.jar:/opt/tomcat/apache-tomcat-9.0.95/bin/tomcat-juli.jar"

ExecStart=/opt/tomcat/apache-tomcat-9.0.95/bin/startup.sh
ExecStop=/opt/tomcat/apache-tomcat-9.0.95/bin/shutdown.sh

Type=forking

User=ubuntu
Group=tomcat

[Install]
WantedBy=multi-user.target

```
파일을 저장하고 닫습니다.
다음을 입력하여 새 파일을 생성하였음을 systemd에 알려야 합니다.
```
sudo systemctl daemon-reload
```

Tomcat 서비스를 활성화하고 시작합니다.
```
sudo systemctl enable tomcat
sudo systemctl start tomcat
```
다음 명령으로 서비스 상태를 확인합니다.
```vim
sudo systemctl status tomcat
```
아래와 같은 출력이 나타나면 정상입니다.
```vim
● tomcat.service - Tomcat 9 servlet container
     Loaded: loaded (/usr/lib/systemd/system/tomcat.service; enabled; preset: enabled)
     Active: active (running) since Tue 2024-09-24 04:04:58 UTC; 8s ago
    Process: 7914 ExecStart=/opt/tomcat/apache-tomcat-9.0.95/bin/startup.sh (code=exited, status=0/SUCCESS)
   Main PID: 7921 (java)
      Tasks: 28 (limit: 1130)
     Memory: 98.2M (peak: 98.5M)
        CPU: 4.693s
     CGroup: /system.slice/tomcat.service
             └─7921 /usr/bin/java -Djava.util.logging.config.file=/opt/tomcat/apache-tomcat-9.0.95/conf/logging.properties -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager -Djdk.tls.ephemer>
```

# github action 작성하기

## 주의점
- tomcat.service 등록 및 tomcat 폴더 관련된 계정의 권한 또는 소유자를 수정해주세요.
- 계정에 리눅스 쉘 스크립트(.sh) 실행 권한, tomcat 파일 읽기, 쓰기, 삭제 권한이 부여되어 있어야 합니다.

### 권한변경
```bash
ls -al <<< 현 디렉토리의 파일 권한 및 소유자 확인하기
chmod g+rw testfile2               //해당 그룹에 속하는 유저에게 읽기/쓰기 권한 부여
chmod u+r testfile2                //해당 파일을 소유한 사람에게 읽기 권한 부여
chmod ugo+rwx testfile2            //소유자, 그룹, 모든 유저에게 읽기/쓰기/실행 권한 부여

숫자로 변경하기
chmod 777 testfile2                //사용자,그룹,다른사용자 : 읽기/쓰기/실행 권한
chmod 755 testfile2                //사용자 :읽기/쓰기/실행 권한, 그룹 : 읽기/실행 권한, 모든유저: 읽기/실행 권한
chmod 421 testfile2                //사용자 :읽기 권한 , 그룹 : 쓰기 권한, 모든유저: 실행 권한
```

### 소유권 변경하기
```bash
chmod g+rw testfile2               //해당 그룹에 속하는 유저에게 읽기/쓰기 권한 부여
chmod u+r testfile2                //해당 파일을 소유한 사람에게 읽기 권한 부여
chmod ugo+rwx testfile2            //소유자, 그룹, 모든 유저에게 읽기/쓰기/실행 권한 부여

숫자로 변경하기
chmod 777 testfile2                //사용자,그룹,다른사용자 : 읽기/쓰기/실행 권한
chmod 755 testfile2                //사융자 :읽기/쓰기/실행 권한, 그룹 : 읽기/실행 권한, 모든유저: 읽기/실행 권한
chmod 421 testfile2                //사용자 :읽기 권한 , 그룹 : 쓰기 권한, 모든유저: 실행 권한
```
1. github 원격 저장소에 .github/workflows/deploy.yml 파일을 추가합니다.
```yaml
name: Deploy to EC2 with Maven

on:
  push:
    branches:
      - master

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up SSH
        uses: webfactory/ssh-agent@v0.5.3
        with:
          ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}

      - name: Set up JDK 8
        uses: actions/setup-java@v2
        with:
          distribution: 'adopt'
          java-version: '8'

      - name: Build with Maven
        run: mvn clean package

      - name: Create SSH Key
        run: |
          echo "${{ secrets.SSH_PRIVATE_KEY }}" >> ~/ec2.pem
          chmod 600 ~/ec2.pem
          
      - name: make dir .ssh
        run: |
          mkdir -p ~/.ssh

      - name: Add known hosts
        run: |
          ssh-keyscan ${{ secrets.EC2_IP }} >> ~/.ssh/known_hosts
      
      - name: Delete ROOT
        run: |
          ssh -i ~/ec2.pem -o UserKnownHostsFile=~/.ssh/known_hosts -tt ${{ secrets.EC2_USER }}@${{ secrets.EC2_IP }} "sudo rm -rf /opt/tomcat/apache-tomcat-9.0.95/webapps/ROOT.war"  # 기존 파일 삭제
          ssh -i ~/ec2.pem -o UserKnownHostsFile=~/.ssh/known_hosts -tt ${{ secrets.EC2_USER }}@${{ secrets.EC2_IP }} "sudo rm -rf /opt/tomcat/apache-tomcat-9.0.95/webapps/ROOT"  # 기존 파일 삭제
          
      - name: Deploy WAR to EC2
        run: |
          scp -o StrictHostKeyChecking=no target/ROOT.war ${{ secrets.EC2_USER }}@${{ secrets.EC2_IP }}:/opt/tomcat/apache-tomcat-9.0.95/webapps/
          
      - name: Start Tomcat
        run: |
          ssh -i ~/ec2.pem -o UserKnownHostsFile=~/.ssh/known_hosts -tt ${{ secrets.EC2_USER }}@${{ secrets.EC2_IP }} "sudo systemctl restart tomcat"
```
위 내용을 붙여넣고 저장 및 자신의 프로젝트 경로와 EC2 User, IP(DNS)에 맞춰줍니다.
- SSH_PRIATE_KEY : EC2생성시 키 페어 PEM 내용을 붙여넣어줍니다.
- EC2_USER : EC2에서 사용할 계정
- EC2_IP : 해당 EC2의 공개IP 또는 DNS

# 📍 마무리
정말 오랜만에 Linux와 YAML 문법을 사용해봤다<br>
ci/cd를 구축해본건 처음인데 재밌어서 8시간이 후딱 지나갔다 <br>
학원 팀 프로젝트에서 사용할 기술스택이 다른 학원생들의 러닝커브를 생각해서 docker, jenkins같은 기술은 사용하지 않았는데, <br>
다음에는 docker와 jenkins, nginx도 활용해볼 생각이다. ```(간단한 build와 scp인데도 16commits를 날렸다 😂)``` <br>

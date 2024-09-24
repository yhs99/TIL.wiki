이 글은 EC2 Ubuntu 환경에 Tomcat9을 설치하였음을 가정합니다.
Tomcat 설치는 이전 글을 [linux tomcat9 설치과정](https://github.com/yhs99/TIL/wiki/linux-tomcat9-%EC%84%A4%EC%B9%98%EA%B3%BC%EC%A0%95) 을 보고 설치후에 봐주세요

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
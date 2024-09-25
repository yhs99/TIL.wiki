이전에는 github action을 이용해서 EC2의 Tomcat 서버 CI/CD를 구축하였는데 <br>
그러면 이제 Tomcat의 Catalina.out 로그를 실시간으로 모니터링하고 EC2 CPU및 메모리 사용량을 모니터링 해보자.<br>

![제목 없음](https://github.com/user-attachments/assets/ea1bb02d-4d8a-48a8-8b34-54ed8ec2a77c)
완성된 모습

# EC2 IAM 등록하기
AWS IAM 서비스로 이동하고 역할생성을 해줍니다.
1. ![image](https://github.com/user-attachments/assets/000028e7-1004-4e6d-92d5-59ea9faa69e9)
2. ![image](https://github.com/user-attachments/assets/46762a85-b4a8-403d-b3cb-3d0b94097b06)
EC2를 선택 후 다음으로 넘어가자
3. ![image](https://github.com/user-attachments/assets/98309ddd-fcd0-464f-a105-cefa94a0f48c)
CloudWatchAgentServerPolicy를 선택후 역할이름을 정해주고 넘어가기
4. EC2 서비스로 넘어가기
5. 해당 EC2 인스턴스를 선택 후 IAM 역할 수정
![image](https://github.com/user-attachments/assets/c7289cce-b00b-4798-a2dd-183edf535eba)
6. 생성한 IAM 역할을 할당해줍니다.

# 1. amazon-cloudwatch-agent 설치
```linux
cd
wget https://amazoncloudwatch-agent.s3.amazonaws.com/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb
```
deb 파일을 다운로드 받아줍니다.
```linux
cd
sudo dpkg -i -E ./amazon-cloudwatch-agent.deb
```
deb 파일을 설치해줍니다.

# 2. amazon-cloudwatch 설치 마법사 실행하기
```linux
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard
```
우리는 설치 마법사를 이용하여 설치할 것이다.
```linux

================================================================
= Welcome to the Amazon CloudWatch Agent Configuration Manager =
=                                                              =
= CloudWatch Agent allows you to collect metrics and logs from =
= your host and send them to CloudWatch. Additional CloudWatch =
= charges may apply.                                           =
================================================================
On which OS are you planning to use the agent?
1. linux
2. windows
3. darwin
default choice: [1]:
1
Trying to fetch the default region based on ec2 metadata...
I! imds retry client will retry 1 timesAre you using EC2 or On-Premises hosts?
1. EC2
2. On-Premises
default choice: [1]:
1
Which user are you planning to run the agent?
1. cwagent
2. root
3. others
default choice: [1]:
1
Do you want to turn on StatsD daemon?
1. yes
2. no
default choice: [1]:
2
Do you want to monitor metrics from CollectD? WARNING: CollectD must be installed or the Agent will fail to start
1. yes
2. no
default choice: [1]:
2
Do you want to monitor any host metrics? e.g. CPU, memory, etc.
1. yes
2. no
default choice: [1]:
1
Do you want to monitor cpu metrics per core?
1. yes
2. no
default choice: [1]:
1
Do you want to add ec2 dimensions (ImageId, InstanceId, InstanceType, AutoScalingGroupName) into all of your metrics if the info is available?
1. yes
2. no
default choice: [1]:
1
Do you want to aggregate ec2 dimensions (InstanceId)?
1. yes
2. no
default choice: [1]:
1
Would you like to collect your metrics at high resolution (sub-minute resolution)? This enables sub-minute resolution for all metrics, but you can customize for specific metrics in the output json file.
1. 1s
2. 10s
3. 30s
4. 60s
default choice: [4]:
4
Which default metrics config do you want?
1. Basic
2. Standard
3. Advanced
4. None
default choice: [1]:
1
Current config as follows:
{
        "agent": {
                "metrics_collection_interval": 60,
                "run_as_user": "cwagent"
        },
        "metrics": {
                "aggregation_dimensions": [
                        [
                                "InstanceId"
                        ]
                ],
                "append_dimensions": {
                        "AutoScalingGroupName": "${aws:AutoScalingGroupName}",
                        "ImageId": "${aws:ImageId}",
                        "InstanceId": "${aws:InstanceId}",
                        "InstanceType": "${aws:InstanceType}"
                },
                "metrics_collected": {
                        "disk": {
                                "measurement": [
                                        "used_percent"
                                ],
                                "metrics_collection_interval": 60,
                                "resources": [
                                        "*"
                                ]
                        },
                        "mem": {
                                "measurement": [
                                        "mem_used_percent"
                                ],
                                "metrics_collection_interval": 60
                        }
                }
        }
}
Are you satisfied with the above config? Note: it can be manually customized after the wizard completes to add additional items.
1. yes
2. no
default choice: [1]:
1
Do you have any existing CloudWatch Log Agent (http://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AgentReference.html) configuration file to import for migration?
1. yes
2. no
default choice: [2]:
2
Do you want to monitor any log files?
1. yes
2. no
default choice: [1]:
1
Log file path:
/opt/tomcat/apache-tomcat-9.0.95/logs/catalina.out
Log group name:
default choice: [catalina.out]

Log group class:
1. STANDARD
2. INFREQUENT_ACCESS
default choice: [1]:

Log stream name:
default choice: [{instance_id}]

Log Group Retention in days
1. -1
2. 1
3. 3
4. 5
5. 7
6. 14
7. 30
8. 60
9. 90
10. 120
11. 150
12. 180
13. 365
14. 400
15. 545
16. 731
17. 1096
18. 1827
19. 2192
20. 2557
21. 2922
22. 3288
23. 3653
default choice: [1]:
5
Do you want to specify any additional log files to monitor?
1. yes
2. no
default choice: [1]:
2      
Do you want the CloudWatch agent to also retrieve X-ray traces?
1. yes
2. no
default choice: [1]:
2
Existing config JSON identified and copied to:  /opt/aws/amazon-cloudwatch-agent/etc/backup-configs
Saved config file to /opt/aws/amazon-cloudwatch-agent/bin/config.json successfully.
Current config as follows:
{
        "agent": {
                "metrics_collection_interval": 60,
                "run_as_user": "cwagent"
        },
        "logs": {
                "logs_collected": {
                        "files": {
                                "collect_list": [
                                        {
                                                "file_path": "/opt/tomcat/apache-tomcat-9.0.95/logs/catalina.out",
                                                "log_group_class": "STANDARD",
                                                "log_group_name": "catalina.out",
                                                "log_stream_name": "{instance_id}",
                                                "retention_in_days": 7
                                        }
                                ]
                        }
                }
        },
        "metrics": {
                "aggregation_dimensions": [
                        [
                                "InstanceId"
                        ]
                ],
                "append_dimensions": {
                        "AutoScalingGroupName": "${aws:AutoScalingGroupName}",
                        "ImageId": "${aws:ImageId}",
                        "InstanceId": "${aws:InstanceId}",
                        "InstanceType": "${aws:InstanceType}"
                },
                "metrics_collected": {
                        "disk": {
                                "measurement": [
                                        "used_percent"
                                ],
                                "metrics_collection_interval": 60,
                                "resources": [
                                        "*"
                                ]
                        },
                        "mem": {
                                "measurement": [
                                        "mem_used_percent"
                                ],
                                "metrics_collection_interval": 60
                        }
                }
        }
}
Please check the above content of the config.
The config file is also located at /opt/aws/amazon-cloudwatch-agent/bin/config.json.
Edit it manually if needed.
Do you want to store the config in the SSM parameter store?
1. yes
2. no
default choice: [1]:
2
Program exits now.
```
위 과정을 통해 현재 ec2 instance의 cpu, memory 등 정보를 자동으로 cloudwatch dashboard 위젯에서 가져와 모니터링 할 수 있고, <br>
중간의 다른 log를 모니터링 하겠냐는 질문에 yes를 답변하고 tomcat의 catlina.out 경로를 입력해줍니다.

# 3. config를 기반으로 amazon-cloudwatch-agent-ctl 실행
```linux
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json
```

```linux
sudo systemctl status amazon-cloudwatch-agent
```
Running 상태를 확인해준다.

# 4. CloudWatch DashBoard
1. CloudWatch 서비스로 넘어와서 우측 탭의 대시보드를 선택 후 생성해줍니다.
2. 대시보드에 원하는 위젯을 추가해줍니다.
3. 로그 같은 경우 내가 설정한 로그 그룹 이름이 추가 되있을 것이다.
4. 원하는 위젯을 추가하여 모니터링하자
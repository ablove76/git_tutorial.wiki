## OS 버전확인
```
[root@Superset ~]# rpm --query centos-release
centos-release-8.0-0.1905.0.9.el8.x86_64
```

## java 설치
> #### java 버전, 설치확인
```
[root@Superset ~]# java -version
bash: java: 명령을 찾을 수 없습니다...
```
#### jdk 설치가능 패키지확인
```
[root@Superset ~]# yum list java*jdk-devel
마지막 메타 데이터 만료 확인 : 0:01:16 전에 2021년 07월 04일 (일) 오후 04시 12분 48초.
사용 가능한 패키지
java-1.8.0-openjdk-devel.x86_64                                                                                       1:1.8.0.292.b10-1.el8_4                                                                                       AppStream
java-11-openjdk-devel.x86_64                                                                                          1:11.0.11.0.9-2.el8_4                                                                                         AppStream
```
#### jdk 설치
```
[root@Superset ~]# yum install -y java-1.8.0-openjdk-devel.x86_64
마지막 메타 데이터 만료 확인 : 0:03:18 전에 2021년 07월 04일 (일) 오후 04시 12분 48초.
종속성이 해결되었습니다.
......
완료되었습니다!
```
#### java 버전, 설치 재확인
```
[root@Superset ~]# java -version
openjdk version "1.8.0_292"
OpenJDK Runtime Environment (build 1.8.0_292-b10)
OpenJDK 64-Bit Server VM (build 25.292-b10, mixed mode)
```
#### JAVA_HOME 설정
```
[root@Superset ~]# readlink -f /usr/bin/javac
/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.292.b10-1.el8_4.x86_64/bin/javac
[root@Superset java-1.8.0-openjdk-1.8.0.292.b10-1.el8_4.x86_64]# vi ~/.bash_profile
JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.292.b10-1.el8_4.x86_64
export JAVA_HOME
[root@Superset java-1.8.0-openjdk-1.8.0.292.b10-1.el8_4.x86_64]# . ~/.bash_profile
[root@Superset java-1.8.0-openjdk-1.8.0.292.b10-1.el8_4.x86_64]# echo $JAVA_HOME
/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.292.b10-1.el8_4.x86_64
```

## git 설치
```
[root@Superset java-1.8.0-openjdk-1.8.0.292.b10-1.el8_4.x86_64]# yum install git
마지막 메타 데이터 만료 확인 : 0:12:31 전에 2021년 07월 04일 (일) 오후 04시 12분 48초.
종속성이 해결되었습니다.
......
완료되었습니다!
[root@Superset java-1.8.0-openjdk-1.8.0.292.b10-1.el8_4.x86_64]# git --version
git version 2.27.0
```

## docker 설치
> #### docker download, yum 설치
```
[root@Superset java-1.8.0-openjdk-1.8.0.292.b10-1.el8_4.x86_64]# wget https://download.docker.com/linux/centos/7/x86_64/stable/Packages/containerd.io-1.3.9-3.1.el7.x86_64.rpm
[root@Superset java-1.8.0-openjdk-1.8.0.292.b10-1.el8_4.x86_64]# wget https://download.docker.com/linux/centos/7/x86_64/stable/Packages/docker-ce-cli-19.03.14-3.el7.x86_64.rpm
[root@Superset java-1.8.0-openjdk-1.8.0.292.b10-1.el8_4.x86_64]# wget https://download.docker.com/linux/centos/7/x86_64/stable/Packages/docker-ce-19.03.14-3.el7.x86_64.rpm
[root@Superset docker]# yum install -y containerd.io-1.3.9-3.1.el7.x86_64.rpm
[root@Superset docker]# yum install -y docker-ce-cli-19.03.14-3.el7.x86_64.rpm
[root@Superset docker]# yum install -y docker-ce-19.03.14-3.el7.x86_64.rpm
[root@Superset docker]# docker --version
Docker version 19.03.14, build 5eb3275d40
```
#### docker 서비스 시작, 테스트
```
[root@Superset docker]# systemctl start docker
[root@Superset docker]# systemctl enable docker
Created symlink /etc/systemd/system/multi-user.target.wants/docker.service → /usr/lib/systemd/system/docker.service.
[root@Superset docker]# docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
b8dfde127a29: Pull complete
Digest: sha256:9f6ad537c5132bcce57f7a0a20e317228d382c3cd61edae14650eec68b2b345c
Status: Downloaded newer image for hello-world:latest
Hello from Docker!
```

## docker-compose 설치
```
[root@Superset docker]# curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   633  100   633    0     0   2285      0 --:--:-- --:--:-- --:--:--  2285
100 12.1M  100 12.1M    0     0  8087k      0  0:00:01  0:00:01 --:--:-- 11.4M
[root@Superset docker]# chmod +x /usr/local/bin/docker-compose
[root@Superset docker]# docker-compose --version
docker-compose version 1.29.2, build 5becea4c
```

## superset 소스(docker파일) download, 서비스 기동
```
[root@Superset ~]# git clone https://github.com/apache/superset.git
[root@Superset ~]# cd superset
[root@Superset superset]# docker-compose -f docker-compose-non-dev.yml up
```
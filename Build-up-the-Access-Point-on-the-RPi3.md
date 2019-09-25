# 2019. 7. 30.

## Question

Q. How to change the address of docker virtual network interface

A. Edit the /etc/default/docker (append —bip option to the DOCKER_OPTS var) ← **it won't work with systemd**

    $ journalctl -t dockerd
    ...
    
    Jul 30 12:36:05 raspberrypi dockerd[512]: time="2019-07-30T12:36:05.294897485+01:00" level=info msg="Default bridge (docker0) is assigned with an IP address 172.17.0.0/16. Daemon option --bip can be used to set a preferred IP address"
    
    ...

A. [https://docs.docker.com/config/daemon/systemd/](https://docs.docker.com/config/daemon/systemd/)

    # /etc/docker/daemon.json
    {
    	"bip": "192.168.1.1/20",
    	"ipv6": false
    }

A value format of the "bip" field is "GATEWAY/MASKBITS"

Q. CGroup 이란?

## Docker Installation on the RPi

    # Downloading a script from the get.docker.com
    $ curl -fsSL [https://get.docker.com](https://get.docker.com/) -o [get-docker.sh](http://get-docker.sh/)
    
    # Change the file mode of the get-docker.sh script
    $ chmod 755 [get-docker.sh](http://get-docker.sh/)
    
    # Run the script
    $ ./get-docker.sh

## Issues

**A조:** RPi0 에서는 Docker 설치 후 실행이 되지 않는 문제가 있음[2]

[Docker Test Result [2]](https://www.notion.so/8266c60e19d94c259ea1045377fa5cb0)

[Private IPv4 Addresses ](https://www.notion.so/8bc19baedf44420e9ee24ec76b6d9c71)

## References

[1] Docker on Raspberry Pi: Getting started, [https://medium.com/@tukai.anirban/docker-on-raspberry-pi-getting-started-c7b403205ecf](https://medium.com/@tukai.anirban/docker-on-raspberry-pi-getting-started-c7b403205ecf)

[2] Docker-CE need updating for raspbian buster, [https://github.com/docker/for-linux/issues/709](https://github.com/docker/for-linux/issues/709)

# 2019. 7. 23
## Objective

실제 구축을 통한 Data Network 에 대한 이해

## References

### Access Point

- [https://blog.djjproject.com/134](https://blog.djjproject.com/134)
- [https://brennanhm.ca/knowledgebase/2016/10/raspberry-pi-access-point-and-captive-portal-without-internet/](https://brennanhm.ca/knowledgebase/2016/10/raspberry-pi-access-point-and-captive-portal-without-internet/)
- [https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md](https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md)

- [https://m.blog.naver.com/PostView.nhn?blogId=minki0127&logNo=220721115360&proxyReferer=https%3A%2F%2Fwww.google.com%2F](https://m.blog.naver.com/PostView.nhn?blogId=minki0127&logNo=220721115360&proxyReferer=https%3A%2F%2Fwww.google.com%2F) (iptabes 명령어 옵션 관련)

### Docker

- [https://docs.docker.com/](https://docs.docker.com/)
- [https://medium.com/edureka/node-js-docker-tutorial-72e7542d69d8](https://medium.com/edureka/node-js-docker-tutorial-72e7542d69d8)
- [https://docs.docker.com/install/linux/docker-ce/ubuntu/](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
- [http://the-eye.eu/public/Books/Programming/Learning Docker [eBook].pdf](http://the-eye.eu/public/Books/Programming/Learning%20Docker%20%5BeBook%5D.pdf)
- [https://blog.hypriot.com/](https://blog.hypriot.com/)
- [https://blog.docker.com/2019/07/intro-guide-to-dockerfile-best-practices/](https://blog.docker.com/2019/07/intro-guide-to-dockerfile-best-practices/)
- [http://www.pyrasis.com/private/2014/11/30/publish-docker-for-the-really-impatient-book](http://www.pyrasis.com/private/2014/11/30/publish-docker-for-the-really-impatient-book) (가장 빨리 만나는 Docker 무료 공개 본)

### docker private registry

- [http://www.kwangsiklee.com/2017/08/사내-docker-저장소registry-구축하기/](http://www.kwangsiklee.com/2017/08/%EC%82%AC%EB%82%B4-docker-%EC%A0%80%EC%9E%A5%EC%86%8Cregistry-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0/)

## Question

- Docker 란 무엇인가?
- Docker Private Registry 구축해보기
- Docker Mirror Registry 구축해보기
- Network Bridge 란 무엇인가?
- IP Masquerading 이란? (NAT)
- iw 명령어는 왜 사용하는걸까?

---

## A 조

### 1. 멤버

### 2. 장비

라즈베리 파이3

### 3. 목표

### 4. 내용

1. 라즈베리 파이 sd 카드[1]
2. 네트워크 상에서 사용중인 IP 사용하기[2]
    - nmap 패키지 설치

            sudo apt-get install nmap

    - 노트북에서 할당 받은 IP 확인

            ifconfig

        현재 노트북에서 할당받은 IP는 192.168.35.92 → 네크워크 IP 대역은 192.168.35.0/24

    - nmap가 네트워크 IP 대역에 해당하는 IP들에게 ping 요청

            nmap -sn 172.30.1.0/24

        응답이 온 IP만 출력해주는데 이 IP들이 현재 네트워크에 접속중인 컴퓨터나 공유기

            Starting Nmap 7.60 ( [https://nmap.org](https://nmap.org/) ) at 2019-07-23 19:33 KST
            Stats: 0:00:27 elapsed; 0 hosts completed (0 up), 256 undergoing Ping Scan
            Ping Scan Timing: About 82.71% done; ETC: 19:34 (0:00:06 remaining)
            Stats: 0:00:29 elapsed; 0 hosts completed (0 up), 256 undergoing Ping Scan
            Ping Scan Timing: About 94.34% done; ETC: 19:34 (0:00:02 remaining)
            Stats: 0:00:38 elapsed; 0 hosts completed (0 up), 256 undergoing Ping Scan
            Ping Scan Timing: About 100.00% done; ETC: 19:34 (0:00:00 remaining)
            Nmap scan report for **172.30.1.8**
            Host is up (0.33s latency).
            Nmap scan report for 172.30.1.11
            Host is up (0.073s latency).
            Nmap scan report for 172.30.1.14
            Host is up (0.26s latency).
            Nmap scan report for YTOY (172.30.1.21)
            Host is up (0.00065s latency).
            Nmap scan report for 172.30.1.24
            Host is up (0.11s latency).
            Nmap scan report for 172.30.1.29
            Host is up (0.0048s latency).
            Nmap scan report for 172.30.1.35
            Host is up (0.11s latency).
            Nmap scan report for 172.30.1.36
            Host is up (0.12s latency).
            Nmap scan report for 172.30.1.38
            Host is up (0.19s latency).
            Nmap scan report for 172.30.1.52
            Host is up (0.31s latency).
            Nmap scan report for 172.30.1.53
            Host is up (0.0095s latency).
            Nmap scan report for _gateway (172.30.1.254)
            Host is up (0.0042s latency).
            Nmap done: 256 IP addresses (12 hosts up) scanned in 39.03 seconds

        → 라즈베리파이가 할당 받은 아이피 **172.30.1.8**

    - SSH로 라즈베리파이에 접속 or putty로 연결

            ssh 172.30.1.8 -l pi

        [](https://www.notion.so/433f1ac6021c4b71b3a38a6880d776d5#f9636ab28a6b4c478095b67481c6ad23)

3. Ubuntu를 Wifi(AP)로 만들어 보기 [3]

- iw 패키지 설치

        sudo apt-get install iw

    iw package → Linux 무선 디바이스 설정 패키지(tool for configuring Linux wireless devices)

- 네트워크 정보 확인

        ifconfig

    네트워크 인터페이스를 설정하는 명령 ([https://m.blog.naver.com/PostView.nhn?blogId=jsky10503&logNo=220744122731&proxyReferer=https%3A%2F%2Fwww.google.com%2F](https://m.blog.naver.com/PostView.nhn?blogId=jsky10503&logNo=220744122731&proxyReferer=https%3A%2F%2Fwww.google.com%2F))

    리눅스 시스템을 네트워크에 연결하려면 IP 주소를 할당 받아야 하는데 같은 네트워크에서 동일한 IP 주소를 가지고 있는 시스템이 있으면 안됨

    네트워크 인터페이스를 설정할 때는 IP 주소와 넷마스크, 브로드캐스트 주소를 함께 설정

    - ifconfig netmask 주소 : 넷마스트 주소 설정
    - ifconfig broadcast 주소 : 브로드캐스트 주소 설정
- Supported interface modes을 확인

        sudo iw list

    무선 랜(wireless devices)의 정보가 나오고 Supported interface modes 항목에 AP가 있는지 확인

    [](https://www.notion.so/433f1ac6021c4b71b3a38a6880d776d5#c60bd83b0c0d4186b11025a94832f920)

- wlan0 정보 확인

        sudo iw wlan0 info

    [](https://www.notion.so/433f1ac6021c4b71b3a38a6880d776d5#514df2ea1b14461a8195d36481a42b7b)

- DHCP를 구성

        sudo apt-get install isc-dhcp-server

    AP로 사용하려면 접속한 Connection에게 IP를 할당해야 함

    ---

- 편집

        vi /etc/dhcp/dhcpd.conf

- hostapd 설치 (host access point daemon)

        sudo apt-get install hostapd

- hostapd로 ([https://melpin.tistory.com/tag/hostapd 설정](https://melpin.tistory.com/tag/hostapd%20%EC%84%A4%EC%A0%95))

        sudo vi /etc/hostapd/hostapd.conf

        

13. /etc/default/hostapd에 앞서 작성한 config 정보를 추가

    $sudo vim /etc/default/hostapd

    DAEMON_CONF="/etc/hostapd/hostapd.conf"

14. hostapd 실행

    $ sudo hostapd -d /etc/hostapd/hostapd.conf
    random: Trying to read entropy from /dev/random
    Configuration file: /etc/hostapd/hostapd.conf
    Line 2: invalid/unknown driver 'rtl8812AU'
    1 errors found in configuration file '/etc/hostapd/hostapd.conf'
    Failed to set up interface with /etc/hostapd/hostapd.conf
    hostapd_init: free iface 0x5605d1e8ceb0
    Failed to initialize interface

ctrl + c 로 종료

15. 백그라운드로 hostapd 실행

    $ sudo systemctl enable hostapd
    $ sudo systemctl start hostapd
    $ sudo systemctl status hostapd

16. 무선 랜카드 network interface 추가

    $ sudo vim /etc/network/interfaces

    auto wlx64e599f214f1
    iface wlx64e599f214f1 inet static
    hostapd /etc/hostapd/hostapd.conf
    address 10.10.0.1
    netmask 255.255.255.0
    wireless-mode Master

17. 무선 랜으로 forwarding

    $ sudo vim /etc/sysctl.conf

    net.ipv4.ip_forward=1
    net.ipv6.conf.all.forwarding=1

18. iptables로 forwarding 명령어 실행

    $ sudo iptables -t nat -L
    $ sudo iptables -t nat -A POSTROUTING -o enp3s0 -j MASQUERADE
    $ sudo iptables -P FORWARD ACCEPT

- iptable 간단 정리

### 5. 결론

### 6. Reference

[1] [https://webnautes.tistory.com/899](https://webnautes.tistory.com/899)

[2] [https://webnautes.tistory.com/1072](https://webnautes.tistory.com/1072)

[3] [https://dejavuqa.tistory.com/284](https://dejavuqa.tistory.com/284)

---

## B 조

### 1. 멤버

### 2. 장비

### 3. 목표

### 4. 내용

### 5. 결론

---

## C 조

### 1. 멤버

### 2. 장비

### 3. 목표

### 4. 내용

### 5. 결론

## 기타

RPi 를 이용해 AP 를 만드는 방법[1] 을 참고하여, AP 를 만든다.

    /etc/wpa_supplicant/wpa_supplicant-wlan0.conf

wpa_supplicant 를 이용해 특정 wlan card 에 대한 ssid 설정을 독립적으로 하고 싶은 경우, 파일 이름 끝에 "-디바이스이름" 을 붙인다.

RPi 에 여러개의 wlan device 가 있는 경우, 특정 device 를 강제로 bringup 하는 방법

    systemctl enable wpa_supplicant@wlan0

/etc/systemd/system/multi-user-target.wants 폴더 밑에, wpa_supplicant@.service 파일의 링크를 생성시켜준다.
at sign 뒤에 따라오는 device name 은 인자로 처리되어, systemd service 스크립트내의 %i 자리로 대체 삽입된다.

wlan0 과 wlan1 사이에 masquerading 을 합니다  [1]. (bridge 를 하는 방식이 아님, wlan 의 경우 bridge 가 되지 않아 꽁수를 써야함 참고 [2])

    raspberrypi:/etc# iptables -t nat -A POSTROUTING -o wlan0 -j MASQUERADE
    raspberrypi:/etc# iptables -A FORWARD -i wlan0 -o wlan1 -m state --state RELATED,ESTABLISHED -j ACCEPT
    raspberrypi:/etc# iptables -A FORWARD -i wlan1 -o wlan0 -j ACCEPT
    raspberrypi:/etc# iptables-save > iptables.ipv4.nat

주의할 점은, AP 로 쓰고자 하는 wlan device 에 대한 wpa_supplicant configuration 이 있으면, ESSID 가 할당되기 때문에, master 로 사용할 수 없게 된다. 그러므로 반드시, /etc/wpa_supplicant  폴더 밑에 device name 이 명시된 configuration 파일 (외부로 나갈 인터페이스) 만 있어야 한다.

다이소에서 판매하는 wlan usb 는 AP 기능을 지원하지 않기 때문에, RPi 3 자체 wifi 를 사용한다.

usb 는 wlan0, RPi3 는 wlan1 으로 잡히고 있었다.

wlan0 은 public 으로 나가는 interface

wlan1 은 AP master interface

## References

[1] [https://frillip.com/using-your-raspberry-pi-3-as-a-wifi-access-point-with-hostapd/](https://frillip.com/using-your-raspberry-pi-3-as-a-wifi-access-point-with-hostapd/)

[2] [https://serverfault.com/questions/152363/bridging-wlan0-to-eth0](https://serverfault.com/questions/152363/bridging-wlan0-to-eth0)

[3] [Setting up a Raspberry Pi as an access point in a standalone network (NAT)](https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md)

# 2019. 7. 16

## Jetson TX2에 Ubuntu 설치하기

1. raspbian 으로 설치,   ubuntu core 는 사용자 계정 등록등의 절차가 있어 모니터가 필요하지만 raspbian 는 없어도 됨.

## Raspberry Pi SDCard flash

1. 파이 부팅 이후 IP 를 찾기 위해 nmap 을 사용함, 로컬 네트워크 내에 브로드캐스팅해서 응답하는 호스트를 찾아 리스트업.

## Question

1. raspbian 은 부트 파티션에 wap_supplicant.conf 설정파일과 ssh 라는 이름의 빈 파일을 넣어두면, 무선랜 설정 및 ssh 초기화가 자동 진행되는데, 이건 어떻게 동작하고 있는 것일까?
    1. fat 파일 시스템이 boot 폴더로 mount 됨
    2. systemd service 중에 /boot 밑에 SSH 파일이 있으면 ssh 초기화 작업을 수행하는 것이 있음
    3. systemd service 중에 /boot/wpa_supplicant.conf 파일이 있으면 etc/wpa_supplicant 밑으로 복사해 넣어주는 작업이 있음
2. raspberry Pi 는 어떻게 부팅이 되는걸까?
    1. [https://wiki.beyondlogic.org/index.php?title=Understanding_RaspberryPi_Boot_Process](https://wiki.beyondlogic.org/index.php?title=Understanding_RaspberryPi_Boot_Process)
    설명이 잘 되어 있습니다.
3. raspberry Pi Zero/2/3/4 spec 비교
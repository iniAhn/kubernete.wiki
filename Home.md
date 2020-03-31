# Welcome to the kubernete wiki!

이번에 도커 관련 문제 발생.

도커 관련 이상 상황 확인
 - Error response from daemon: driver failed programming external connectivity on endpoint drill :  (iptables failed: iptables --wait -t nat -A DOCKER -p tcp -d 0/0 --dport 31010 -j DNAT --to-destination 172.16.0.2:31010 ! -i br-f847b4dce07b: iptables: No chain/target/match by that name.

에러 발생의 하나의 원인으로 보이는 것은 방화벽 문제이다. 

iptables: No chain/target/match by that name docker 로 [구글링](https://www.google.com/search?q=iptables%3A+No+chain%2Ftarget%2Fmatch+by+that+name+docker&oq=iptables%3A+No+chain%2Ftarget%2Fmatch+by+that+name+docker+&aqs=chrome..69i57j69i58j69i60.3366j0j8&sourceid=chrome&ie=UTF-8) 하여 보면 처음에 나오는 
https://sallyhan82.tistory.com/12
와 같다.

내용과 비슷하게 누구의 소행인지는 밝혀지지 않음. 내 소행은 아닌것이 확실한게 난 root 권한이 없다.


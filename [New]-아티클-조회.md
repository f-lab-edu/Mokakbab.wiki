- [로컬 Article 조회 전체 구간 대시보드](https://snapshots.raintank.io/dashboard/snapshot/LPHoQ5O9sXjrePhWQ6058T5Jc3VjdKFF)
- [로컬 Article Plateau 대시보드](https://snapshots.raintank.io/dashboard/snapshot/Fr5E9MmfatrXH7j8ASJUR1s85myyIzsJ)

- RPS 500 ~ 550 유지


## AWS EC2 micro t2 배포환경

```
    ✗ articles status is 200
      ↳  19% — ✓ 10694 / ✗ 45275

     checks.........................: 19.10%  10694 out of 55969
     data_received..................: 104 MB  516 kB/s
     data_received_size.............: avg=2.8s     min=48ms   med=51ms     max=8.41s   p(90)=8.4s     p(95)=8.41s   
     data_sent......................: 13 MB   63 kB/s
     errors.........................: 100.00% 45275 out of 45275
     http_req_blocked...............: avg=10.63ms  min=0s     med=2.95µs   max=19.65s  p(90)=18µs     p(95)=10.35ms 
     http_req_connecting............: avg=10.62ms  min=0s     med=0s       max=19.65s  p(90)=0s       p(95)=10.23ms 
     http_req_duration..............: avg=1.35s    min=0s     med=122.73ms max=50.92s  p(90)=2.97s    p(95)=5.07s   
       { expected_response:true }...: avg=695.75ms min=5.17ms med=53.89ms  max=23.63s  p(90)=835.23ms p(95)=3.34s   
     http_req_failed................: 80.89%  45275 out of 55969
     http_req_receiving.............: avg=124.47µs min=0s     med=27.37µs  max=91.97ms p(90)=140.37µs p(95)=292.24µs
     http_req_sending...............: avg=39.23µs  min=0s     med=9.62µs   max=80.32ms p(90)=43.71µs  p(95)=82.1µs  
     http_req_tls_handshaking.......: avg=0s       min=0s     med=0s       max=0s      p(90)=0s       p(95)=0s      
     http_req_waiting...............: avg=1.35s    min=0s     med=122.24ms max=50.92s  p(90)=2.97s    p(95)=5.07s   
     http_reqs......................: 55969   278.424545/s
     iteration_duration.............: avg=3.42s    min=1s     med=1.45s    max=51.94s  p(90)=6.13s    p(95)=11.87s  
     iterations.....................: 55948   278.320078/s
     request_fails..................: 100.00% 66819 out of 66819
     vus............................: 2       min=2              max=2000
     vus_max........................: 2000    min=2000           max=2000


running (3m21.0s), 0000/2000 VUs, 55948 complete and 21 interrupted iterations
default ✓ [======================================] 0000/2000 VUs  3m0s
```


- [버스터블 인스턴스EC2 부하테스트 결과](https://snapshots.raintank.io/dashboard/snapshot/bvhq6yWlBtS0BpgS8AQkAEan8Rf7kPlu)

<img width="1171" alt="image" src="https://github.com/user-attachments/assets/6b0e8cb8-6daa-428f-8a4e-7eab392d0620" />


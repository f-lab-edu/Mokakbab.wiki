## [아티클]
### 3000램프업
- [3000 대시보드](https://snapshots.raintank.io/dashboard/snapshot/bHum63QyYHi5Cjk4LGav1AqlOWlgFIr8)

```
WARN[0201] Request Failed": dial: i/o timeout"

     ✗ articles status is 200
      ↳  92% — ✓ 68280 / ✗ 5222

     checks.........................: 92.89%  68280 out of 73502
     data_received..................: 611 MB  3.0 MB/s
     data_received_size.............: avg=8.37s   min=8.28s   med=8.41s  max=8.42s  p(90)=8.42s    p(95)=8.42s   
     data_sent......................: 26 MB   130 kB/s
     errors.........................: 100.00% 5222 out of 5222
     http_req_blocked...............: avg=46.15ms min=0s      med=5.87µs max=26.93s p(90)=68.2µs   p(95)=975.16µs
     http_req_connecting............: avg=45.91ms min=0s      med=0s     max=26.93s p(90)=0s       p(95)=0s      
     http_req_duration..............: avg=2.15s   min=0s      med=1.33s  max=1m0s   p(90)=1.84s    p(95)=2.21s   
       { expected_response:true }...: avg=1.55s   min=21.76ms med=1.36s  max=59.97s p(90)=1.8s     p(95)=1.98s   
     http_req_failed................: 7.10%   5222 out of 73502
     http_req_receiving.............: avg=3.16ms  min=0s      med=96.5µs max=1.75s  p(90)=1.63ms   p(95)=3.27ms  
     http_req_sending...............: avg=3.08ms  min=0s      med=16.5µs max=4.14s  p(90)=155.74µs p(95)=535µs   
     http_req_tls_handshaking.......: avg=0s      min=0s      med=0s     max=0s     p(90)=0s       p(95)=0s      
     http_req_waiting...............: avg=2.15s   min=0s      med=1.32s  max=1m0s   p(90)=1.83s    p(95)=2.17s   
     http_reqs......................: 73502   363.238322/s
     iteration_duration.............: avg=3.94s   min=1.02s   med=2.45s  max=1m2s   p(90)=3.29s    p(95)=15.6s   
     iterations.....................: 73481   363.134542/s
     request_fails..................: 100.00% 5222 out of 5222
     vus............................: 8       min=8              max=3000
     vus_max........................: 3000    min=3000           max=3000


running (3m22.4s), 0000/3000 VUs, 73481 complete and 180 interrupted iterations
default ✓ [======================================] 0000/3000 VUs  3m0s
```

## [모각밥참여리스트]


## [회원가입]
```
 ✗ signup status is 201
      ↳  26% — ✓ 450 / ✗ 1243

     checks.........................: 26.58%  450 out of 1693
     data_received..................: 368 kB  1.8 kB/s
     data_received_size.............: avg=503.26ms min=499ms    med=504ms    max=507ms   p(90)=504ms    p(95)=504ms   
     data_sent......................: 572 kB  2.7 kB/s
     errors.........................: 100.00% 1243 out of 1243
     http_req_blocked...............: avg=9.69ms   min=2.54µs   med=10.91ms  max=77.95ms p(90)=16.05ms  p(95)=19.15ms 
     http_req_connecting............: avg=9.46ms   min=0s       med=10.7ms   max=77.73ms p(90)=15.81ms  p(95)=18.65ms 
     http_req_duration..............: avg=52.12s   min=705.01ms med=59.98s   max=1m0s    p(90)=1m0s     p(95)=1m0s    
       { expected_response:true }...: avg=30.39s   min=705.01ms med=30.46s   max=59.97s  p(90)=54.21s   p(95)=57.37s  
     http_req_failed................: 73.41%  1243 out of 1693
     http_req_receiving.............: avg=112.24µs min=0s       med=0s       max=10.08ms p(90)=375.33µs p(95)=498.13µs
     http_req_sending...............: avg=238.73µs min=7.91µs   med=151.95µs max=18.84ms p(90)=387.68µs p(95)=577.94µs
     http_req_tls_handshaking.......: avg=0s       min=0s       med=0s       max=0s      p(90)=0s       p(95)=0s      
     http_req_waiting...............: avg=52.12s   min=703.65ms med=59.98s   max=1m0s    p(90)=1m0s     p(95)=1m0s    
     http_reqs......................: 1693    8.061368/s
     iteration_duration.............: avg=53.06s   min=1.72s    med=1m1s     max=1m1s    p(90)=1m1s     p(95)=1m1s    
     iterations.....................: 1677    7.985182/s
     request_fails..................: 100.00% 1243 out of 1243
     vus............................: 2       min=2            max=1000
     vus_max........................: 1000    min=1000         max=1000


running (3m30.0s), 0000/1000 VUs, 1677 complete and 541 interrupted iterations
default ✓ [======================================] 0000/1000 VUs  3m0s

<img width="939" alt="image" src="https://github.com/user-attachments/assets/4c2702a1-5b56-428c-bfb3-092b46414bb7" />

- CPU 바운드 문제
```

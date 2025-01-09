[Articles]
- 램프업 1500 (2m)
- 램프다운 0 (0m)

```
 ✗ articles status is 200
      ↳  99% — ✓ 8768 / ✗ 7

     checks.........................: 99.92%  8768 out of 8775
     data_received..................: 79 MB   434 kB/s
     data_received_size.............: avg=8.37s    min=8.28s   med=8.41s    max=8.42s    p(90)=8.42s    p(95)=8.42s   
     data_sent......................: 3.3 MB  18 kB/s
     errors.........................: 100.00% 7 out of 7
     http_req_blocked...............: avg=2.31ms   min=0s      med=11.2µs   max=249.55ms p(90)=11.32ms  p(95)=14.04ms 
     http_req_connecting............: avg=2.21ms   min=0s      med=0s       max=241.38ms p(90)=11.05ms  p(95)=13.66ms 
     http_req_duration..............: avg=16.14s   min=0s      med=12.24s   max=1m0s     p(90)=39.32s   p(95)=45.09s  
       { expected_response:true }...: avg=16.11s   min=21.35ms med=12.23s   max=59.15s   p(90)=39.29s   p(95)=45.07s  
     http_req_failed................: 0.07%   7 out of 8775
     http_req_receiving.............: avg=760.23µs min=0s      med=165.75µs max=89.85ms  p(90)=1.38ms   p(95)=2.65ms  
     http_req_sending...............: avg=137.96µs min=0s      med=35.66µs  max=22.93ms  p(90)=225.68µs p(95)=397.05µs
     http_req_tls_handshaking.......: avg=0s       min=0s      med=0s       max=0s       p(90)=0s       p(95)=0s      
     http_req_waiting...............: avg=16.14s   min=0s      med=12.24s   max=1m0s     p(90)=39.32s   p(95)=45.09s  
     http_reqs......................: 8775    48.483773/s
     iteration_duration.............: avg=17.12s   min=1.01s   med=13.21s   max=1m1s     p(90)=40.35s   p(95)=46.11s  
     iterations.....................: 8763    48.417471/s
     request_fails..................: 100.00% 7 out of 7
     vus............................: 3       min=3            max=1499
     vus_max........................: 1500    min=1500         max=1500


running (3m01.0s), 0000/1500 VUs, 8763 complete and 37 interrupted iterations
default ✓ [======================================] 0000/1500 VUs  3m0s
```

- 이는 성능 최대치 한계가 아닌것이다. 
- [램프업 1500 결과 대시보드](https://snapshots.raintank.io/dashboard/snapshot/Q9JgrW0NvQdz8iyUae5cGVKxbxQSVWhA)

## 램프업 2000도 한계치가 아니었음

```
scenarios: (100.00%) 1 scenario, 2000 max VUs, 3m30s max duration (incl. graceful stop):
              * default: Up to 2000 looping VUs for 3m0s over 2 stages (gracefulRampDown: 30s, gracefulStop: 30s)

WARN[0091] The flush operation took higher than the expected set push interval. If you see this message multiple times then the setup or configuration need to be adjusted to achieve a sustainable rate.  output=InfluxDBv1 t=1.393700625s

     ✓ articles status is 200

     checks.........................: 100.00% 33405 out of 33405
     data_received..................: 299 MB  1.7 MB/s
     data_received_size.............: avg=8.37s    min=8.28s   med=8.41s    max=8.42s    p(90)=8.42s    p(95)=8.42s   
     data_sent......................: 13 MB   69 kB/s
     http_req_blocked...............: avg=1.04ms   min=1.2µs   med=8.66µs   max=325.48ms p(90)=148.77µs p(95)=9.59ms  
     http_req_connecting............: avg=966.84µs min=0s      med=0s       max=325.32ms p(90)=0s       p(95)=9.33ms  
     http_req_duration..............: avg=4.62s    min=20.81ms med=2.08s    max=37.2s    p(90)=17.05s   p(95)=21.31s  
       { expected_response:true }...: avg=4.62s    min=20.81ms med=2.08s    max=37.2s    p(90)=17.05s   p(95)=21.31s  
     http_req_failed................: 0.00%   0 out of 33405
     http_req_receiving.............: avg=971.64µs min=11.25µs med=133.37µs max=291.82ms p(90)=1.36ms   p(95)=2.41ms  
     http_req_sending...............: avg=324.94µs min=3.29µs  med=23.66µs  max=351.18ms p(90)=195.79µs p(95)=436.74µs
     http_req_tls_handshaking.......: avg=0s       min=0s      med=0s       max=0s       p(90)=0s       p(95)=0s      
     http_req_waiting...............: avg=4.62s    min=20.36ms med=2.08s    max=37.2s    p(90)=17.05s   p(95)=21.31s  
     http_reqs......................: 33405   184.658894/s
     iteration_duration.............: avg=5.63s    min=1.02s   med=3.08s    max=38.2s    p(90)=18.05s   p(95)=22.31s  
     iterations.....................: 33405   184.658894/s
     vus............................: 7       min=7              max=2000
     vus_max........................: 2000    min=2000           max=2000


running (3m00.9s), 0000/2000 VUs, 33405 complete and 0 interrupted iterations
default ✓ [======================================] 0000/2000 VUs  3m0s
```

- [2000 대시보드](https://snapshots.raintank.io/dashboard/snapshot/6mqzHLMTRL4nA6kwP3o8WGHL0YFJNRsW)


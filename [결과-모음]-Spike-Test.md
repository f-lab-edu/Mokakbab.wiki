[Sign-up]
- 램프업 1500 (2m)
- 램프다운 0 (0m)

- https://snapshots.raintank.io/dashboard/snapshot/qwDLPXsJvxI4Px6KDLxKs4tVxjACzvlR
- [고원지대420](https://snapshots.raintank.io/dashboard/snapshot/fWrVobdXPsRDtazKJ7tT6kBZ7ymVMTzC)
- 데이터 정합성 유지됨
- 성공 요청 24465: member: 124,465, verification_code: 124,466

[article 결과]
- [article 400~500](https://snapshots.raintank.io/dashboard/snapshot/bHum63QyYHi5Cjk4LGav1AqlOWlgFIr8?orgId=0&from=1736419650000&to=1736419690000)
[pariticipation 결과]
- [paritipation 500~600](https://snapshots.raintank.io/dashboard/snapshot/Hc2HdqgCPFTR4LOVhTRnfd5ztGiAgWFn)

[aws sdk 이미지 업로드]
- https://snapshots.raintank.io/dashboard/snapshot/t4oo72gmYBdZS06j2LpVIQVdfyQrXVkU

```
checks.........................: 94.95%  24465 out of 25765
     data_received..................: 9.2 MB  44 kB/s
     data_received_size.............: avg=62.74ms  min=60ms    med=63ms     max=65ms     p(90)=63ms     p(95)=63ms    
     data_sent......................: 6.9 MB  33 kB/s
     errors.........................: 100.00% 1300 out of 1300
     http_req_blocked...............: avg=818.31µs min=1.12µs  med=8.66µs   max=466.83ms p(90)=150.92µs p(95)=7.6ms   
     http_req_connecting............: avg=745.89µs min=0s      med=0s       max=466.5ms  p(90)=0s       p(95)=7.1ms   
     http_req_duration..............: avg=3.91s    min=32.19ms med=1.01s    max=1m0s     p(90)=1.82s    p(95)=59.98s  
       { expected_response:true }...: avg=932.64ms min=32.19ms med=943.51ms max=4.57s    p(90)=1.69s    p(95)=1.83s   
     http_req_failed................: 5.04%   1300 out of 25765
     http_req_receiving.............: avg=202.3µs  min=0s      med=53µs     max=59.69ms  p(90)=303.19µs p(95)=575.36µs
     http_req_sending...............: avg=266.53µs min=3.33µs  med=24.91µs  max=46.89ms  p(90)=280.02µs p(95)=721.95µs
     http_req_tls_handshaking.......: avg=0s       min=0s      med=0s       max=0s       p(90)=0s       p(95)=0s      
     http_req_waiting...............: avg=3.91s    min=31.75ms med=1s       max=1m0s     p(90)=1.82s    p(95)=59.98s  
     http_reqs......................: 25765   122.824564/s
     iteration_duration.............: avg=4.84s    min=1.03s   med=2.01s    max=1m1s     p(90)=2.83s    p(95)=5.05s   
     iterations.....................: 25732   122.667249/s
     request_fails..................: 100.00% 1300 out of 1300
     vus............................: 1       min=1              max=1500
     vus_max........................: 1500    min=1500           max=1500


running (3m29.8s), 0000/1500 VUs, 25732 complete and 1031 interrupted iterations
default ✓ [======================================] 0000/1500 VUs  3m0s
```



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


### 3000램프업
- [3000 대시보드](https://snapshots.raintank.io/dashboard/snapshot/bHum63QyYHi5Cjk4LGav1AqlOWlgFIr8)

```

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

- 애플리케이션 모니터링에 CPU 사용률도 그렇게 높지 않음.
- 데이터베이스 모니터링에 CPU 사용률도 그렇게 높지 않음.
- 애플리케이션에서도 치명적인 에러 로그는 출력되지 않음.
- 부하 테스트시의 60 타임아웃으로 워링이 발생하는것으로 보입니다.
- 애플리케이션 CPU 사용률 50% 메모리 사용률이 70~80%로 높음
- **원인은 RDS의 커넥션 문제인것 같다**

![image](https://github.com/user-attachments/assets/f49fe074-841a-47d3-ab7f-3aa76d328192)


### 커넥션 650 램프업 3000

- 힙메모리 부족 문제 발생

```
<--- JS stacktrace --->

FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory
----- Native stack trace -----

 1: 0xe19de0 node::OOMErrorHandler(char const*, v8::OOMDetails const&) [node]
 2: 0x1240390 v8::Utils::ReportOOMFailure(v8::internal::Isolate*, char const*, v8::OOMDetails const&) [node]
 3: 0x1240667 v8::internal::V8::FatalProcessOutOfMemory(v8::internal::Isolate*, char const*, v8::OOMDetails const&) [node]
 4: 0x146e1a5  [node]
 5: 0x1487a19 v8::internal::Heap::CollectGarbage(v8::internal::AllocationSpace, v8::internal::GarbageCollectionReason, v8::GCCallbackFlags) [node]
 6: 0x145c0e8 v8::internal::HeapAllocator::AllocateRawWithLightRetrySlowPath(int, v8::internal::AllocationType, v8::internal::AllocationOrigin, v8::internal::AllocationAlignment) [node]
 7: 0x145d015 v8::internal::HeapAllocator::AllocateRawWithRetryOrFailSlowPath(int, v8::internal::AllocationType, v8::internal::AllocationOrigin, v8::internal::AllocationAlignment) [node]
 8: 0x1435cee v8::internal::Factory::NewFillerObject(int, v8::internal::AllocationAlignment, v8::internal::AllocationType, v8::internal::AllocationOrigin) [node]
 9: 0x189712c v8::internal::Runtime_AllocateInYoungGeneration(int, unsigned long*, v8::internal::Isolate*) [node]
10: 0x1df17c9  [node]

```


[Sign-Up]
- bcypt salt(2), 1코어 libuv 스레드풀 4개
- https://snapshots.raintank.io/dashboard/snapshot/EeLaToO2SO0FRyyzuN9N3djGtTgJ6hkM
- 데이터 일관성 문제 체크
- 기존 member: 100,000개, verification_code: 100,001개
- 성공한 개수 52333 -> member: 152,333개, verification_code: 152,334개가 있어야 한다.
- 실제 데이터 : member: 152,893개, verification_code: 152,894개 -> 데이터 정합성이 뭔가 안맞다...

```
registerByEmail: 38.399ms
registerByEmail2: 1.752ms
verificationCode: 12.636ms
createMember: 5.636ms

registerByEmail: 27.18ms
registerByEmail2: 1.947ms
verificationCode: 6.24ms
createMember: 2.651ms
```

```
✗ signup status is 201
      ↳  96% — ✓ 52333 / ✗ 2014

     checks.........................: 96.29%  52333 out of 54347
     data_received..................: 20 MB   109 kB/s
     data_received_size.............: avg=62.74ms min=60ms    med=63ms     max=65ms     p(90)=63ms     p(95)=63ms  
     data_sent......................: 14 MB   76 kB/s
     errors.........................: 100.00% 2014 out of 2014
     http_req_blocked...............: avg=12.79ms min=0s      med=24.87µs  max=5.92s    p(90)=539.44µs p(95)=8.58ms
     http_req_connecting............: avg=12.46ms min=0s      med=0s       max=5.91s    p(90)=0s       p(95)=7.2ms 
     http_req_duration..............: avg=3.93s   min=0s      med=3.66s    max=1m0s     p(90)=5.04s    p(95)=5.33s 
       { expected_response:true }...: avg=3.54s   min=44.68ms med=3.67s    max=59.9s    p(90)=4.99s    p(95)=5.22s 
     http_req_failed................: 3.70%   2014 out of 54347
     http_req_receiving.............: avg=1.28ms  min=0s      med=137.95µs max=563.62ms p(90)=1.31ms   p(95)=2.56ms
     http_req_sending...............: avg=2.3ms   min=0s      med=58.62µs  max=532.89ms p(90)=2.05ms   p(95)=7.45ms
     http_req_tls_handshaking.......: avg=0s      min=0s      med=0s       max=0s       p(90)=0s       p(95)=0s    
     http_req_waiting...............: avg=3.93s   min=0s      med=3.65s    max=1m0s     p(90)=5.04s    p(95)=5.32s 
     http_reqs......................: 54347   300.829962/s
     iteration_duration.............: avg=5.13s   min=1.04s   med=4.76s    max=1m1s     p(90)=6.16s    p(95)=6.65s 
     iterations.....................: 54325   300.708184/s
     request_fails..................: 100.00% 2014 out of 2014
     vus............................: 16      min=0              max=3000
     vus_max........................: 3000    min=2049           max=3000


running (3m00.7s), 0000/3000 VUs, 54325 complete and 233 interrupted iterations
default ✓ [======================================] 0000/3000 VUs  3m0s
```

![image](https://github.com/user-attachments/assets/3dd83b01-c135-496b-86b8-4c83de0c41cc)

- cpu 이용률 40%밖에 안된다. 즉, libuv에서 i/o작업을 처리하기전까지 cpu가 놀고 있다.

## 해당 사항이 맞는지 확인을 위해서 테스트용으로 스레드풀을 임시적으로 늘려보기.
- 1코어 CPU를 가졌기 떄문에 실제 프로덕션에서는 이렇게 스레드풀을 늘리는것은 좋지 않다. 많은 컨텍스트 스위칭 비용이 발생할 수 있고 필요없는 놀고 있는 스레드풀이 생김
- UV_THREADPOOL_SIZE=16 node app.js

- https://snapshots.raintank.io/dashboard/snapshot/2gfZ2mOYQXnZMzuUU4SckR2jFsmWeFRZ
- 스레드풀을 늘려주면 에러율은 확실히 줄어드나 duration이나 rps가 크게 개선되진 않는다.
- 스레드풀을 16개로 늘려주니 CPU 이용률은 10%로 굉장히 떨어졌습니다.

```
✗ signup status is 201
      ↳  99% — ✓ 46297 / ✗ 404

     checks.........................: 99.13%  46297 out of 46701
     data_received..................: 17 MB   96 kB/s
     data_received_size.............: avg=62.74ms min=60ms   med=63ms     max=65ms     p(90)=63ms     p(95)=63ms  
     data_sent......................: 12 MB   66 kB/s
     errors.........................: 100.00% 404 out of 404
     http_req_blocked...............: avg=3.86ms  min=0s     med=26.29µs  max=5.87s    p(90)=633.16µs p(95)=8.9ms 
     http_req_connecting............: avg=3.43ms  min=0s     med=0s       max=5.87s    p(90)=0s       p(95)=8.34ms
     http_req_duration..............: avg=4.89s   min=0s     med=4.77s    max=57.53s   p(90)=7.29s    p(95)=8.4s  
       { expected_response:true }...: avg=4.89s   min=44.4ms med=4.94s    max=57.53s   p(90)=7.28s    p(95)=8.37s 
     http_req_failed................: 0.86%   404 out of 46701
     http_req_receiving.............: avg=1.64ms  min=0s     med=161.66µs max=889.08ms p(90)=1.49ms   p(95)=3.09ms
     http_req_sending...............: avg=2.78ms  min=0s     med=61.7µs   max=834.17ms p(90)=1.82ms   p(95)=7.46ms
     http_req_tls_handshaking.......: avg=0s      min=0s     med=0s       max=0s       p(90)=0s       p(95)=0s    
     http_req_waiting...............: avg=4.88s   min=0s     med=4.77s    max=57.42s   p(90)=7.29s    p(95)=8.4s  
     http_reqs......................: 46701   257.744264/s
     iteration_duration.............: avg=5.94s   min=1.04s  med=6.05s    max=58.27s   p(90)=8.49s    p(95)=9.41s 
     iterations.....................: 46671   257.578693/s
     request_fails..................: 100.00% 404 out of 404
     vus............................: 0       min=0              max=3000
     vus_max........................: 3000    min=3000           max=3000


running (3m01.2s), 0000/3000 VUs, 46671 complete and 246 interrupted iterations
default ✓ [======================================] 0000/3000 VUs  3m0s
```

## bcypt제거

- prod3-spike-signup4
https://snapshots.raintank.io/dashboard/snapshot/wT7KXzK0xjkdMH1X0yahXHS10wDFZQpr
```
 ✗ signup status is 201
      ↳  99% — ✓ 79491 / ✗ 42

     checks.........................: 99.94%  79491 out of 79533
     data_received..................: 30 MB   165 kB/s
     data_received_size.............: avg=62.74ms  min=59ms    med=63ms    max=65ms     p(90)=63ms     p(95)=63ms  
     data_sent......................: 21 MB   114 kB/s
     errors.........................: 100.00% 42 out of 42
     http_req_blocked...............: avg=3.08ms   min=0s      med=11.2µs  max=5.93s    p(90)=248.74µs p(95)=1.36ms
     http_req_connecting............: avg=2.81ms   min=0s      med=0s      max=5.93s    p(90)=0s       p(95)=0s    
     http_req_duration..............: avg=2.5s     min=0s      med=2.04s   max=41.53s   p(90)=4.64s    p(95)=5.11s 
       { expected_response:true }...: avg=2.5s     min=37.27ms med=2.04s   max=41.53s   p(90)=4.64s    p(95)=5.11s 
     http_req_failed................: 0.05%   42 out of 79533
     http_req_receiving.............: avg=831.92µs min=0s      med=77.12µs max=699.69ms p(90)=860.31µs p(95)=1.87ms
     http_req_sending...............: avg=1.86ms   min=0s      med=33.2µs  max=1s       p(90)=926.23µs p(95)=4.23ms
     http_req_tls_handshaking.......: avg=0s       min=0s      med=0s      max=0s       p(90)=0s       p(95)=0s    
     http_req_waiting...............: avg=2.49s    min=0s      med=2.04s   max=41.52s   p(90)=4.64s    p(95)=5.1s  
     http_reqs......................: 79533   439.323713/s
     iteration_duration.............: avg=3.52s    min=1.04s   med=3.06s   max=42.63s   p(90)=5.68s    p(95)=6.15s 
     iterations.....................: 79504   439.163523/s
     request_fails..................: 100.00% 42 out of 42
     vus............................: 21      min=3              max=3000
     vus_max........................: 3000    min=3000           max=3000


running (3m01.0s), 0000/3000 VUs, 79504 complete and 46 interrupted iterations
default ✓ [======================================] 0000/3000 VUs  3m0s
```

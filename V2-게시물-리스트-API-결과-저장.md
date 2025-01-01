
## 애플리케이션 레벨 개선

### k6 부하 테스트 결과

#### 결과 디테일

<details>
<summary>결과 디테일 테이블</summary>

| Metric                  | Avg         | Min         | Med         | Max         | P(90)       | P(95)       |
|-------------------------|-------------|-------------|-------------|-------------|-------------|-------------|
| **Checks**              | 100%        | -           | -           | -           | -           | -           |
| **Data Received**       | 756 MB      | -           | -           | -           | -           | -           |
| **Data Received Size**  | 7.82s       | 7.73s       | 7.83s       | 7.9s        | 7.9s        | 7.9s        |
| **Data Sent**           | 34 MB       | -           | -           | -           | -           | -           |
| **Dropped Iterations**  | 0           | -           | -           | -           | -           | -           |
| **HTTP Req Blocked**    | 15.64µs     | 1µs         | 2.83µs      | 21.61ms     | 4.75µs      | 7.62µs      |
| **HTTP Req Connecting** | 10.67µs     | 0s          | 0s          | 21.59ms     | 0s          | 0s          |
| **HTTP Req Duration**   | 7.65ms      | 2.13ms      | 2.95ms      | 375.77ms    | 9.36ms      | 22.04ms     |
| **HTTP Req Receiving**  | 71.14µs     | 11.83µs     | 45.79µs     | 44.16ms     | 98.91µs     | 137.08µs    |
| **HTTP Req Sending**    | 23.85µs     | 2.95µs      | 10.95µs     | 39.68ms     | 22.58µs     | 35.25µs     |
| **HTTP Req Waiting**    | 7.55ms      | 2.04ms      | 2.88ms      | 375.73ms    | 9.19ms      | 21.71ms     |
| **HTTP Requests**       | 90,000      | -           | -           | -           | -           | -           |
| **Iteration Duration**  | 1s          | 1s          | 1s          | 1.37s       | 1.01s       | 1.02s       |
| **Iterations**          | 90,000      | -           | -           | -           | -           | -           |
| **VUs (Virtual Users)** | 33          | 33          | -           | 646         | -           | -           |
| **Max VUs**             | 700         | 700         | -           | 700         | -           | -           |

</details>

- k6 그라파나 시각화
- https://snapshots.raintank.io/dashboard/snapshot/k3Lo3EQqltmqU6aHXEXvaQZxmjBHzqwV

#### 프로 파일링
플레임 그래프
Bubbleprof 그래프


## 데이터베이스 인덱스 설정

### k6 부하 테스트 결과

#### 결과 디테일
결과 디테일 테이블
k6 그라파나 시각화

#### 프로 파일링
플레임 그래프
Bubbleprof 그래프



## participations
- https://snapshots.raintank.io/dashboard/snapshot/byYaKD3zzyqfr86JoMxrF9FeoRYKadHi

### 결과 디테일 테이블

<details>
<summary>자세히 보기</summary>

| Metric                  | Avg         | Min         | Med         | Max         | P(90)       | P(95)       |
|-------------------------|-------------|-------------|-------------|-------------|-------------|-------------|
| **Checks**              | 100%        | -           | -           | -           | -           | -           |
| **Data Received**       | 192 MB      | -           | -           | -           | -           | -           |
| **Data Sent**           | 51 MB       | -           | -           | -           | -           | -           |
| **HTTP Req Blocked**    | 23.28µs     | 0s          | 2.95µs      | 102.94ms    | 5.62µs      | 7.91µs      |
| **HTTP Req Connecting** | 18.19µs     | 0s          | 0s          | 102.88ms    | 0s          | 0s          |
| **HTTP Req Duration**   | 5.72ms      | 349.95µs    | 1.92ms      | 250.45ms    | 6.73ms      | 15.19ms     |
| **HTTP Req Receiving**  | 54.78µs     | 0s          | 38.45µs     | 38.75ms     | 84µs        | 115.5µs     |
| **HTTP Req Sending**    | 23.01µs     | 2.83µs      | 11.29µs     | 33.51ms     | 25.25µs     | 37.54µs     |
| **Iterations**          | 126001      | -           | -           | -           | -           | -           |
| **Iteration Duration**  | 1s          | 1.02ms      | 1s          | 1.32s       | 1s          | 1.01s       |
| **Max VUs**             | -           | 1000        | -           | 1000        | -           | -           |

</details>

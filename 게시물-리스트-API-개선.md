# 📈 **Bubbleprof 분석 결과**

## **[GET] /articles**

### 🔗 **Bubbleprof HTML**  
[🔥 Bubbleprof 보기](https://f-lab-edu.github.io/Mokakbab/clinic-report/v1/v1-articles-bubble.clinic-bubble.html)

---

### **Bubbleprof 갤러리**

| 구간                  | 캡처 이미지                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| **`findAllV2`**       | ![1구간](https://github.com/user-attachments/assets/c1b4af36-2ae2-4a57-8575-ed55c58663c5) |
| **`findOneByEmail`**  | ![2구간](https://github.com/user-attachments/assets/07d33407-91ac-4ff7-9d3b-65f3d09c5859) |
| **`class-transformer`** | ![3구간](https://github.com/user-attachments/assets/522348a3-785d-4bdc-828f-981f5b530889) |
| **`jwt.verify`**      | ![4구간](https://github.com/user-attachments/assets/71ad167b-1fa4-4dc0-b214-1ce02e9e1140) |

---

### 📝 **분석 요약**

#### 1. **쿼리 성능 문제 (`findAllV2`)**  
   - **문제**:  
     - `ArticlesService.findAll2`에서 **비동기 지연 59,295ms (70%)**가 발생.
     - 데이터베이스 쿼리 처리에서 병목 발생.
   - **개선점**:  
     - TypeORM에서 `Raw Query`로 변경하여 복잡한 서브 쿼리와 조인 문제를 최적화.
     - **결과**: 쿼리 실행 시간을 기존 1초에서 500ms로 단축.

#### 2. **JWT 검증 문제 (`BearerTokenGuard`)**  
   - **문제**:  
     - `canActivate`에서 **비동기 지연 59,030ms (79%)** 발생.
     - `findOneByEmail` 호출 시 필요 없는 필드까지 조회.
     - `jwt.verify`를 동기 함수로 호출하여 블로킹 문제 발생.
   - **개선점**:  
     - `findOneByEmail`에서 필요한 필드만 선택적으로 조회하도록 쿼리 수정.
     - `jwt.verify`를 `verifyAsync`로 변경하여 비동기 검증으로 전환.

#### 3. **`class-transformer` 문제**  
   - **문제**:  
     - `class-transformer`를 통한 직렬화 과정에서 비효율적인 객체 변환 발생.
   - **개선점**:  
     - 불필요한 변환 과정을 최소화하거나, 직렬화 로직을 직접 구현하여 효율성을 개선.

#### 4. **JWT 검증 함수 호출 문제 (`jwt.verify`)**  
   - **문제**:  
     - `jwt.verify` 동기 함수 호출로 인해 요청 대기 시간이 증가.
   - **개선점**:  
     - `jwt.verify`를 `verifyAsync`로 비동기 함수로 변경하여 처리 병목 해결.

---

### ✅ **개선 결과**
1. **쿼리 성능 개선**:
   - `Raw Query` 사용 후 **쿼리 실행 시간 50% 감소 (1초 → 500ms)**.
2. **JWT 검증 개선**:
   - `verifyAsync`로 변경 후 동기화 문제 제거 및 응답 속도 개선.
3. **캐싱 도입**:
   - `findOneByEmail` 결과를 캐싱하여 데이터베이스 호출 최소화.

---

### 🔗 **다음 단계**
1. Bubbleprof에서 최적화된 결과 확인 및 추가 병목 식별.
2. `class-transformer` 직렬화 과정의 병목을 제거하는 추가 최적화 작업 수행.
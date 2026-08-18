<h1 data-pm-slice="1 1 []"><span>Mini NPU / MAC 미션 정리</span></h1><h2><span>1. 기능 동작 검증</span></h2><h3><span>1-1. 모드 1에서 3×3 필터 2개와 3×3 패턴 입력 후 MAC 점수/판정/시간(ms)이 출력되는가?</span></h3><p><span>네. 모드 1에서는 사용자가 직접 두 개의 3×3 필터와 하나의 3×3 패턴을 입력합니다.</span></p><p><span>입력된 패턴에 대해 각각의 필터와 MAC 연산을 수행합니다.</span></p><pre dir="ltr"><code dir="ltr"><span>패턴 × Filter A → MAC 점수 A
패턴 × Filter B → MAC 점수 B</span></code></pre><p><span>두 점수를 비교하여 더 높은 쪽을 선택하고, 점수가 허용오차 내에서 같으면 </span><code dir="ltr"><span>판정 불가</span></code><span>로 처리합니다.</span></p><p><span>또한 MAC 연산 실행 전후 시간을 측정하여 밀리초(ms) 단위로 출력합니다.</span></p><p><span>전체 흐름:</span></p><pre dir="ltr"><code dir="ltr"><span>입력
↓
MAC A 계산
↓
MAC B 계산
↓
점수 비교
↓
A / B / 판정 불가
↓
연산 시간 출력</span></code></pre><div><hr></div><h3><span>1-2. 모드 1에서 허용오차 내 동점이 발생했을 때 왜 </span><code dir="ltr"><span>판정 불가</span></code><span>인가?</span></h3><p><span>부동소수점 값은 단순히 다음과 같이 비교하면 예상하지 못한 결과가 발생할 수 있습니다.</span></p><pre dir="ltr"><code dir="ltr"><span>score_a == score_b</span></code></pre><p><span>그래서 다음과 같이 두 점수의 차이를 비교합니다.</span></p><pre dir="ltr"><code dir="ltr"><span>abs(score_a - score_b) &lt;= epsilon</span></code></pre><p><span>예:</span></p><pre dir="ltr"><code dir="ltr"><span>A = 10.000000001
B = 10.000000002</span></code></pre><p><span>컴퓨터 입장에서는 서로 다른 값이지만, 실제 판정에서는 거의 동일한 값이므로 </span><code dir="ltr"><span>판정 불가</span></code><span>로 처리합니다.</span></p><div><hr></div><h3><span>1-3. 모드 1 입력에서 행/열 개수 불일치 또는 숫자 파싱 실패 시 어떻게 처리하는가?</span></h3><p><span>3×3 행렬이라면 각 행에 정확히 숫자 3개가 있어야 합니다.</span></p><pre dir="ltr"><code dir="ltr"><span>1 0 1    → 정상
1 0      → 오류
1 0 1 0  → 오류</span></code></pre><p><span>또한 다음처럼 숫자가 아닌 값이 들어오면 숫자 변환에 실패합니다.</span></p><pre dir="ltr"><code dir="ltr"><span>1 0 a</span></code></pre><p><span>이 경우 </span><code dir="ltr"><span>float()</span></code><span> 또는 </span><code dir="ltr"><span>int()</span></code><span> 변환 과정에서 </span><code dir="ltr"><span>ValueError</span></code><span>가 발생할 수 있습니다.</span></p><p><span>따라서 </span><code dir="ltr"><span>try/except</span></code><span>와 길이 검사를 사용하여 오류 메시지를 출력하고 다시 입력받도록 구성합니다.</span></p><div><hr></div><h3><span>1-4. 모드 2에서 </span><code dir="ltr"><span>patterns</span></code><span> 키에서 N을 추출해 올바른 필터를 선택하는 방법</span></h3><p><span>패턴 키가 다음과 같다고 가정합니다.</span></p><pre dir="ltr"><code dir="ltr"><span>size_5_1
size_5_2
size_13_1
size_25_2</span></code></pre><p><code dir="ltr"><span>_</span></code><span>를 기준으로 나누면:</span></p><pre dir="ltr"><code dir="ltr"><span>parts = pattern_key.split("_")</span></code></pre><p><span>예:</span></p><pre dir="ltr"><code dir="ltr"><span>"size_13_2".split("_")</span></code></pre><p><span>결과:</span></p><pre dir="ltr"><code dir="ltr"><span>["size", "13", "2"]</span></code></pre><p><span>따라서 크기 N은 다음처럼 추출할 수 있습니다.</span></p><pre dir="ltr"><code dir="ltr"><span>size = int(parts[1])</span></code></pre><p><span>그 후 필터 키를 만듭니다.</span></p><pre dir="ltr"><code dir="ltr"><span>filter_key = f"size_{size}"</span></code></pre><p><span>그리고 다음처럼 해당 크기의 필터를 가져옵니다.</span></p><pre dir="ltr"><code dir="ltr"><span>filters[filter_key]</span></code></pre><p><span>전체 흐름:</span></p><pre dir="ltr"><code dir="ltr"><span>size_13_2
   ↓
N = 13
   ↓
size_13
   ↓
13×13 필터 선택</span></code></pre><div><hr></div><h3><span>1-5. expected(</span><code dir="ltr"><span>+</span></code><span>, </span><code dir="ltr"><span>x</span></code><span>)와 filter 키(</span><code dir="ltr"><span>cross</span></code><span>, </span><code dir="ltr"><span>x</span></code><span>)를 표준 라벨로 정규화하는 이유</span></h3><p><span>JSON 내부에서는 같은 의미가 서로 다른 표현으로 들어올 수 있습니다.</span></p><p><span>예:</span></p><pre dir="ltr"><code dir="ltr"><span>"+"      → Cross
"cross"  → Cross
"x"      → X</span></code></pre><p><span>그래서 프로그램 내부에서는 </span><code dir="ltr"><span>normalize_label()</span></code><span>을 통해 모두 표준 라벨로 변환합니다.</span></p><p><span>이렇게 하면 비교 시 다음처럼 단순하게 처리할 수 있습니다.</span></p><pre dir="ltr"><code dir="ltr"><span>expected_label == predicted_label</span></code></pre><div><hr></div><h3><span>1-6. 모드 2에서 동점이 발생했을 때 </span><code dir="ltr"><span>UNDECIDED</span></code><span>이고 FAIL인 이유</span></h3><p><span>모드 1은 사용자에게 보여주는 화면이기 때문에 사람이 이해하기 쉬운 표현인:</span></p><pre dir="ltr"><code dir="ltr"><span>판정 불가</span></code></pre><p><span>를 사용합니다.</span></p><p><span>반면 모드 2는 자동 테스트 및 리포트 모드이므로 표준 결과를 사용합니다.</span></p><pre dir="ltr"><code dir="ltr"><span>Cross
X
UNDECIDED</span></code></pre><p><code dir="ltr"><span>expected</span></code><span>는 보통 Cross 또는 X이므로 실제 결과가 </span><code dir="ltr"><span>UNDECIDED</span></code><span>라면 expected와 일치하지 않습니다.</span></p><p><span>따라서:</span></p><pre dir="ltr"><code dir="ltr"><span>UNDECIDED → FAIL</span></code></pre><p><span>로 집계합니다.</span></p><div><hr></div><h3><span>1-7. 성능 분석 표에서 크기, 평균 시간(ms), 연산 횟수(N²)를 출력하는 이유</span></h3><p><span>N×N 패턴이라면 전체 원소의 개수는 N²개입니다.</span></p><p><span>예:</span></p><pre dir="ltr"><code dir="ltr"><span>3×3   → 9회
5×5   → 25회
13×13 → 169회
25×25 → 625회</span></code></pre><p><span>MAC 연산은 각 위치마다 곱셈과 누적을 수행하므로 연산 횟수를 N²로 볼 수 있습니다.</span></p><p><span>크기별로 10회 실행했다면 평균 시간은 다음처럼 구합니다.</span></p><pre dir="ltr"><code dir="ltr"><span>average = total_time / 10</span></code></pre><p><span>예시 표:</span></p>
크기 | 평균 시간(ms) | 연산 횟수
-- | -- | --
5 | 0.015 | 25
13 | 0.071 | 169
25 | 0.210 | 625

<div><hr></div><h3><span>1-8. 콘솔에서 총 테스트/통과/실패 및 실패 케이스 요약을 출력하는 이유</span></h3><p><span>각 테스트 케이스마다 PASS/FAIL을 판정하고 누적합니다.</span></p><p><span>예:</span></p><pre dir="ltr"><code dir="ltr"><span>총 테스트: 6
통과: 5
실패: 1</span></code></pre><p><span>실패한 케이스는 별도로 저장하여 원인을 확인할 수 있게 합니다.</span></p><p><span>예:</span></p><pre dir="ltr"><code dir="ltr"><span>실패 케이스
- size_13_2
  expected: X
  actual: UNDECIDED</span></code></pre><p><span>단순히 실패 개수만 보는 것이 아니라, </span><strong><span>어떤 테스트가 왜 실패했는지 확인하기 위한 구조</span></strong><span>입니다.</span></p><div><hr></div><h3><span>1-9. README의 </span><code dir="ltr"><span>결과 리포트(실패 원인 + 복잡도)</span></code><span> 섹션에 들어갈 내용</span></h3><p><span>README에는 최소한 다음 내용을 설명할 수 있어야 합니다.</span></p><ul data-spread="false"><li><p><span>전체 테스트 개수</span></p></li><li><p><span>PASS 개수</span></p></li><li><p><span>FAIL 개수</span></p></li><li><p><span>실패한 테스트 이름</span></p></li><li><p><span>expected 값</span></p></li><li><p><span>실제 판정값</span></p></li><li><p><span>실패 원인</span></p></li><li><p><span>epsilon 적용 여부</span></p></li><li><p><span>입력 크기에 따른 실행시간 변화</span></p></li><li><p><span>N² 연산 횟수</span></p></li><li><p><span>시간복잡도 O(N²)</span></p></li><li><p><span>개선 가능한 부분</span></p></li></ul><div><hr></div><h1><span>2. 코드 구조 및 설계</span></h1><h2><span>2-1. MAC 연산 로직 전체 흐름</span></h2><p><span>MAC은 </span><strong><span>Multiply-Accumulate</span></strong><span>의 약자입니다.</span></p><p><span>즉:</span></p><blockquote><p><span>각 위치의 두 값을 곱하고, 그 결과를 계속 누적해서 더하는 연산입니다.</span></p></blockquote><p><span>예:</span></p><pre dir="ltr"><code dir="ltr"><span>패턴
1 0 1
0 1 0
1 0 1

필터
1 0 1
0 1 0
1 0 1</span></code></pre><p><span>각 위치에서 다음 연산을 수행합니다.</span></p><pre dir="ltr"><code dir="ltr"><span>1×1
0×0
1×1
...</span></code></pre><p><span>그리고 모든 결과를 더합니다.</span></p><p><span>코드 구조:</span></p><pre dir="ltr"><code dir="ltr"><span>pattern, filter 입력
↓
행 반복
↓
열 반복
↓
pattern[row][col] * filter[row][col]
↓
total에 누적
↓
total 반환</span></code></pre><p><span>핵심 코드:</span></p><pre dir="ltr"><code dir="ltr"><span>total += pattern[row][col] * filter[row][col]</span></code></pre><div><hr></div><h2><span>2-2. </span><code dir="ltr"><span>patterns</span></code><span> 키에서 N을 추출하고 </span><code dir="ltr"><span>filters</span></code><span>의 </span><code dir="ltr"><span>size_N</span></code><span>과 매칭하는 설계</span></h2><p><span>패턴 키 자체에 크기 정보가 포함되어 있습니다.</span></p><p><span>예:</span></p><pre dir="ltr"><code dir="ltr"><span>size_25_1</span></code></pre><p><span>여기서 </span><code dir="ltr"><span>25</span></code><span>를 추출하여:</span></p><pre dir="ltr"><code dir="ltr"><span>size_25</span></code></pre><p><span>라는 필터 키를 만듭니다.</span></p><p><span>이 방식의 장점:</span></p><ul data-spread="false"><li><p><span>패턴 크기를 별도로 저장할 필요가 없음</span></p></li><li><p><span>별도의 매핑 테이블이 필요 없음</span></p></li><li><p><span>JSON 키 규칙만 유지하면 자동으로 필터 선택 가능</span></p></li><li><p><span>새로운 크기가 추가돼도 확장하기 쉬움</span></p></li></ul><div><hr></div><h2><span>2-3. </span><code dir="ltr"><span>normalize_label()</span></code><span>을 별도 함수로 분리한 이유와 장점</span></h2><p><span>MAC 함수는 계산만 담당합니다.</span></p><pre dir="ltr"><code dir="ltr"><span>MAC → 숫자 점수 계산</span></code></pre><p><span>라벨 함수는 표현 변환만 담당합니다.</span></p><pre dir="ltr"><code dir="ltr"><span>+      → Cross
cross  → Cross
x      → X</span></code></pre><p><span>이렇게 역할을 분리하면 다음 장점이 있습니다.</span></p><ul data-spread="false"><li><p><span>코드 중복 감소</span></p></li><li><p><span>수정 위치가 한 곳으로 제한됨</span></p></li><li><p><span>새로운 라벨 추가가 쉬움</span></p></li><li><p><span>단위 테스트가 쉬움</span></p></li><li><p><span>MAC 계산 코드가 단순해짐</span></p></li><li><p><span>유지보수가 쉬워짐</span></p></li></ul><p><span>이 개념은 **관심사의 분리(Separation of Concerns)**라고 설명할 수 있습니다.</span></p><div><hr></div><h2><span>2-4. 시간 측정 시 I/O를 제외하고 연산 구간만 측정하는 이유</span></h2><p><span>다음 요소까지 포함해서 측정하면 MAC 자체의 성능을 정확히 알 수 없습니다.</span></p><pre dir="ltr"><code dir="ltr"><span>input()
print()
JSON 파일 읽기
MAC 연산</span></code></pre><p><span>사용자 입력 속도나 디스크 속도가 섞이기 때문입니다.</span></p><p><span>그래서 시간 측정 경계를 다음처럼 잡습니다.</span></p><pre dir="ltr"><code dir="ltr"><span>start = time.perf_counter()

calculate_mac(...)

end = time.perf_counter()</span></code></pre><p><span>즉:</span></p><blockquote><p><span>MAC 연산 직전에 측정을 시작하고, MAC 연산 직후에 측정을 종료합니다.</span></p></blockquote><p><span>이렇게 해야 순수 연산 성능을 비교할 수 있습니다.</span></p><div><hr></div><h1><span>3. 핵심 기술 원리 적용</span></h1><h2><span>3-1. MAC 점수가 높을수록 더 유사하다고 판단할 수 있는 이유</span></h2><p><span>패턴과 필터가 같은 위치에서 큰 값을 가지면 곱셈 결과가 커집니다.</span></p><p><span>예를 들어 두 행렬이 같은 위치에서 모두 </span><code dir="ltr"><span>1</span></code><span>이라면:</span></p><pre dir="ltr"><code dir="ltr"><span>1 × 1 = 1</span></code></pre><p><span>이 값이 점수에 누적됩니다.</span></p><p><span>반대로 서로 다른 위치라면:</span></p><pre dir="ltr"><code dir="ltr"><span>1 × 0 = 0</span></code></pre><p><span>처럼 점수에 기여하지 못합니다.</span></p><p><span>따라서 이 미션에서는:</span></p><blockquote><p><span>패턴과 필터의 활성 위치가 많이 일치할수록 MAC 점수가 커지고, 점수가 큰 필터를 더 유사한 모양으로 판단합니다.</span></p></blockquote><p><span>단, 실제 AI 시스템에서는 단순 MAC 값만으로 모든 유사도를 판단하는 것은 아니며, 이 미션은 MAC 원리를 단순화해서 학습하는 구조입니다.</span></p><div><hr></div><h2><span>3-2. 패턴 크기가 N일 때 연산 횟수가 N²로 증가하고 O(N²)인 이유</span></h2><p><span>N×N 행렬에는 총 N²개의 원소가 있습니다.</span></p><p><span>코드 구조가 다음과 같다면:</span></p><pre dir="ltr"><code dir="ltr"><span>for row in range(N):
    for col in range(N):
        ...</span></code></pre><p><span>바깥 반복문이 N번, 안쪽 반복문도 N번 수행됩니다.</span></p><p><span>따라서 전체 반복 횟수는:</span></p><pre dir="ltr"><code dir="ltr"><span>N × N = N²</span></code></pre><p><span>이고 시간복잡도는:</span></p><pre dir="ltr"><code dir="ltr"><span>O(N²)</span></code></pre><p><span>입니다.</span></p><p><span>예를 들어 N이 2배가 되면:</span></p><pre dir="ltr"><code dir="ltr"><span>N → 2N</span></code></pre><p><span>연산량은:</span></p><pre dir="ltr"><code dir="ltr"><span>N² → 4N²</span></code></pre><p><span>이므로 약 4배 증가합니다.</span></p><div><hr></div><h2><span>3-3. 부동소수점 오차가 발생하는 이유와 epsilon이 필요한 이유</span></h2><p><span>컴퓨터는 실수를 2진수 형태로 저장합니다.</span></p><p><span>하지만 </span><code dir="ltr"><span>0.1</span></code><span> 같은 일부 십진수는 2진수로 정확히 표현할 수 없습니다.</span></p><p><span>예:</span></p><pre dir="ltr"><code dir="ltr"><span>0.1 + 0.2</span></code></pre><p><span>결과가 내부적으로 정확한 </span><code dir="ltr"><span>0.3</span></code><span>이 아니라 아주 미세하게 다른 값이 될 수 있습니다.</span></p><p><span>따라서 다음처럼 직접 비교하는 것은 위험할 수 있습니다.</span></p><pre dir="ltr"><code dir="ltr"><span>a == b</span></code></pre><p><span>대신 허용오차를 사용합니다.</span></p><pre dir="ltr"><code dir="ltr"><span>abs(a - b) &lt;= epsilon</span></code></pre><p><code dir="ltr"><span>epsilon</span></code><span>의 의미:</span></p><blockquote><p><span>이 정도의 아주 작은 차이는 계산 오차로 보고 같은 값으로 취급하겠다는 기준입니다.</span></p></blockquote><div><hr></div><h2><span>3-4. 동점 처리 규칙을 mode1과 mode2에서 다르게 둔 이유</span></h2><p><span>기능 목적이 다르기 때문입니다.</span></p><h3><span>Mode 1</span></h3><p><span>사용자가 직접 입력하고 결과를 확인하는 모드입니다.</span></p><p><span>따라서 사람에게 자연스러운 표현을 사용합니다.</span></p><pre dir="ltr"><code dir="ltr"><span>판정 불가</span></code></pre><h3><span>Mode 2</span></h3><p><span>자동 테스트 및 결과 리포트용 모드입니다.</span></p><p><span>따라서 기계적으로 처리하기 쉬운 표준 결과를 사용합니다.</span></p><pre dir="ltr"><code dir="ltr"><span>UNDECIDED</span></code></pre><p><span>정리:</span></p><pre dir="ltr"><code dir="ltr"><span>내부 의미: undecided
사용자 모드: "판정 불가"
테스트 모드: "UNDECIDED"</span></code></pre><p><span>즉 의미는 같지만 </span><strong><span>표현 계층이 다르게 설계된 것</span></strong><span>입니다.</span></p><div><hr></div><h1><span>4. 심층 인터뷰</span></h1><h2><span>4-1. </span><code dir="ltr"><span>data.json</span></code><span>에 새로운 라벨 </span><code dir="ltr"><span>o</span></code><span>가 추가된다면 어떻게 확장할 것인가?</span></h2><p><span>다음 순서로 확장하는 것이 좋습니다.</span></p><h3><span>1단계. 정규화 로직 수정</span></h3><p><code dir="ltr"><span>normalize_label()</span></code><span>에 새로운 표현을 추가합니다.</span></p><p><span>예:</span></p><pre dir="ltr"><code dir="ltr"><span>o
circle
○</span></code></pre><p><span>모두 다음 표준 라벨로 변환합니다.</span></p><pre dir="ltr"><code dir="ltr"><span>Circle</span></code></pre><h3><span>2단계. 필터 추가</span></h3><p><span>Circle을 판별할 새로운 필터를 JSON 또는 프로그램에 추가합니다.</span></p><h3><span>3단계. 판정 로직 수정</span></h3><p><span>현재:</span></p><pre dir="ltr"><code dir="ltr"><span>Cross 점수 vs X 점수</span></code></pre><p><span>에서:</span></p><pre dir="ltr"><code dir="ltr"><span>Cross
X
Circle</span></code></pre><p><span>세 개의 점수를 비교하도록 수정합니다.</span></p><h3><span>4단계. 동점 처리 확장</span></h3><p><span>가장 높은 점수가 여러 개라면 </span><code dir="ltr"><span>UNDECIDED</span></code><span>로 처리합니다.</span></p><h3><span>5단계. 출력 수정</span></h3><p><span>Circle 판정 결과가 사용자와 테스트 결과에 출력될 수 있도록 수정합니다.</span></p><h3><span>6단계. 테스트 추가</span></h3><p><span>다음 테스트를 추가합니다.</span></p><ul data-spread="false"><li><p><span>Circle 정상 판정</span></p></li><li><p><span>Cross 정상 판정</span></p></li><li><p><span>X 정상 판정</span></p></li><li><p><span>Circle과 다른 필터의 동점</span></p></li><li><p><span>잘못된 라벨 입력</span></p></li><li><p><span>새 라벨 정규화 확인</span></p></li></ul><p><span>정리:</span></p><pre dir="ltr"><code dir="ltr"><span>정규화 → 필터 → 판정 → 출력 → 테스트</span></code></pre><div><hr></div><h2><span>4-2. 1000×1000 패턴을 처리하면 어떤 문제가 생기며 어떤 최적화를 우선 적용할 것인가?</span></h2><p><span>1000×1000이면 원소 수는:</span></p><pre dir="ltr"><code dir="ltr"><span>1,000,000개</span></code></pre><p><span>입니다.</span></p><p><span>필터 하나와 비교할 때도 약 백만 개의 위치를 처리해야 합니다.</span></p><h3><span>시간 문제</span></h3><p><span>Python의 이중 </span><code dir="ltr"><span>for</span></code><span>문은 반복문 오버헤드가 크기 때문에 대규모 연산에서 느려질 수 있습니다.</span></p><h3><span>메모리 문제</span></h3><p><span>Python의 일반 </span><code dir="ltr"><span>list</span></code><span>와 </span><code dir="ltr"><span>float</span></code><span> 객체는 값 외에도 객체 관리용 메모리를 사용합니다.</span></p><p><span>따라서 백만 개 이상의 데이터가 들어오면 메모리 사용량도 크게 증가할 수 있습니다.</span></p><h3><span>우선 적용할 최적화</span></h3><p><span>가장 먼저 고려할 것은 </span><strong><span>NumPy 벡터 연산</span></strong><span>입니다.</span></p><p><span>개념적으로:</span></p><pre dir="ltr"><code dir="ltr"><span>np.sum(pattern * filter)</span></code></pre><p><span>처럼 Python 반복문 대신 최적화된 배열 연산을 사용합니다.</span></p><p><span>그다음 고려할 수 있는 방법:</span></p><ul data-spread="false"><li><p><code dir="ltr"><span>float64</span></code><span> 대신 </span><code dir="ltr"><span>float32</span></code><span> 사용</span></p></li><li><p><span>불필요한 데이터 복사 제거</span></p></li><li><p><span>여러 필터를 한 번에 계산</span></p></li><li><p><span>SIMD 활용</span></p></li><li><p><span>멀티스레딩</span></p></li><li><p><span>GPU 활용</span></p></li><li><p><span>NPU 활용</span></p></li></ul><p><span>시험 답변 한 줄:</span></p><blockquote><p><span>Python 이중 반복문을 먼저 미세 최적화하기보다 NumPy 같은 벡터 연산으로 바꾸는 것을 우선 적용하겠습니다.</span></p></blockquote><div><hr></div><h2><span>4-3. CPU의 직렬 처리와 NPU의 병렬 처리 관점에서 대규모 MAC의 병목은 어디에 생기는가?</span></h2><p><span>CPU는 다양한 명령을 처리하는 범용 프로세서입니다.</span></p><p><span>대량의 동일한 MAC 연산이 있을 경우, 제한된 CPU 코어가 많은 연산을 순차적 또는 제한된 병렬 방식으로 처리합니다.</span></p><p><span>반면 NPU는 많은 MAC 연산을 동시에 실행할 수 있도록 설계된 하드웨어입니다.</span></p><p><span>따라서 행렬과 벡터 연산을 대량으로 처리하는 데 유리합니다.</span></p><p><span>하지만 NPU에서도 계산 유닛만 빠르다고 전체 성능이 무조건 빨라지는 것은 아닙니다.</span></p><p><span>중요한 병목 중 하나는 </span><strong><span>메모리 대역폭과 데이터 이동</span></strong><span>입니다.</span></p><pre dir="ltr"><code dir="ltr"><span>메모리
↓
패턴/가중치 전달
↓
MAC 연산 유닛
↓
결과 저장</span></code></pre><p><span>MAC 연산 유닛이 아무리 빠르더라도 필요한 데이터를 충분히 빠르게 공급하지 못하면 연산기가 데이터를 기다리게 됩니다.</span></p><p><span>시험 답변:</span></p><blockquote><p><span>CPU에서는 반복되는 대량 MAC 연산 자체가 주요 병목이 될 수 있고, NPU는 이를 병렬 처리해 개선할 수 있습니다. 다만 병렬 연산기가 많아질수록 데이터를 공급하는 메모리 대역폭과 데이터 이동 비용이 새로운 병목이 될 수 있습니다.</span></p></blockquote><div><hr></div><h1><span>5. 시험 직전 암기 문장</span></h1><p><span>아래 문장은 그대로 말할 수 있을 정도로 익혀두는 것이 좋습니다.</span></p><ol data-spread="true" start="1"><li><p><strong><span>MAC은 각 위치의 값을 곱한 뒤 누적해서 더하는 Multiply-Accumulate 연산입니다.</span></strong></p></li><li><p><strong><span>패턴과 필터의 활성 위치가 많이 일치할수록 곱셈 결과가 누적되므로 MAC 점수가 커집니다.</span></strong></p></li><li><p><strong><span>N×N 패턴은 N²개의 원소를 모두 처리하므로 시간복잡도는 O(N²)입니다.</span></strong></p></li><li><p><code dir="ltr"><strong><span>size_13_2</span></strong></code><strong><span> 같은 패턴 키를 </span></strong><code dir="ltr"><strong><span>_</span></strong></code><strong><span>로 분리하여 13을 추출하고 </span></strong><code dir="ltr"><strong><span>size_13</span></strong></code><strong><span> 필터와 매칭합니다.</span></strong></p></li><li><p><strong><span>라벨 표현이 여러 형태로 들어올 수 있기 때문에 </span></strong><code dir="ltr"><strong><span>normalize_label()</span></strong></code><strong><span>을 통해 Cross와 X 같은 표준 라벨로 변환합니다.</span></strong></p></li><li><p><strong><span>실수는 이진수로 완벽히 표현되지 않을 수 있으므로 직접 비교하지 않고 epsilon 허용오차를 사용합니다.</span></strong></p></li><li><p><strong><span>성능 측정에서는 input, print, JSON 로딩을 제외하고 MAC 연산 직전부터 직후까지만 측정합니다.</span></strong></p></li><li><p><strong><span>NPU는 대량의 MAC을 병렬 처리하는 데 유리하지만, 규모가 커지면 메모리 대역폭과 데이터 이동도 중요한 병목이 됩니다.</span></strong></p></li></ol><div><hr></div><h1><span>6. 시험 전 반드시 볼 코드 문법</span></h1><h2><span>딕셔너리의 key와 value를 동시에 순회</span></h2><pre dir="ltr"><code dir="ltr"><span>for key, value in data.items():
    print(key, value)</span></code></pre><p><code dir="ltr"><span>.items()</span></code><span>는 딕셔너리의 </span><code dir="ltr"><span>key</span></code><span>, </span><code dir="ltr"><span>value</span></code><span>를 한 쌍씩 가져옵니다.</span></p><div><hr></div><h2><span>문자열 분리</span></h2><pre dir="ltr"><code dir="ltr"><span>parts = "size_13_2".split("_")</span></code></pre><p><span>결과:</span></p><pre dir="ltr"><code dir="ltr"><span>["size", "13", "2"]</span></code></pre><div><hr></div><h2><span>epsilon 비교</span></h2><pre dir="ltr"><code dir="ltr"><span>if abs(score_a - score_b) &lt;= epsilon:
    print("동점")</span></code></pre><div><hr></div><h2><span>2차원 행렬 순회</span></h2><pre dir="ltr"><code dir="ltr"><span>for row in range(N):
    for col in range(N):
        total += pattern[row][col] * filter_data[row][col]</span></code></pre><div><hr></div><h2><span>시간 측정</span></h2><pre dir="ltr"><code dir="ltr"><span>import time

start = time.perf_counter()

calculate_mac(...)

end = time.perf_counter()

elapsed_ms = (end - start) * 1000</span></code></pre><div><hr></div><h1><span>7. 한눈에 보는 핵심 흐름</span></h1><pre dir="ltr"><code dir="ltr"><span>data.json 로드
      ↓
filters / patterns 분리
      ↓
patterns.items() 순회
      ↓
pattern key에서 N 추출
      ↓
size_N 필터 선택
      ↓
Cross / X 각각 MAC 계산
      ↓
epsilon 기준으로 점수 비교
      ↓
Cross / X / UNDECIDED 판정
      ↓
expected 라벨 정규화
      ↓
예측값과 expected 비교
      ↓
PASS / FAIL 집계
      ↓
성능 평균 및 N² 출력
      ↓
전체 테스트 결과 요약</span></code></pre>
## Team 7 Dev Docs

### 1. 시나리오 분석

#### a. useCase 정의 및 예상 IO 명세

> <details>
>     <summary>
>        사용자 관점 1
>     </summary>
> 
> <ul>
> <li>사용자는 택시 이용을 위해 출발지/도착지 위치 정보를 설정하여 택시를 호출 할 수 있다.</li>
> <li>사용자는 로그인한 뒤 ‘택시 호출’을 누른다.
> <p>&lt;aside&gt;💡 택시 호출</p>
> <ol>
> <li>Title: 택시 호출</li>
> <li>Actor: 사용자</li>
> <li>Precondition:
> <ul>
> <li>로그인 된 상태</li>
> </ul>
> </li>
> <li>I/O:
> <ul>
> <li>Input:
> 
> 변수명 | 타입 | 설명 | 필수
> -- | -- | -- | --
> userId | Long | 사용자 식별값 | O
> departureLocation | String | 출발지(Kakao API) | O
> arrivalLocation | String | 도착지(Kakao API) | O
> taxiType | ENUM | 택시 종류 | O
> </li>
> </ul>
> </li>
> <li>Main Flow:
> <ul>
> <li>사용자는 앱에서 택시 호출을 요청한다.</li>
> <li>출발지(GPS, 검색어), 도착지(검색어) 위치 정보를 기반으로 택시 배정을 시작한다.</li>
> <li>Kakao API를 이용하여 출발지, 목적지에 대한 동선을 파악하여 예상 금액을 산정하고(Kakao API), 택시 종류와 예상 결제 금액 정보를 제공 받는다.</li>
> <li>택시 종류를 선택하고 내부 결제 시스템을 통해 결제를 진행한다.</li>
> <li>출발지에서 도착지로 이동이 가능한 택시를 배정 받는다.</li>
> <li>Kakao API 예상 금액과 실제 택시 금액(택시 자체 파악 금액)이 상이한 경우(거리, 고속도로 이용료 등) 처리 방법 협의</li>
> </ul>
> </li>
> <li>Postcondition:
> <ul>
> <li>사용자는 택시 호출 요청에 대한 결과로 배정된 택시와 택시 기사정보를 제공받는다.</li>
> </ul>
> </li>
> <li>Alternative Flow:
> <ul>
> <li>현재 매칭 가능한 택시가 없는 경우 호출 실패 메시지를 보여준다.</li>
> <li>결제가 정상적으로 진행되지 않았을 경우, 호출 실패 메시지를 보여준다.</li>
> </ul>
> </li>
> <li>Exceptions:
> <ul>
> <li>검색어로 입력된 위치 정보가 유효하지 않은 경우</li>
> <li>모든 기사가 운행중을 경우(매칭 가능한 택시가 없는 경우)</li>
> </ul>
> </li>
> </ol>
> </li>
> </ul>
> </details>


> <details>
>     <summary>
>        사용자 관점 2
>     </summary>
> 
> 
> <ul>
> <li>사용자는 특정 위치정보를 즐겨찾기로 등록할 수 있다
> <ul>
> <li>
> <p>사용자는 로그인 후 ‘즐겨찾기’ 버튼을 누른다.</p>
> <p>&lt;aside&gt;
> 💡 즐겨찾기 등록</p>
> <ol>
> <li>Title: 특정 위치 즐겨찾기</li>
> <li>Actor: 사용자
> <ul>
> <li>Precondition:
> <ul>
> <li>로그인 된 상태</li>
> </ul>
> </li>
> </ul>
> </li>
> <li>I/O:
> <ul>
> <li>
> <p>Input:</p>
> 
> 변수명 | 타입 | 설명 | 필수
> -- | -- | -- | --
> userId | Long | 사용자 식별값 | O
> addressName(Kakao API 검색어) | String | 위치 정보 이름(검색어) | X
> x | String | X 좌표값, 경위도인 경우 경도(longitude) | O
> y | String | Y 좌표값, 경위도인 경우 위도(latitude) | O
> favoriteLocation | String | 사용자가 설정한 위치정보 이름 | X
> 
> </li>
> </ul>
> </li>
> <li>Main Flow:
> <ul>
> <li>사용자는 앱에서 저장하고자 하는 위치 정보를 저장하기 위해 요청한다.</li>
> <li>시스템은 입력받은 위치 정보를 기반으로 위치정보를 저장한다.</li>
> </ul>
> </li>
> <li>Postcondition:
> <ul>
> <li>사용자는 앱에서 즐겨찾기 요청 후 요청에 대한 결과를 제공받는다.</li>
> </ul>
> </li>
> <li>Alternative Flow:
> <ul>
> <li>즐겨찾고자 하는 위치가 이미 있는 경우, 저장 실패 메시지를 보여준다.</li>
> </ul>
> </li>
> <li>Exceptions:
> <ul>
> <li>검색어로 입력된 위치 정보가 유효하지 않은 경우</li>
> <li>이미 동일한 이름의 장소가 즐겨찾기에 등록되어 있는 경우(x,y 값으로 판별)</li>
> </ul>
> </li>
> </ol>
> </li>
> </ul>
> </li>
> </ul>
> </details>

> <details>
>     <summary>
>        사용자 관점 3
>     </summary>
> 
> <ul>
> <li>사용자는 택시 이용을 위해 사전에 계좌 / 카드 정보를 등록한다.</li>
> <li>사용자는 택시 사용 결제를 위한 계좌를 등록한다.</li>
> 
> <p>&lt;aside&gt;💡 계좌 등록</p>
> <ol>
> <li>Title: 계좌 등록</li>
> <li>Actor: 사용자 
> <ul>
> <li>Precondition:
> <ul>
> <li>로그인 된 상태</li>
> </ul>
> </li>
> </ul>
> </li>
> <li>I/O:</li>
> <ul>
> <li>Input:
> 
> 변수명 | 타입 | 설명 | 필수
> --- | --- | --- | ---
> memberId | Long | 사용자 식별값 | O
> paymentType | Char | 결제 타입 | O
> accountNum | String | 계좌 번호 | O
> accountHolder | String | 예금주 | O
> accountHolderInfo | String | 주민등록번호 앞 7자리 | O
> banKName | String | 은행명 | O
> isDefault | Boolean | 기본 결제 수단 여부 | O
> </li>
> <li>Output:
> 
> 변수명 | 타입 | 설명 | 필수
> --- | --- | --- | ---
> accontNum | String | 계좌 번호 (마스킹) | O
> accountHolder | String | 예금주 | O
> bankName | String | 은행명 | O
> isDefault | Boolean | 기본 결제 수단 여부 | O
> isVerified | Boolean | 결제 유효성 여부 | O
> </li>
> </ul>
> <li>Main Flow:
> <ul>
> <li>사용자는 결제 수단 중 계좌를 선택한다.</li>
> <li>계좌 번호, 예금주, 주민등록번호(앞7자리), 은행명을 입력 후 등록을 요청한다.</li>
> <li>시스템은 입력받은 정보(계좌, 예금주, 주민등록번호, 은행명)을 토대로 계좌의 유효성을 확인한다.</li>
> <li>시스템은 유효성 검증이 완료된 계좌 정보를 저장한다.</li>
> <li>시스템은 등록이 완료된 계좌 정보를 브라우저에 전달한다.</li>
> </ul>
> </li>
> <li>Postcondition:
> <ul>
> <li>사용자는 등록이 완료된 계좌 정보를 확인할 수 있다.</li>
> </ul>
> </li>
> <li>Alternative Flow:
> <ul>
> <li>유효하지 않은 계좌 정보를 입력했을 경우 “유효하지 않은 계좌입니다.” 라는 메시지를 반환한다.</li>
> <li>이미 등록된 계좌 정보를 입력했을 경우 “이미 등록된 계좌입니다.” 라는 메시지를 반환한다.</li>
> </ul>
> </li>
> <li>Exceptions:
> <ul>
> <li>계좌의 유효성 검사는 외부 API(대체 모듈 생성)를 통해 확인한다.</li>
> <li>해당 계좌의 유효성 검사 결과에 따라 메시지가 달라질 수 있다.
> <ul>
> <li>계좌 번호 오류</li>
> <li>계좌 만료</li>
> <li>예금주 오류</li>
> </ul>
> </li>
> </ul>
> </li>
> </ol>
> 
> <li>사용자는 택시 사용 결제를 위한 카드를 등록한다.</li>
> 
> <p>&lt;aside&gt;💡 카드 등록</p>
> <ol>
> <li>Title: 카드 등록</li>
> <li>Actor: 사용자 
> <ul>
> <li>Precondition:
> <ul>
> <li>로그인 된 상태</li>
> </ul>
> </li>
> </ul>
> </li>
> <li>I/O:</li>
> <ul>
> <li>Input:
> 
> 변수명 | 타입 | 설명 | 필수
> --- | --- | --- | ---
> memberId | Long | 사용자 식별값 | O
> paymentType | Char | 결제 타입 | O
> cardNum | String | 카드 번호 | O
> expirationDate | String | 유효 기간 | O
> cvc | Int | cvc | O
> banKName | String | 발급 은행 | O
> isDefault | Boolean | 기본 결제 수단 여부 | O
> </li>
> <li>Output:
> 
> 변수명 | 타입 | 설명 | 필수
> --- | --- | --- | ---
> cardNum | String | 카드 번호 (마스킹) | O
> bankName | String | 발급 은행 | O
> isDefault | Boolean | 기본 결제 수단 여부 | O
> isVerified | Boolean | 결제 유효성 여부 | O
> </li>
> </ul>
> <li>Main Flow:
> <ul>
> <li>사용자는 결제 수단 중 카드를 선택한다.</li>
> <li>카드 번호, 유효 기간, cvc, 발급 은행을 입력 후 등록을 요청한다.</li>
> <li>시스템은 입력받은 정보(카드 번호, 유효 기간, cvc, 발급 은행)를 토대로 카드의 유효성을 확인한다.</li>
> <li>시스템은 유효성 검증이 완료된 카드 정보를 저장한다.</li>
> <li>시스템은 등록이 완료된 카드 정보를 브라우저에 전달한다.</li>
> </ul>
> </li>
> <li>Postcondition:
> <ul>
> <li>사용자는 등록이 완료된 카드 정보를 확인할 수 있다.</li>
> </ul>
> </li>
> <li>Alternative Flow:
> <ul>
> <li>유효하지 않은 카드 정보를 입력했을 경우 “유효하지 않은 카드입니다.” 라는 메시지를 반환한다.</li>
> <li>이미 등록된 카드 정보를 입력했을 경우 “이미 등록된 카드입니다.” 라는 메시지를 반환한다.</li>
> </ul>
> </li>
> <li>Exceptions:
> <ul>
> <li>카드의 유효성 검사는 외부 API(대체 모듈 생성)를 통해 확인한다.</li>
> <li>해당 카드의 유효성 검사 결과에 따라 메시지가 달라질 수 있다.
> <ul>
> <li>카드 번호 오류</li>
> <li>카드 만료</li>
> <li>cvc 오류</li>
> </ul>
> </li>
> </ul>
> </li>
> </ol>
> 
> </ul>
> 
> </details>



<br> 

### 2. TDD ..## 




<br><br>

### 3. 로그백 정책

> #### 1. 로깅 대상
>
> | 대상         | 로깅 형태                                               |
> |--------------|--------------------------------------------------------|
> | method call  | `[시간] [호출 메서드 명] call | [고객 식별값]`        |
> | parameter    | `[시간] {호출 메서드 명} | [고객 식별값]`              |
> | exception    | `[시간] {예외 메시지} {stack trace} | [고객 식별값]`   |
> | sql query    | `[시간] {쿼리 내용} | [고객 식별값]`                   |
>  + 식별 불가 고객: anonymous 처리
> 
> #### 2. 개발 환경 별 로그 레벨
>
> | 환경  | 로깅 정책 |
> |-------|----------|
> | dev   | DEBUG    |
> | prod  | PROD     |
>
> #### 3. 로그 압축 기준
> 
> (1) 생성된지 이틀이 지난 건에 대해
> (2) 용량이 100MB가 넘어간 건에 대해
>
> #### 4. 로그 삭제 기간



<br>



# 앱 개요 및 기능
LINE 메신저 봇을 통해 원하는 항공권 조건을 등록하고, 해당 조건(목표가, 날짜 등)에 부합하는 항공권이 검색되면 자동으로 알림을 받을 수 있는 '항공권 가격 알림 서비스'입니다.

<img width="400" alt="line_screen" src="https://github.com/user-attachments/assets/58625cfc-9482-434a-b357-d4a5a196e500" />

<img width="400" alt="line_s2" src="https://github.com/user-attachments/assets/eb70f0ec-2ebc-4b49-8ed1-5f12d7b118ab" />

# 작동 원리 및 프로세스

- 조건 등록: 사용자가 LINE 챗봇을 통해 출/도착지, 날짜, 목표가 등의 정보를 입력하면, 이 데이터는 사용자의 고유 LINE User ID와 매칭되어 MongoDB에 저장됩니다. (다수의 비행 정보 등록, 조회 및 삭제 가능)
- 자동 검색 (Cron Job): 하루에 지정된 시간(KST 기준 오전 5시, 오후 2시)에 Vercel Cron과 GitHub Actions Scheduler가 백엔드 API를 트리거합니다.
데이터 수집 및 모니터링: 트리거된 서버는 DB에서 활성화된 유저들의 항공 알림 설정(FlightAlert)을 불러온 뒤, SerpApi (Google Flights)를 활용해 가장 저렴한 항공권 가격들을 검색합니다.
- 목표가 도달 알림: 검색된 결과의 최저가가 사용자가 설정해 둔 목표가(Target Price) 이하일 경우에만 해당 유저에게 LINE 메시지로 최적의 항공편 탑 5와 예약 URL을 전송합니다.

# 기술 스택 및 구성 정보

- Server: Vercel (Serverless Functions)
- DB: MongoDB
- Search API: SerpApi (Google Flights)
- Messenger API: LINE Messaging API (Webhook 연동)
- Scheduler: Vercel Cron, GitHub Actions
- Language: Node.js (JavaScript)

# 크론 및 자동화 스케줄

- 오전 5시 (KST): Vercel Cron (0 20 * * * UTC)
- 오후 2시 (KST): GitHub Actions (0 5 * * * UTC)

# DB에 저장되는 정보

- 상태 관리 (UserState): 고객 LINE ID, 현재 채팅 단계(Step), 언어 및 통화 설정 (Language, Currency)
- 항공 정보 (FlightAlert): 출발지/도착지, 비행 타입(왕복/편도), 출국/귀국 날짜, 고객의 목표 가격(Target Price), 알림 활성화 여부

# 알림 발송 시 반환되는 데이터

- 목표 가격을 달성한 최저가 항공편 Top 1~5위 정보 (가격, 항공사, 출발 시간, 경유 여부 등)
- 즉시 해당 검색 결과로 이동할 수 있는 예약(Google Flights) URL
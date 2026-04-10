테스트 환경 : local 컴퓨터<br/><br/>

<details>
<summary><b>📊 베이스라인 테스트 </b></summary>
시스템이 정상적으로 작동하는지, 스크립트에 오류가 없는지 확인하는 단계입니다.<br/><br/>

테스트 조건<br/>
- Vuser (가상 사용자): 1명<br/>
- 시간: 1분<br/>
- 목적: 오류 발생 여부(Error Rate) 확인 및 최소 응답 시간 측정.<br/><br/>

1차 테스트 결과 : 오류
<img width="1000" height="500" alt="{7672C651-184C-483D-9760-21DADED232F4}" src="https://github.com/user-attachments/assets/077fa689-e75e-457f-ab4d-c82591813c16" /><br/><br/>
기능이 실행되는 조건에 맞춰서 스크립트 수정<br/><br/>

2차 베이스라인 테스트 : 성공
<img width="1000" height="500" alt="{6F44213A-B08A-4BFA-9A76-C2419D316CA6}" src="https://github.com/user-attachments/assets/7f155f1b-1b0a-477e-af8d-a51dfd432f9c" />
</details><br/>

<details>
<summary><b>📊 부하 테스트 </b></summary>
예상되는 평상시 트래픽에서 시스템이 얼마나 안정적인지 확인합니다.<br/><br/>

테스트 조건<br/>
- 가상 사용자 : 99명<br/>
- Vuser: 점진적으로 증가 (예: 10 -> 50 -> 100) <br/>
	초기 개수 : 1, 증가 단위 : 10, Ramp-Up 주기 : 30초<br/>
- 시간: 5분<br/>
- 목적: TPS(초당 트랜잭션 수)가 일정하게 유지되는지, 응답 시간이 허용 범위(예: 200ms 이내) 안에 있는지 확인.<br/><br/>

1차 테스트 결과 : 성공
<img width="1721" height="400" alt="{7AB595F6-B200-4169-A6C5-1C865BB23BE4}" src="https://github.com/user-attachments/assets/c5d90fc5-bf72-45dd-a2fc-f66a8e82bb82" />
<br/>
최고 TPS (Peak TPS): 218 <br/>
평균 TPS: 144.6 <br/>
평균 테스트 시간 (Mean Test Time): 618.17ms <br/>
총 실행 테스트: 42,572회 / 에러: 0 <br/>

</details><br/>

<details>
<summary><b>📊 스트레스 테스트</b> </summary>
시스템이 어디서부터 무너지는지 임계점을 찾는 테스트입니다.<br/><br/>

테스트 조건<br/>
- 가상 사용자 : 296명 <br/>
- Vuser: TPS가 더 이상 오르지 않거나 에러가 발생할 때까지 계속 증폭.<br/>
	초기 개수 : 1, 증가 단위 : 20, Ramp-Up 주기 : 30초<br/>
- 시간: 10분<br/>
- 목적: CPU나 메모리 중 어디가 먼저 병목(Bottleneck)이 되는지 확인.<br/><br/>

1차 테스트 결과 : 성공
<img width="1706" height="400" alt="{07E75F07-1307-4666-B308-14D289D0966A}" src="https://github.com/user-attachments/assets/00a34cd5-586f-4a46-a20d-c385aaa4b874" /><br/><br/>

1. 임계점(Breakpoint) 발견 성공<br/>
그래프에서 TPS가 177까지 찍히다가 00:30 수직 낙하<br/>
내 서버는 초당 177건의 입찰까지 처리 가능하고, 그 이상은 어렵다.<br/><br/>

2. 병목 현상(Bottleneck) 확인 성공<br/>
에러율이 0.0%로 확인되며, 서버가 죽어서 응답이 없는 것이 아니라 처리 중이라 응답 시간이 늘어난 것으로 확인된다.<br/><br/>

3. '스트레스 테스트' 목적 달성 성공<br/>
 성공적으로 시스템에 과부하를 주어 성능 저하를 유도했고, 그 과정을 성공했다.<br/><br/>
 
[테스트 결과 요약]<br/>
최대 TPS : 177.0<br/>
임계 지점 : 테스트 시작 후 약 25초 경과 시점 (Vuser 약 40~50명 추정)<br/>
현상 : 특정 부하 이상에서 TPS가 약 70% 급감하며, 평균 응답 시간(MTT)이 400ms에서 1,800ms로 4배 이상 폭증함.<br/>
결론 : 시스템이 다운되지는 않으나 가용 자원이 포화되어 응답 지연이 발생함.<br/>
추구 보완점 : 시스템 다운은 없었으나 특정 부하 지점에서 응답 시간이 4배 이상 폭증하는 병목 현상을 확인했다.<br/>
	이를 해결하기 위해 우선 커넥션 풀(Connection Pool)과 쓰레드(Thread) 설정값을 서비스 규모에 맞게 설정할 예정이다.<br/>
	또한, DB 조회 시 발생하는 지연을 줄이기 위해 인덱스(Index)를 추가하여 전체적인 응답 속도를 개선하고 시스템 임계치를 높일 계획이다.
</details><br/>

<details>
<summary><b>📊 내구성 테스트 </b></summary>
장시간 부하를 주어 메모리 누수나 자원 고갈이 발생하는지 확인합니다.<br/><br/>

테스트 조건<br/>
- Vuser: 40명 <br/>
- 시간: 1시간<br/>
- 목적: 시간이 지날수록 응답 속도가 느려지거나 서버가 꺼지지 않는지 확인.<br/><br/>

1차 테스트 결과 : 성공
<img width="1704" height="400" alt="{6470C785-FED2-4355-89E4-DBAA9B856B04}" src="https://github.com/user-attachments/assets/1ef76bec-018e-4bbe-a532-9a5b4b34711a" />
<br/>
최대 이용 가능한 사용자 수가 40~50명으로 추측되는 상황에서, 40명의 사용자를 우리 서버는 1시간 동안 오류나 병목없이 잘 수행했다.
</details>
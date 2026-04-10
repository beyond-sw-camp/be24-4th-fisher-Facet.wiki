경매 입찰 기능 : 경매 상품에 대해 현재 입찰가보다 높은 금액을 입력하여 입찰을 진행하는 기능입니다.<br/>
<br/>
Method: POST <br/>
Endpoint: /auction/bid <br/>
Authentication: JWT 인증 쿠키 (ATOKEN) 필수 <br/>
<br/>
상품번호, 사용자 번호, 입찰 금액 입력
<img width="1445" height="736" alt="{786FA895-B190-4CD4-8758-FF084AACE1AE}" src="https://github.com/user-attachments/assets/e0d4f64a-55d4-4e29-b550-c6ae2b634112" />
<br/>
유효한 토큰을 보유하고, 입력한 금액이 현재가보다 높은 경우 : 입찰 성공 (2000 ok), 입찰 기록 생성 및 입찰 정보 반환
<img width="1418" height="844" alt="{697F5E5B-1F15-4F04-913C-1A9EB0E995C9}" src="https://github.com/user-attachments/assets/5722d6b5-51c2-452b-a632-8a33ea71e24d" />
<br/><br/>

사용자가 로그인을 안 했거나 토큰이 없을 경우 입찰 실패<br/>
로그 아웃 (로그인을 하지 않았거나, 브라우저에 JWT 쿠키(ATOKEN)가 없는 경우)
<img width="1427" height="939" alt="{37913F3A-FEA3-4BF2-872E-B667F81790F4}" src="https://github.com/user-attachments/assets/e91f6353-50b4-4a16-9ec3-1e1cc17a6e5e" />
입찰 불가능 (500 Internal Server Error )
<img width="1441" height="895" alt="{9B432D6B-FADD-4112-A242-C53AE2F033AF}" src="https://github.com/user-attachments/assets/b3fca5dd-bb5b-4670-b236-334682239dbe" />

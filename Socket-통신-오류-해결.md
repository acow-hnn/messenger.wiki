1. 같은 PC에서 예제 실행 시 메시지 전송 성공
2. Mac(server) -> Windows(client), Windows(server) -> Mac(client) 둘 다 실패
   원인 분석 1. ping 전달 되는 지? Win -> Mac 성공, Mac -> Win 실패..
   원인 분석 2. 127.0.0.1로 해서 안되는 건지? -> 127.0.0.1 대신 192.168.35.xxx ip로 변경해서 사용 -> 성공!!

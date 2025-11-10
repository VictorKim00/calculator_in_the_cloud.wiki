# protocol


- TCP기반의 ASCII 텍스트 프로토콜을 사용한다.
- 모든 요청과 응답은 한 줄 단위로 전송되며, 각 토큰은 공백으로(“ ”) 구분된다.
- 서버는 클라이언트로부터 명령을 수신하면 계산 결과 또는 error메시지를 의미코드와 값필드로 구분하여 응답한다. 	
- HTTP의 Request/Response 구조 및 상태코드 (200, 400)를 참조하여 설계하였다.
- Commands, response, error로 이루어져 있다. Commands는 계산이나 명령을 수행하는 역할을 하고 response는 성공, 실패 여부를 응답한다. Error는 0으로 나누려고 할 때나 argument가 많거나 적을 때 처럼 특수한 상황에서 생기는 error들을 정의했다.

***

## Command 정의
CMD_ADD = "ADD" -> 덧셈 
CMD_SUB = "SUB" -> 뺄셈 
CMD_MUL = "MUL" -> 곱셈 
CMD_DIV = "DIV" -> 나눗셈
CMD_QUIT = "QUIT" -> 종료 
 


## Response 정의는 HTTP의 상태코드를 참고하였다
RES_SUCCESS = "200" -> 계산 성공
RES_ERROR = "400" -> 요청 오류

## Error 정의
ERR_DIV_ZERO = "Divided_by_zero" -> 0으로 나누는 연산 오류
ERR_TOO_MANY_ARGS = "Too_many_arguments" -> 인자가 많음
ERR_TOO_FEW_ARGS = "Too_few_arguments" -> 인자가 적음
ERR_INVALID = "INVALID" -> 유효하지않은 입력값

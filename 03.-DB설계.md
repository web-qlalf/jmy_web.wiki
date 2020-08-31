![DB 물리적 설계](https://user-images.githubusercontent.com/61741925/91766025-dc6f3c80-ec14-11ea-9d8c-39554180057a.png)


※ 암호화
데이터 타입: VARBINARY(64), VARBINARY(16), VARBINARY(50)
이유: 문자열이 암호화될 경우, 어떤 문자가 올지 모르기 때문에 binary형태의 자료형을 선언함. 
적용 범위
1. 회원의 주소, 비밀번호, 전화번호
2. 수취인의 주소, 전화번호
3. 관리자의 비밀번호
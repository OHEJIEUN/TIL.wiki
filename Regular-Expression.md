# <regex(Reular Expression) : 정규표현식>

 ### 1. 패턴화/유효성검사
 ### 2. 패턴을 가진 문자열의 집합을 표현하기 위해 사용하는 표현식이다.
 ### 3. Stephone Cole Kleene이 개발함.
 ### 4. slashes + pattern + slashes + (flag)
  \* flag : 정규표현식의 옵션으로서, 검색방식을 설정<br>
  ex) const str = "abcabc";<br>
  str.match(/a/); -> ["a", index: 0;, input: "abcabc", grou[s: undifined]<br>
  str.match(/a/g); -> ["a", "a"]<br>
  
  | Flag | Meaning | Description |
  | :-- | :-- | :-- |
  | i   | Ignore Case | 대소문자 구별하지 않고 검색 |
  | g  | Global | 문자열 내의 모든 패턴 검색 |
  | m  | Multi Line | 문자열의 행이 바뀌더라도 계속 검색 |
  | y  | sticky | 문자 내 특정 위치에서 검색 |
  
 ### 5. 정규식 체크 메소드
 - '문자열'.match(정규식)<br>
  \- null반환 : 조건에 부합X<br>
 - 정규식.test('문자열')<br>
  \- true반환 : 조건부합O<br>
  \- false반환 : 조건부합X<br>

 ### 6. 문법
  - Groups and ranges
  
  | Sign | Description |
  | :-- | :-- |
  | &#124; | 또는 |
  | ()  | 그룹 |
  | []  | 문자셋, 괄호안의 어떤 문자든 |
  | [^]  | sticky | 부정 문자셋, 괄호안의 어떤 문자가 아닐 때 |
  | (?:) | 찾지만 기억하지는 않음 |
  
  - Quantifiers
  
  | Sign | Description |
  | :-- | :-- |
  | ? | 없거나 있거나(zero or one) |
  | *  | 없거나 있거나 많거나(zero or more) |
  | +  | 하나 또는 많이(one or more) |
  | {n}  | n개 포함 |
  | {min,} | 최소 |
  | {min,max} | 최소, 그리고 최대 |
  
  - Boundary-type
  
  | Sign | Description |
  | :-- | :-- |
  | \b | 단어 경계 |
  | \B  | 단어 경계가 아님 |
  | ^  | 문장의 시작 |
  | $  | 문장의 끝 | 
  
  - Character classes
  
  | Sign | Description |
  | :-- | :-- |
  | \ | 특수 문자가 아닌 문자 |
  | .  | 모든 문자(줄바꿈 문자 제외) |
  | \d  | digit숫자 |
  | \D  | digit숫자아님 |
  | \w | word문자 |
  | \W | word문자아님 |
  | \s | space공백 |
  | \S | space공백 |
 
\*주의<br>
[.] -> .(문자)를 의미O, 모든 문자를 의미X.

```
// 전화번호 정규식 예제
 1) 010-1234-5678
  /\d{2,3}-\d{4}-\d{4}/
 2) 02.2345.6789
  /\d{2,3}[\.]\d{4}[\.]\d{4}/
 3) 010 3456 7899
  /\d{2,3}[ ]\d{4}[ ]\d{4}/
 4) 1,2,3전체 포함
  /\d{2,3}[- .]\d{4}[- .]\d{4}/


// 이메일 정규식 예제
 dream.coder.elloe@gmail.com , hello@daum.net , hello@daum.co.kr 모두 포함
  /[a-zA-Z0-9._+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9.]+/
 -> *는 없거나 많은경우, +는 최소 하나거나 많은경우에 사용한다.


// 유튜브 주소에서 아이디만 찾기
 http://www.youtu.be/-ZClicWm0zM, https://www.youtu.be/-ZClicWm0zM , https://youtu.be/-ZClicWm0zM, youtu.be/-ZClicWm0zM 모두 포함
  /(https?:\/\/)?(www\.)?youtu.be\/([a-zA-Z0-9-]{11})/
 -> group1 = https://, group2 = www. , group3 = -ZClicWm0zM
```

<hr>

* Reference
  - [정규식 도움 사이트](https://regexr.com/5mhou "5mhou")
  - [정규식 강좌](https://m.youtube.com/watch?v=t3M6toIflyQ "드림코딩 정규식 강좌")
  - [참고블로그_1](https://hanamon.kr/javascript-%EC%A0%95%EA%B7%9C%ED%91%9C%ED%98%84%EC%8B%9D-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0-%EA%B0%9C%EB%85%90%ED%8E%B8/ "정규식-사용하기-개념편")
  - [참고블로그_2](https://mirabo.tistory.com/153 "오늘의 코드")
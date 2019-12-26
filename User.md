# 유저정보

# Request

## URL
>[GET] 

## Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|

## Body
| 이름 | 자료형 | 설명 |
|:-------|:----------|:-----|

# Response

## Body

#### SUCCESS
| 이름 | 자료형 | 설명 |
|:-------|:----------|:-----|
|status | Int | 상태 코드 |
|success | Boolean | 성공 여부 |
|message | String | 실행 결과 |
|data | JSON Object | toke json |

##### data   
| 이름 | 자료형 | 설명 | 
|:----|:----|:----| 
| userIdx | Int | 유저 번호 | 
| uuid | Int | 유저 식별자 | 
| password | String | 비밀번호 | 
| salt | String | 솔트 | 
| phoneNum | Int | 전화번호 |  

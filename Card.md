# CARD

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
|data | Array | toke json |

##### data   
| 이름 | 자료형 | 설명 | 
|:----|:----|:----| 
| cardIdx | Int | 카드 번호 | 
| content | String | 카드 내용 | 
| record | String | 카드 음성파일 | 
| cardCnt | Int | 카드 클릭 횟수 | 
| visible | Boolean  | 카드 노출 여부 | 
| serialNum | Int | 카드 일련번호 |
| uuid | String | 유저 식별번호(FK) | 


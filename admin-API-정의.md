## - 공연장 관리 (등록, 읽기, 수정)
|NAME|URI|HTTP METHOD|
|------|---|:---:|
|create|/hall|post| 
|read|/hall|get|
|update|/hall/{hall_id}|put|

| TYPE | FIELD NAME | REQUIRED | EXAMPLE |
|------|---|:---:|---|
|Long|hall_id|O|1|
|String|hall_name|O|yes24 live hall|
|String|address1|X|서울시 광진구|      
|String|address2|X|구천면로 20|
|String|phone_number|X|010-1111-2222|
|String|homepage|X|https://yes24livehall.com/ |
|String|zip|X|04970|.   
     
     

## - 공연 관리 (등록, 읽기, 수정)

|TYPE|URI|HTTP METHOD|
|------|---|:---:|
|create|/product|post| 
|read|/product|get|
|update|/product/{hall_id}|put|

|TYPE|FIELD NAME|REQUIRED|EXAMPLE|
|---|---|:---:|---|
|Long|product_id|O|1|
|String|product_name|O|나훈아 콘서트|
|String|product_explain|X|나훈아의 100주년 기념 콘서트 입니다.|      
|String|product_condition|X|본 상품은 판매 종료되었습니다.|
|String|casting|X|나훈아|


## - 유저 관리 (읽기, 수정)

|TYPE|URI|HTTP METHOD|
|------|---|:---:|
|update|/user/{user_id}|put|## # ### 
|read|/user|get|

|TYPE|FIELD NAME|REQUIRED|EXAMPLE|
|---|---|:---:|---|
|Long|user_id|O|10023|
|String|email|X|gildong2@google.com|      
|String|password|O|secret123!|
|String|phone_number|X|010-3333-4444|
|String|user_name|O|홍길동|
|Integer|password_failcount|X|2|
|String|user_status|X|휴면상태인 계정입니다.|



# Cashtree GameCenter - Partner Server to Server API
- 파트너사 개발자님 안녕하세요.
- Cashtree GameCenter의 Server to Server API 안내입니다.
- 문서에서 ```{``` 와 ```}```로 감싸진 부분은 변수입니다.

----

## 1. 요청
- 모든 API는 http, https 모두 호출 가능하며, 가능하면 POST로 데이터 전달해 주세요.
- API URL은 ```https://api.ctree.id/gamecenter``` 로 시작됩니다.
- 모든 API 요청에는 ```partner``` , ```tm```, ```sig``` 세개의 parameter가 필수입니다.
    - ```partner``` : Partnet Key와 Secret, 시간(ms)을 이용해 생성한 Partner Encrypted Key
    - ```tm``` : ```sig``` 대조 작업을 위한 시간(ms) 값
    - ```sig``` : Partner Secret와 ```tm```, 요청되는 다른 parameter 들을 연결한 문자열을 md5로 구한 해시값 

### 1-1. Partner Enctypted Key : ```partner```
- 파트너사의 연동되는 각 게임들마다 **Partner Key**와 **Partner Secret**이 전달됩니다.
- 대부분의 API 요청에는 ```partner``` 라는 parameter가 전달되어야 합니다. 이 parameter를 **Partner Enctypted Key**라고 부릅니다.
- ```partner``` 값을 생성하는 방법은 아래의 세 문자열을 ```-``` 로 연결합니다.
    - ```{Partner Key}```
    - ```{시간}``` : microtime
    - md5(```{Partner Secret}```^```{시간}```) 값의 일부 스트링 10글자. ```substr(md5(partnerSecret^시간), 4, 10)```
- 결과 예시 : PARTNER_TEST1-1486010841464-e1070ffaeb (Partner Secret : PARTNER_SECRET1)
    - ```md5(PARTNER_SECRET1^1486010841464)``` -> ```3f41e1070ffaeb336742c212e993e9ee```
    - ```substr(3f41e1070ffaeb336742c212e993e9ee, 4, 10)``` -> ```e1070ffaeb```
    - ```PARTNER_TEST1-1486010841464-e1070ffaeb```

----

#### 샘플코드
##### PHP 7.x
```php
function partnerSig($partnerKey, $partnerSecret) : string {
	$time = microtime(true)*1000;
	$sig = substr(md5($partnerSecret.'^'.$time), 4, 10);
	return implode('-', [$partnerKey, $time, $sig]);
}
```

##### JAVA
```java
public String partnerSig(String partnerKey, String partnerSecret) {
    String timestamp = String.valueOf(System.currentTimeMillis());
    return partnerKey + "-" +timestamp + "-" + (md5(partnerSecret + "^" + timestamp).substring(4, 4 + 10));
}

private String md5(String s) {
    try {
        // Create MD5 Hash
        MessageDigest digest = java.security.MessageDigest.getInstance("MD5");
        digest.update(s.getBytes());
        byte messageDigest[] = digest.digest();

        // Create Hex String
        StringBuffer hexString = new StringBuffer();
        for (int i = 0; i < messageDigest.length; i++)
            hexString.append(Integer.toString((messageDigest[i]&0xff) + 0x100, 16).substring(1));
        return hexString.toString();
    } catch (NoSuchAlgorithmException e) {
        e.printStackTrace();
    }
    return "";
}
```

----

### 1-2. Parameter Signature : ```tm``` , ```sig```
- 모든 API 요청은 각 parameter들의 값과 **시간**을 이용해 ```sig``` 라는 값을 생성해서 함께 요청되어야 합니다.
- ```sig``` 값을 생성하는 방법은 **Partner Secret** 문자열과, ```partner``` parameter를 제외한 필수 parameter의 값들을 ```:``` 연결하여 md5 해시값을 구합니다.
- 예를 들어 /gamecenter/api/partner/purchased API에는 ```prod_id```, ```currency```, ```price``` parameter가 필요합니다.
- ```sig``` -> ```md5( PARTNER_SECRET1:시간:{prod_id}:{currency}:{price} )```

----

## 2. API

### 2-1. PartnerPurchased API
- Google Play, 3자 결제 등 인앱 결제가 성공해서 유저의 재화에 변동이 생길때 호출되어야 하는 API입니다.
- 쿠폰 연동이 되어 있는 경우 결제 시 Cashtree Cash로 바꿀수 있는 쿠폰 코드가 생성되어 응답에 포함됩니다.
- URL: https://api.ctree.id/gamecenter/api/partner/purchased
- Parameter
    - (기본) *partner* : **Partner Enctypted Key**
    - (기본) *tm* : 시간(ms)
    - (기본) *sig* : 요청 값 hash. md5({Partner Secret}:{tm}:{prod_id}:{currency}:{price})
    - (필수) **prod_id** : 상품 ID
    - (필수) **currency** : 통화
    - (필수) **price** : 결제금액
    - transaction_id : 결제/영수증 ID
- Sample
    - https://api.ctree.id/gamecenter/api/partner/purchased?partner=PARTNER_TEST1-1486010841464-e1070ffaeb&prod_id=GITEM013&currency=USD&price=0.3&tm=1486010841464&sig=18907bf37f320a3627c1a169c5ac4cc2
- Response
    - 성공 : HTTP STATUS(200), JSON
        - 쿠폰코드가 없는 예:
            - ```{"code":0,"result":{"coupon":"","reward":0},"msg":""}```
        - 응답에 쿠폰 코드가 포함된 예:
            - ```{"code":0,"result":{"coupon":"3FD4D6K3","reward":195},"msg":""}```
    - 실패 : HTTP STATUS(500), 에러 메시지 JSON
        - 예 : ```{"code":500,"msg":"Invalid request","result":{}}```

### 2-2. PartnerCoupons API
- PartnerPurchased API를 통해 생성된 쿠폰을 조회하는 API 입니다.
- URL: https://api.ctree.id/gamecenter/api/partner/coupons
- Parameter
    - (기본) *partner* : **Partner Enctypted Key**
    - (기본) *tm* : 시간(ms)
    - (기본) *sig* : 요청 값 hash. md5({Partner Secret}:{tm}:{prod_id}:{currency}:{price})
    - (필수) **transaction_ids** : 줄바꿈(\n, \r, \r\n 모두 가능)으로 구별된 transaction_id 문자열
- Sample
    - https://api.ctree.id/gamecenter/api/partner/coupons?partner=PARTNER_TEST1-1486010841464-e1070ffaeb&tm=1486010841464&transaction_ids=test_transaction_id1%0Atest_transaction_id2%0Atest_transaction_id3&sig=aec9b70cc18f17c7183215095cc4a4ae
- Response
    - 성공 : HTTP STATUS(200), JSON
        - 예 : ```{"code":0,"result":[{"id":"test_transaction_id1","code":"0000000000","reward":"1"},{"id":"test_transaction_id2","code":"0000000001","reward":"1"},{"id":"test_transaction_id3","code":"0000000002","reward":"1"}],"msg":""}```
    - 실패 : HTTP STATUS(500), 에러 메시지 JSON
        - 예 : ```{"code":500,"msg":"Invalid request","result":{}}```


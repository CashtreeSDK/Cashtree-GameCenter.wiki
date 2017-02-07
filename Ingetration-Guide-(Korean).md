# Ingetration Guide
- 파트너사 개발자님 반갑습니다.
- Cashtree GameCenter SDK를 적용하기 위한 가이드입니다.
- 문의 : rnd@cashtree.id

## Partner Key/Secret
- SDK 및 Server API를 이용하기 위해서는 Partner Key/Secret가 필요합니다.
- 제휴 및 Partner Key/Secret 발급 문의는 rnd@cashtree.id 로 메일 주시면 안내해 드리겠습니다.
- 이미 제휴담당자를 통해 전달되었을 수 있습니다.

## Client SDK
- SDK는 git을 통해서 clone 하시거나 zip 파일로 다운받으실 수 있습니다.
    - https://github.com/CashtreeSDK/Cashtree-GameCenter
- cashtreegame_v1.0.0.jar 파일을 프로젝트에 import 하는 것으로 준비가 됩니다.
    - 네트워크 이용, 디스크 접근 등의 작업이 없기 때문에 추가적인 퍼미션이 필요하지 않습니다.
- ```CashtreeGameCenter.Init``` static method를 통해 초기화 후
- ```CashtreeGameCenter.TrackEvent``` , ```CashtreeGameCenter.TrackCustomEvent``` , ```CashtreeGameCenter.GameResult``` static method를 이용해 특정 이벤트나 게임 결과를 전달할 수 있습니다.
    - 각 method에는 values 라는 string argument를 넘길수 있는데 최대 5개까지 전달할 수 있습니다.
    - values의 경우 각 게임마다 특성이 다르기 때문에 스펙이 정해져 있지 않지만, 모든 인자의 길이는 120 글자 미만이어야 합니다.
    - TrackCustomEvent 의 eventName의 형식은 디렉토리 처럼 입력해야 합니다. ```ev1/ev2/ev3``` 최대 3개의 깊이를 가질수 있고, 각 디렉토리 명의 최대 길이는 120 글자입니다.
    - values, eventName의 스펙은 게임 안밖에서 진행할 이벤트의 종류를 협의하여, 제휴 담당자를 통해 별도로 전달합니다. 

## Server to Server API
- [API Guide](https://github.com/CashtreeSDK/Cashtree-GameCenter/wiki/Partner-Server-to-Server-API-(Korean))
- 특히 보안을 유지하는 정보가 필요한 경우들에 한하여 Server to Server API를 제공합니다.
- HTTP/HTTPS를 통한 REST 형태로 제공됩니다.
- IP 필터링 형태의 인증을 사용하지 않습니다. API Guide 내의 ```Partner Encrypted Key```, ```Parameter Signature``` 생성 방법을 확인해 주십시오. 다소 복잡할 수 있으나 IP가 잦게 변경되는 클라우드 환경에 대응하기 위하여 부득이하게 선택한 방어 방법이니, 어려움이 있으신 경우 언제든지 rnd@cashtree.id 로 연락 주시면 안내해 드리겠습니다.

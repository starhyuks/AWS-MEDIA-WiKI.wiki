1. ts를 묶어서 MP4로 만들어 다운로드는 불가한지요? ts를 받아서 로컬에서 MP4를 생성해야 한다는건지요?
​
AWS로 수신된 영상을 MP4 파일로 만들기 위한 방안으로 아래 1안/2안을 읽어 보시고 검토해 보시면 좋을 것 같습니다.


[1안 - MP4 생성 후 다운로드 방안]

구성 방안
[1] Elemental Link 송출 -> [2] MediaLive 변환 -> [3] S3 저장 (HLS ts 또는 m2ts) -> [4] MediaConvert 변환 -> [4] S3 저장 (MP4) -> 로컬로 다운로드

구성 내용
[2]번 MediaLive 출력 구성에서 S3로 구성 시, HTTP Live Streaming 프로토콜 형식의 ts 저장 또는 m2ts (기본 5분 단위로 단일 파일들을 생성, * 5분 이상으로 설정 가능, 1~2 시간으로도 설정 가능) 형식으로 저장이 가능합니다.
[3]번 MediaConvert 변환 과정에서 S3에 생성된 모든 ts 또는 m2ts를 입력으로 받고, 단일화된 MP4 컨테이너 형식으로 MediaConvert가 트랜스코딩 후 S3에 저장하는 구성이 가능합니다.
[4]번 로컬로 MP4 동영상 파일을 다운로드 이후에는 의도하고 계신 S3에 저장된 원본 (HLS ts 또는 m2ts) 파일과 MediaConvert를 통해 변환된 (MP4) 파일은 삭제해 주시면 됩니다.



[2안 - m2ts 생성 후 다운로드 방안]

구성 방안
[1] Elemental Link 송출 -> [2] MediaLive 변환 -> [3] S3 저장 (m2ts) -> 로컬로 다운로드

구성 내용
[2]번 MediaLive 출력 구성에서 S3로 구성 시, m2ts (기본 5분 단위로 단일 파일을 생성, * 5분 이상으로 설정 가능, 1~2 시간으로도 설정 가능) 단일화된 *.m2ts 형식으로 저장이 됩니다.
[2]번 MediaLive 출력 구성에서 S3로 구성 시, m2ts의 설정 값을 1~2시간 이상으로 지정하여, 단일화된 m2ts 형식으로 다운로드 받는 것이 괜찮으시다면 해당 구성으로 진행 후 S3에 저장된 원본(m2ts) 파일은 다운로드 후 삭제해 주시면 됩니다.




2. 다운로드에 발생하는 트래픽 때문에 클라우드프론트 붙이신건지? 
   AWS에서는 수신된 영상으로 MP4 파일을 만들기 위한 용도로만 사용합니다.
​
다운로드에서 발생하는 트래픽 비용 절감으로 제안드린 것이 맞습니다. 

AWS로 수신된 영상을 MP4 파일로 만들기 위한 방안은 1번 답변을 검토 부탁드립니다.




3. 추가 문의 사항 : 다른 용도로 Live Stream을 받게 되면 GS CDN으로 태우는 방법은 어떻게 되는지요?

입력 받은 Live Stream 신호를 Live Streaming & GS CDN 구성 방안으로 고려하고 계시다면, 미디어 스트리밍 전용 스토리지인 MediaStore와 GS CDN 구성이 가능합니다.
주의 사항으로는 MediaStore -> GS CDN 구간에서 아웃바운드 트래픽 비용이 추가로 발생됩니다. (CloudFront 사용 시 추가 비용 없음)

Live 구성 방안
[1] Elemental Link 송출 -> [2] MediaLive 변환 -> [3] MediaStore 저장 (HLS ts) -> [4] GS CDN 적용 -> [5] 재생


입력 받은 Live Stream 신호를 VOD Streaming or Download & GS CDN 방안으로 고려하고 계시다면, 오브젝트 스토리지인 S3와 GS CDN 구성이 가능합니다.
주의 사항으로는 S3 -> GS CDN 구간에서 아웃바운드 트래픽 비용이 추가로 발생됩니다. (CloudFront 사용 시 추가 비용 없음)

VOD 구성 방안
[1] Elemental Link 송출 -> [2] MediaLive 변환 -> [3] S3 저장 (HLS ts 또는 m2ts) -> [4] GS CDN 적용 -> [5] 재생 & 다운로드




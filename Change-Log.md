# Change Log


## 2.0.1

### Change
- WPHttpStatus의 Initializer 및 Instance Method AccessControl이 변경되었습니다.<br/>
 -> (기존)internal -> (변경)public
- ErrorDescription .server 케이스의 에러 메세지가 에러코드와 메세지가 붙어 있어 식별에 어려움이 있어 메세지 형식을 변경하였습니다.<br/>
 -> ex) 504servererror -> 504: servererror

<br/>

## 2.0.0 

### Change
#### WPNetworkError case

- decodeError → responseHandling
- badRequest → httpStatus
- networkError → server
- simpleError → other

#### errrorDescription

- WPNetworkError case 변경에 따라 수정되었습니다.
- 각 description은 WPNetworkError.swift 파일 참고 부탁드립니다.

#### errorMessageForUser

- WPNetworkError case 변경에 따라 수정되었습니다.
- 모든 case에서 동일한 메세지를 보여주도록 변경되었습니다.
- 서버에서 받은 메세지를 보여줘야 하는 경우, .server케이스를 활용 하시길 바랍니다.
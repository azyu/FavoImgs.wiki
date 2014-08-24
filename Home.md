관트짤줍 Wiki에 어서오세요!

## 소개

* 이 프로그램은 무엇인가요?

 내 트위터의 관심글에 포함된 이미지 파일을 내 PC에 저장합니다. C#으로 개발되었습니다.

## 다운로드
Version 0.4 (2014-08-25)

* [Dropbox](https://db.tt/ULSMXErM) --  권장
* [OneDrive](http://1drv.ms/VMUimS)


## 설치

* Windows에서 설치

 [.NET Framework 4.0](http://www.microsoft.com/ko-kr/download/details.aspx?id=17851) 이상이 설치되어 있어야 합니다.

* Mac OS X / Linux에서 설치

 [Mono](http://www.mono-project.com/download/)가 설치되어 있어야 합니다.

## 사용법

## 사용예제

* 리스트 ‘abcd’에 담긴 이미지를 저장하고 싶어요!
```
FavoImgs.exe --source=list --slug=abcd
```

#### 업데이트 기록
Version 0.4 (2014-08-25)

* 새 기능
  * 리스트와 내 트윗에서 이미지를 가져올 수 있는 기능이 추가되었습니다.
  * (이미지 저장 시, 각각 lists 폴더와 tweets 폴더에 저장됩니다.)
  * 트위터에서 트윗을 가져오지 못할 경우(timeout), 프로그램이 종료되지 않고 재시도하도록 처리하였습니다.
  * 프로그램 정상 종료 시, 처리된 트윗 수,  포함된 이미지 수, 다운로드 된 이미지 수를 표시합니다.

* 알려진 문제
  * 리스트는 최근의 글 약 700-800개만 가져올 수 있습니다.

Version 0.3 (2014-08-02)

* 새 기능
 * 티스토리(Tistory)의 첨부 파일 다운로드를 지원합니다.
 * 트위플(Twipple)의 첨부 파일 다운로드를 지원합니다.
* 버그 수정
 * twitpic 이미지를 잘못 가져오던 문제를 수정하였습니다.
 * --help를 입력하면 도움말을 표시한 채로 프로그램이 실행되는 문제를 수정하였습니다.
 * API 대신 Limit라고 표시되던 오타를 수정하였습니다.

## FAQ

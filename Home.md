관트짤줍 Wiki에 어서오세요!

## 소개

* 이 프로그램은 무엇인가요?

 내 트위터의 관심글에 포함된 이미지 파일을 내 PC에 저장합니다. C#으로 개발되었습니다.

## [다운로드](https://github.com/azyu/FavoImgs/releases)

## 설치

* Windows에서 설치

 [.NET Framework 4.0](http://www.microsoft.com/ko-kr/download/details.aspx?id=17851) 이상이 설치되어 있어야 합니다.

* Mac OS X / Linux에서 설치

 [Mono](http://www.mono-project.com/download/)가 설치되어 있어야 합니다.

## 사용법
1. FavoImgs.exe를 실행하면 최근 3200개의 관심글 및 트윗, 최근 800개의 리스트에 대해 이미지를 다운로드 받습니다.

2. 프로그램을 실행하면 명령 프롬프트 창이 하나 뜹니다. 그리고 이미지를 저장할 폴더를 선택할 수 있는 윈도우가 표시됩니다. 선택하지 않으면 기본적으로 '내 사진' 폴더 안의 FavoImgs 폴더 안에 저장합니다.

3. 잠시 후, 명령 프롬프트에 'ENTER PIN: '이라는 메시지가 표시되면서 기본 브라우저 창이 열립니다. 그리고 트위터 앱 인증을 받는 페이지로 이동합니다.

4. 트위터에 로그인을 마치시면 권한 요청 페이지가 나타납니다. 요청을 승인하시면 웹 브라우저에 **7자리 숫자**가 나타납니다. 이 숫자를 명령 프롬프트에 입력해주시면 됩니다. (ENTER PIN: xxxxxxx 이런 형태로 입력이 되어야 합니다.)

5. 잠시 후, 이미지를 다운로드 받습니다. 이미지 다운로드가 끝나면 프로그램이 종료됩니다.

6. 이후, 다시 실행하게 되면 새로 추가한 관심글에 있는 이미지만 다운로드 받습니다.

## 사용예제
명령 프롬프트에서 입력하시면 됩니다.

명령 프롬프트를 실행하는 방법은 다음과 같습니다.

1. 탐색기로 FavoImgs.exe가 있는 폴더에 이동합니다.

2. 그 상태에서 ALT + D키를 누르고 CMD라고 입력합니다.

3. 잠시 후, 작고 검은 창이 표시됩니다. 이 상태에서 사용예제의 문장을 입력하시면 됩니다.

* 리스트 ‘abcd’에 담긴 이미지를 저장하고 싶어요!
```
FavoImgs.exe --source=list --slug=abcd
```

* 내가 작성한 트윗에 담긴 이미지를 D:\Imgs 폴더에 저장하고 싶어요!
```
FavoImgs.exe --source=tweets --path=D:\Imgs
```

* 특정인 'efgh'의 관심글에 포함된 이미지를 저장하고 싶어요!
```
FavoImgs.exe --screen_name=efgh
```

* 특정인 'efgh'의 트윗에 포함된 이미지를 저장하고 싶어요! 아, 그 사람이 리트윗한 트윗은 빼구요.
```
FavoImgs.exe --source=tweets --screen_name=efgh --exclude_rts
```

* 특정인 'efgh'의 공개 리스트 'abcd'에 포함된 이미지를 저장하고 싶어요!
```
FavoImgs.exe --source=list --slug=abcd --screen_name=efgh
```

* 해쉬태그 '#東條希生誕祭2015'로 검색한 결과에 포함된 이미지를 저장하고 싶어요! 그리고 트윗한 사람 이름으로 폴더 안 만들고 싶어요.
```
FavoImgs.exe --source=search --group=none --query="#東條希生誕祭2015 filter:images -filter:retweets"
```

## 커맨드 라인 명령어 옵션
|옵션|인자|의미|
|:----|:----|:----|
|--screen_name|트위터 계정|대상 트위터 계정을 지정합니다.|
|--exclude_rts|없음|리트윗은 대상에서 제외합니다.|
|--reset_path|없음|파일이 다운로드되는 경로를 초기화 합니다. (혹은 Run_ResetDownloadPath.cmd 파일로 실행)|
|--source|구분자|어떤 트윗에서 이미지를 읽어올 것인지 결정합니다.<br><br>favorites : 관심글에서 가져옵니다. (기본값)<br><br>list : 리스트에서 가져옵니다.<br><br>tweets : 내가 작성한 트윗에서 가져옵니다.<br><br>search: 검색한 트윗에서 가져옵니다.|
|--slug|리스트 이름|특정 리스트의 이름을 지정합니다.|
|--path|경로|다운로드 된 이미지 파일이 저장되는 경로를 지정합니다.|
|--group|구분자|파일 다운로드 시, 파일을 어떻게 나누어 저장할 것인지 결정합니다.<br><br>screen_name : 해당 트윗을 작성한 사람의 계정 이름으로 폴더를 만들고 그곳에 파일을 저장합니다. (기본값)<br>none : 이 기능을 사용하지 않습니다. (0.45 이전 버전의 기본값)|
|--query|검색 쿼리|검색 조건을 설정합니다.|

## [업데이트 기록](https://github.com/azyu/FavoImgs/wiki/Version-History)

## [자주 묻는 질문](https://github.com/azyu/FavoImgs/wiki/FAQ)
#개요
너무 길면 맨 아래 요약이 있으니 그것만 봐도 됌.
##요구사항
- git
- maven
- nodejs
- grunt-cli

##파일설명
- package.json : node 모듈 의존성 파일. `npm init`으로 생성. 추가 필요한 모듈을 `--save-dev`옵션으로 설치하면 여기에 등록된다.
- bower.json   : bower 프론트엔드 의존성 파일. `bower init`으로 생성.
- Gruntfile.js : grunt task 파일. grunt 동작을 이 파일에서 정의한다.

##[frontend-maven](https://github.com/eirslett/frontend-maven-plugin)
- 프론트엔드 툴 설치를 해주는 메이븐 플러그인. nodejs와 npm을 설치하고 `package.json` 에 기록된 모듈들을 설치해 빌드해준다. 하지만 로컬모드로 설치하므로 메이븐 빌드시에만 사용가능하고, 커맨드라인에서 사용하려면 따로 설치해줘야 함.  
pom.xml에 설정하고 `<execution>` 에 goal을 지정하면 해당 모듈을 설치해준다.

#설치
mac용 package manager [Homebrew](http://brew.sh/)가 없다면
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
```

##git clone
적당한 곳에 repository를 클론받거나 eclipse에서 git clone uri 로 가져온다. 현재 프론트엔트 빌드 자동화는 `frontend_setting `branch에 있다.
```sh
$ git clone https://github.com/NHNNEXT/2015-01-HUDIWEB-MARCH4.git
$ git checkout -b origin origin/frontend_setting
```

##maven build
```sh
$ brew install maven
$ mvn eclipse:clean eclipse:eclipse
```
nodejs와 모듈들을 설치 하지 않아도 frontend-maven 플러그인에서 package.json 에 있는 모듈들을 로컬모드로 설치하므로 빌드는 잘 된다.
빌드가 끝나면 각각 모듈과 컴포넌트들을 포함한 폴더들이 다음과 같이 생성된다.
- node
- node_modules
- bower_components


##frontend tools
개발중에 커맨드라인에서 사용할 모듈들은 글로벌 설치(`-g`)를 해줘야 한다.
###nodejs
```sh
$ brew update
$ brew install nodejs
```
###grunt
grunt는 'grunt' 가 아니라 'grunt-cli'를 설치해줘야 한다.
```sh
$ npm update
$ npm install grunt-cli -g
```
###bower
grunt만큼 자주 쓰진 않겠지만, js 라이브러리를 나중에 쉽게 추가하려면 설치한다. (설치하지 않아도 메이븐 플러그인에선 잘 돌아간다.)
```sh
$ npm install bower -g
```

#개발
##grunt task
`grunt clean`을 실행하면 generated file 을 모두 정리한다.
`grunt`를 실행하면 clean 한 후에 다시 빌드한다.
`grunt watch`를 실행하면 파일에 대한 실시간 감시및 동작이 실행된다.

##소스 폴더별 build 및 watch시 동작
|src|dist|설명|
|---|----|---|
|websrc/**/*.html | webapp/WEB-INF/jsp/*.tpl.jsp | template을 이용, 소스 파일 경로를 적용, jsp로 변환하고 브라우저 새로고침.배포 폴더에서 기존의 파일은 *.jsp, 변환된 파일은 *.tpl.jsp로 clean시 *.tpl.jsp만 없어진다.
|websrc/js/**/*.js| webapp/js/**/*.js | js파일이 변경되면 jshint를 실행하고, 목적지 폴더로 복사하고 브라우저 새로고침.
|websrc/css/**/*.css|webapp/css/**/*.css| css 파일이 변경되면 목적지 폴더로 복사하고 브라우저 새로고침.
|websrc/css/**/*.less|webapp/css/**/*.css| less 파일이 변경되면 css로 변환하고, less코드와 sourcemap을 base64 encoding 해서 포함시켜 목적지 폴더에 저장하고 브라우저 새로고침.
|websrc/js/lib   |webapp/js/lib   | js 라이브러리 폴더 - bower로 받은 파일들을 압축해서 여기에 넣음. build시 목적지 폴더로 복사됨.
|websrc/css/lib  |webapp/css/lib   | css 라이브러리 폴더 - bower로 받은 파일들을 압축해서 여기에 넣음.  build시 목적지 폴더로 복사됨.
|websrc/img      |webapp/img       | 파일 변경시 목적지 폴더로 복사되고 브라우저 새로고침|

##TODO
- 실서버 배포시 이미지 압축[issue#35](/NHNNEXT/2015-01-HUDIWEB-MARCH4/issues/35)
- 실서버 배포시 js,css concat & uglify[issue#36](/NHNNEXT/2015-01-HUDIWEB-MARCH4/issues/36)

#요약&&주의사항
1. 깃 클론
2. 메이븐 빌드
3. npm , grunt-cli 글로벌 설치
4. `grunt watch`
5. 소스폴더에서 소스 수정 -> 목적폴더로 자동적용 & 브라우저 새로고침 & js 문법 잔소리해줌
6. 가끔씩 `grunt` 해주면 불필요한 파일이 청소되고 다시 빌드됨
7. jsp는 기존 방법대로 WEB-INF/jsp 에 직접 작업해도 상관 없음 (tpl.jsp만 clean 됨)
8. css는 webapp/css에 작업하면 clean시 날아감. 무조건 websrc에 작업해야함.
9. less는 css와 파일명이 겹치면 안됌.
10. Gruntfile.js 앞부분에 보면 디렉토리명 셋팅이 있음. 구조나 이름을 바꾸고 싶으면 변경하면 됌.
11. Gruntfile.js template 부분에 html에 쓸 수 있는 template 설정이 있음. html 안에서 `<%- 변수명 %>` 형태로 사용 가능. `<%= 변수명 %>` <- 요렇게 하면 html entity escape를 안해줌(text가 아닌 소스 코드 쓸 때).
12. 실서버 배포시 이미지, 파일 압축하는건 아직 안함.
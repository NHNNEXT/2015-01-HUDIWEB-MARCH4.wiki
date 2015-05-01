#angular-route

## 개요
angular.js는 one page app을 만드는데 최적화 되어있고, ng-route 모듈과 ng-view 디렉티브를 이용하면 ajax를 이용한 페이지 이동과 uri 에 따른 파라미터 입력을 받을 수 있다.

##장점
- 사용자입장에서는 페이지 새로고침 없이 서비스의 페이즈를 이동할 수 있어서 빠르고 쾌적함.
- url을 통해서 파라미터를 입력했을 때 페이지 새로고침이나, 뒤로가기 등 해당 url로 직접 들어갔을 때 동기화 문제를 해결하기 쉬움.

##방법
- 이미 프로젝트에 적용된 것
 - ng-route.js 를 로드한다.
  `bower install angular-route --save-dev`

 - index.html 에 element를 하나 만들고, ng-view directive를 적용한다.
    ```html
    <main ng-view></main>
    ```

 - js로 route 설정을 한다.
    ```js
    march4.app.config(['$routeProvider', '$locationProvider', '$controllerProvider', 
        function($routeProvider, $locationProvider) {
            $routeProvider
                .when(....
        });
    ```
 - dynamic controller loading function
    ```js
    function addControllerJs(){
        return {
            load: function($q, $route, $rootScope) {
                var deferred = $q.defer();
                var controllerName = $route.current.$$route.controller;
                $.getScript('/js/'+controllerName+'.js',function(){
                    deferred.resolve();
                });

                return deferred.promise;
            }
        };
    }
    ```

- 새로 페이지를 추가하는 요령(example:dummy)
 - 할 일
      1. html 추가
      2. css or less 추가
      3. controller(js)추가
      4. url mapping

 1. websrc/dummy.html
    ```html
    <h2>dummy</h2>
    <div>content...</div>
    ```
    이 내용이
    `<main ng-view></main>`
    안에 들어가에 된다.

 2. websrc/css/dummy.less
    ```css
    body{background:pink;}
    ```
    html에도 링크를 추가해 준다.
    ```html
    <link rel="stylesheet" href="<%- cssDir %>/dummy.css" />
    <!--<%- cssDir %> <- grunt에서 설정된 css 폴더로 자동 적용해준다.-->
    <h2>dummy</h2>
    <div>content...</div>
    ```
 3. websrc/js/dummyController.js
    ```js
    march4.app.$controllerProvider.register('dummyController',function($scope){
        //agularjs controller named 'dummyController' <-- 파일명과 일치시켜준다.
    });
    ```

 4. websrc/js/urlMapping.js
    ```js
        ....
        .when('/dummy/', {
            templateUrl: '/div/dummy'
            controller: 'dummyController',
            resolve: addControllerJs()
        })
    ```

 5. 보너스: uri에서 파라미터 가져오기
    작성중...
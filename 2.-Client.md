## Structure
ng-memo의 어플리케이션 골격은 아래와 같습니다.
```
src
 ├──app
 │   ├──components
 │   ├──main
 │   ├──styles
 │   ├──templates
 │   ├──index.config.js
 │   ├──index.module.js
 │   ├──index.route.js
 │   ├──index.run.js
 │   └──index.scss
 └──index.html
```

- components: Directive, ngResource, Filter 등의 구현체가 들어있는 디렉토리
- main: 라우팅에 따른 실제 어플리케이션의 화면과 로직이 들어있는 디렉토리
- styles: 공통 style preset(현재 _mixin.scss만 있음)
- templates: 로직이 없고 화면만 있는 컴포넌트가 있는 디렉토리
- index.config.js: Angular 및 서드파티 컴포넌트 설정 파일
- index.module.js: Angular 컴포넌트 인젝트 스크립트
- index.run.js 
- index.scss: root style
- index.html: HTML 기본 골격

## Routing
ng-memo의 사이트 맵은 root 페이지(/), 그리고 메모 페이지(/:memo-id) 두 가지 형태만 가지는 아주 간단한 구조입니다.
```
root(/)
 ├──memo1(/1)
 ├──memo2(/2)
 ├──memo3(/3)
 ├──memo4(/4)
...
```
유효하지 않은 주소로 이동하면 루트페이지로 리다이렉트하며, 그 외 규칙은 없습니다.

## Controllers
컨트롤러는 MainController, MainMemoController 두 가지만 존재하며, MainMemoController는 MainController의 자식입니다.
아래의 화면에서 푸른색이 MainController가 담당하는 영역이고 노란색이 MainMemoController가 담당하는 영역입니다.

![ng-memo controllers](https://github.com/HyunSeob/ng-memo/blob/master/images/ngmemo-control.png?raw=true)

실질적으로는 MainController에서 Memo를 관리하는 작업을 수행하고, MainMemoController에서는 Label을 관리하는 작업을 합니다.

## Components

### Directives

#### ContenteditableDirective
`contenteditable` 요소에 `ng-model`을 사용하게 되면 자동으로 데이터가 바인딩되지 않으므로 수동으로 바인딩하는 디렉티브입니다.
- Restrict: Attribute only
- Require: `ng-model`

#### LabelHandlerDirective
유저가 입력한 키코드를 확인하여 편하게 라벨을 입력하도록 돕는 디렉티브입니다. `enter-key`로 엔터나 탭키가 눌렸을 때, `delete-key`로 delete키가 눌렸을 때의 이벤트를 정의할 수 있습니다.
- Restrict: Attribute only
- Scope: `=labels`, `=ngModel`, `&enterKey`, `&deleteKey`

### Resources

#### MemoResource
Memo 데이터 관련 AJAX 리퀘스트를 보내는 Resource입니다.

##### `Memo.save { memo }`
메모 생성을 요청합니다.
- URL: `/memos`
- Method: POST

##### `Memo.update { memo }`
메모 정보 변경을 요청합니다.
- URL: `/memos/:memo-id`
- Method: PUT

##### `Memo.remove`
메모를 삭제하도록 요청합니다.
- URL: `/memos/:memo-id`
- Method: DELETE

##### `Memo.query`
모든 메모를 불러오도록 요청합니다.
- URL: `/memos`
- Method: GET

##### `Memo.addLabel { memoList, label }`
선택된 메모 리스트에 라벨을 추가하도록 요청합니다.
- URL: `/memos`
- Method: PUT

##### `Memo.removeMemos { memoListString }`
여러 개의 메모를 한 번에 제거하도록 요청합니다.
- URL: `/memos`
- Method: DELETE

#### LabelResource
Label 데이터 관련 AJAX 리퀘스트를 보내는 Resource입니다.

##### `Label.query`
모든 라벨 리스트를 불러오도록 요청합니다.
- URL: `/labels`
- Method: GET

##### `Label.update { label }`
라벨 정보 변경을 요청합니다.
- URL: `/labels/:label-name`
- Method: PUT

### Filters

#### DateTimeFilter
moment.js를 사용해 주어진 시간 값을 `YYYY-MM-DD HH:mm`포맷으로 변환하는 필터입니다.
- Input: isoTimeString
- Output: formattedTimeString

#### LabelFilter
라벨에 적합하지 않은 문자를 제거하는 필터입니다. 라벨 문자열은 오직 한글, 영어, 숫자와 underscore(_)만을 허용합니다.
- Input: String
- Output: LabelString

#### PlainTextFilter
html에 있는 태그나 chracter entities(e.g: &nbsp;) 등을 제거하는 필터입니다.
- Input: htmlString
- Output: plainString

## Templates

### add-label
여러 개의 Memo에 동일한 Label을 한 번에 추가할 때 나타나는 Dialog의 템플릿입니다.

### rename-label
Label의 이름을 변경할 때 나타나는 Dialog의 템플릿입니다.(기능 구현 중)

## Styles

#### _mixin.scss
여러가지 변수 및 Mixin들이 정의된 시트입니다.

##### `transition($transitions...)`
브라우저 벤더 별 prefix transition이 모두 포함된 mixin입니다.

##### `transform($transform)`
브라우저 벤더 별 prefix transform이 모두 포함된 mixin입니다.

##### `ellipsis`
포함하면 overflow 시 말 줄임(...)이 나타납니다.

##### `full-screen`
요소가 상위 relative position 요소 내부 풀 사이즈 영역을 차지하도록 만드는 mixin입니다.

##### `border-radius($radius)`
브라우저 벤더 별 prefix border-radius가 모두 포함된 mixin입니다.

##### `appearance($appearance)`
브라우저 벤더 별 prefix appearance가 모두 포함된 mixin입니다.

##### `vertical-center`
포함하면 상위 relative position 요소 기준으로 중단에 위치합니다. (IE9+)

##### `button`
버튼을 normalize하는 용도로 사용합니다.

##### `text-button`
포함하면 배경색을 제거한 버튼 형태가 됩니다.

##### `default-button`
밝은 회색 버튼을 만드는데 사용하는 mixin입니다.

##### `personal-button`
하늘색 버튼을 만드는데 사용하는 mixin입니다.

##### `warning-button`
분홍색 버튼을 만드는데 사용하는 mixin입니다.

##### `placeholder`
기본적으로 placeholder를 지원하지 않는 `contenteditable` 요소에 포함하면 `placeholder` attribute를 사용할 수 있습니다.

## External Libraries
외부 라이브러리는 제공되는 공식 매뉴얼을 참고하세요.
- [moment.js](http://momentjs.com)
- [Font Awesome](http://fortawesome.github.io/Font-Awesome/)
- [angular-scroll](https://github.com/oblador/angular-scroll)
- [ngDialog](https://github.com/likeastore/ngDialog)
- [angular-toastr](https://github.com/Foxandxss/angular-toastr)
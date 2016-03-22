# Installation
## ng-memo
ng-memo는 Node.js를 필요로 합니다. 따라서 Node.js가 설치되지 않았다면 [다운로드 페이지](https://nodejs.org/en/download/)에서 먼저 Node.js를 설치해주세요. 버전은 v5.x.x(stable)이상을 권장합니다.

Node.js가 설치되었으면 다음과 같이 gulp와 bower를 설치해주세요.
```
npm install -g gulp bower
```

모두 설치되었으면 ng-memo 저장소의 클론을 내려받습니다.
```
git clone https://github.com/HyunSeob/ng-memo.git
```

그리고 내려받은 경로로 들어가서 의존성 모듈을 설치합니다.
```
cd ng-memo && npm install && bower install
```

모든 모듈이 설치되면, gulp를 통해 로컬 서버를 띄울 수 있습니다.
```
gulp serve
```

마지막으로 브라우저에서 `http://localhost:3000/`으로 이동해 실행을 확인할 수 있습니다.

## ng-memo-server
ng-memo를 로컬에서 정상적으로 테스트하기 위해서는 [ng-memo-server](https://github.com/HyunSeob/ng-memo-server)가 필요합니다. ng-memo-server는 ES2015 문법을 사용하므로 Node.js v5.x.x 이상을 권장합니다.

먼저, ng-memo-server는 관계형 데이터베이스를 필요로 합니다. [sequelize.js](http://docs.sequelizejs.com/en/latest/)를 ORM으로 사용하므로 이론상 sequelize.js가 공식적으로 지원하는 PostgreSQL, MySQL, MariaDB, SQLite, MSSQL을 모두 사용할 수 있지만 현재까지는 MariaDB에서만 실행되었으므로 [MariaDB](https://mariadb.org/) 설치를 권장합니다.

DB설치 및 실행이 끝나면 아래와 같이 저장소 클론을 내려받습니다.
```
git clone https://github.com/HyunSeob/ng-memo-server.git
```
그리고 의존성 모듈을 설치합니다.
```
cd ng-memo-server && npm install
```

다음으로 .env 파일을 생성합니다.
```
SERVER_PORT=7777
SERVER_HOST=127.0.0.1
DATABASE_NAME=ngmemo
DATABASE_USERNAME=root
DATABASE_PASSWORD=
DATABASE_DIALECT=mysql
DATABASE_HOST=127.0.0.1
NODE_ENV=development
```

그리고 수동으로 .env에 지정한 것과 같은 이름의 데이터베이스를 생성해줍니다.
```
mysql -uroot
CREATE DATABASE ngmemo;
```

마지막으로 서버를 실행시킵니다.
```
npm start
```

# Environment
## ng-memo
* Scaffolding: [generator-gulp-angular](https://github.com/Swiip/generator-gulp-angular) with [yeoman](http://yeoman.io/)
* Core Framework: [AngularJS v1.4.2](https://www.angularjs.org/)
* Router: [UI Router](https://angular-ui.github.io/ui-router/site/)
* Task Runner: [Gulp](http://gulpjs.com/)
* HTML Preprocessor: [Jade(Pug)](http://jade-lang.com/)
* CSS Preprocessor: [Sass](http://www.sass-lang.com/)(node-sass)
* JS Preprocessor: ES2015 with [Babel](https://babeljs.io/)
* Lint: [ESLint](http://eslint.org/)

### ng-memo-server
* Core Framework: [Express.js](http://expressjs.com/)
* ORM: [Sequelize.js](http://docs.sequelizejs.com/en/latest/)
* Database: [MariaDB](https://mariadb.org/)
##使用gulp自动化项目

打开shell，在根目录下执行

    npm init   // 后面可以看喜好填 -。-#

填好后，我们可以看到在根目录下，初始化了package.json，我们在最后一句话的后面加一个`逗号`，然后再后面粘贴上

    "devDependencies": {
      "gulp": "^3.9.0",
      "gulp-clean": "^0.3.1",
      "gulp-concat": "^2.5.2",
      "gulp-jslint": "^0.2.2",
      "gulp-less": "^3.0.3",
      "gulp-livereload": "^3.8.0",
      "gulp-minify-css": "^1.1.6",
      "gulp-plumber": "^1.0.1",
      "gulp-rename": "^1.2.2",
      "gulp-sourcemaps": "^1.5.2",
      "gulp-uglify": "^1.2.0",
      "gulp-util": "^3.0.5",
      "stream-combiner2": "^1.0.2"
    }

然后再shell里执行

    npm install

然后等待一会，现在正在安装依赖，国内可能撞墙，建议用vpn或者切源。

安装好后，在根目录下新建gulpfile.js文件。

现在我们的项目目录如下

    ├── front-end
    │   ├── api
    │   │   └── app.js
    │   └── assets
    │       ├── js
    │       │   └── customer.js
    │       └── styles
    │           └── customer.css
    ├── index.html
    ├── node_modules
    ├── gulpfile.js
    └── package.json

现在开始，我们编写gulpfile.js

首先，我们引入模块

    var gulp = require('gulp');
	var minifyCSS = require('gulp-minify-css');
	var less = require('gulp-less');
	var clean = require('gulp-clean');
	var uglify = require('gulp-uglify');
	var jslint  = require('gulp-jslint');
	var concat = require('gulp-concat');
	var rename = require('gulp-rename');
	var sourcemaps = require('gulp-sourcemaps');
	var livereload = require('gulp-livereload');

	var guitl = require('gulp-util');
	var plumber = require('gulp-plumber');
	var combine = require('stream-combiner2');

配置路径

	var path = {
		lessPath: 'front-end/assets/styles/**.less',
		jsPath: 'front-end/assets/js/**.js',
		angularJSPath: 'front-end/api/**.js',
		
		cleanPath: 'front-end/dist/**',
		destLessPath: 'front-end/dist/assets/styles',
		destJSPath: 'front-end/dist/assets/js',
		destAngularJSPath : 'front-end/dist/api'
	}

编写处理错误的方法

	function log(err) {
		var colors = guitl.colors;
		console.log('\n');
		guitl.log(colors.red('Error'));
		guitl.log('fileName : ' + colors.red(err.fileName));
		guitl.log('lineNumber : ' + colors.red(err.lineNumber));
		guitl.log('message : ' + colors.red(err.message));
		guitl.log('plugin : ' + colors.red(err.plugin));
		console.log('\n');
	}

清理文件夹

	gulp.task('clean', function () {
		gulp.src(path.cleanPath, {read: false})
			.pipe(clean())
	});

监视、刷新

	gulp.task('watch', function () {
		livereload.listen();

		gulp.watch(path.lessPath, ['lessCSS']);
		gulp.watch(path.angularJSPath, ['uglifyAngularJS']);
		gulp.watch(path.jsPath, ['uglifyJS']);
	});

编译less，压缩css，生成map文件

	gulp.task('lessCSS', function () {
		var combined = combine.obj([
			gulp.src(path.lessPath),
			plumber(),
			sourcemaps.init(),
			less(),
			minifyCSS(),
			sourcemaps.write('./maps'),
			gulp.dest(path.destLessPath),
			livereload()
		]);
		combined.on('error',log);
	});

压缩js，生成map文件

	gulp.task('uglifyJS', function () {
		var combined = combine.obj([
			gulp.src(path.jsPath),
			plumber(),
			sourcemaps.init(),
			rename('customer.min.js'),
			uglify(),
			sourcemaps.write('./maps'),
			gulp.dest(path.destJSPath),
			livereload()
		]);
		combined.on('error',log);
	});

合并angular，重命名，压缩后，生成map文件

	gulp.task('uglifyAngularJS', function () {
		var combined = combine.obj([
			gulp.src(path.angularJSPath),
			plumber(),
			sourcemaps.init(),
			concat('all.js'),
			gulp.dest(path.destAngularJSPath),
			rename('all.min.js'),
			uglify(),
			sourcemaps.write('./maps'),
			gulp.dest(path.destAngularJSPath),
			livereload()
		]);
		combined.on('error',log);
	});

默认执行的任务

	gulp.task('default',['uglifyAngularJS','uglifyJS','lessCSS','watch']);

我们编译、压缩后的css，压缩合并后的js都存放在dist文件夹中，清理也是清理这个文件夹中的内容。
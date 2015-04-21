
###git clone
	/bower.json
	/package.json
	/Gruntfile.js
	/websrc/js/*.js
	/websrc/img/*.*
	/websrc/less/*.less

	*.jsp
		/js/lib/_bower.js
		/js/*.is
		/css/lib/_bower.css
		/css/*.css
		/img/*.*

###maven build(npm,grunt,bower,less)
	package.json	—npm install →	/npm_modules/*
	bower.json		—bower install→	/bower_components/*
	Gruntfile.js	—grunt init→ 
		/bower_components/*.js	 —b_concat→  /webapp/js/lib/_bower.js
		/bower_components/*.css	 —b_concat→  /webapp/css/lib/_bower.css

	Gruntfile.js	—grunt watch→ 
		/websrc/js/*.js		—jshint→ 
		/websrc/js/*.js		—copy→	/webapp/js/*.js
		/websrc/img/*		—copy→	/webapp/img/*.*
		/websrc/less/*.less	—less→	/webapp/css/*.css
		—test→ 
		—reload→ 

	*.jsp
		/js/lib/_bower.js
		/js/*.js
		/css/lib/_bower.css
		/css/*.css
		/img/*.*

###file changed(watch)
	Gruntfile.js	—grunt watch→ 
		/websrc/js/*.js		—jshint→ 
		/websrc/js/*.js		—copy→	/webapp/js/*.js
		/websrc/img/*		—copy→	/webapp/img/*.*
		/websrc/less/*.less	—less→	/webapp/css/*.css
		—test→ 
		—reload→ 

###maven package(concat, minify, uglify, compress)

	Gruntfile.js	—grunt dist→ 
		/webapp/js/*
		/webapp/css/*
		/webapp/img/*	—clean→ 

		/bower_components/*.js	—b_concat→	/webapp/js/lib/_bower.js
		/bower_components/*.css	—b_concat→	/webapp/css/lib/_bower.css

		/websrc/js/*.js		—uglify→		/webapp/js/*.min.js
		/websrc/less/*.css	—less + mincss→ /webapp/css/*.min.css
		/websrc/img/*		—compress→		/webapp/img/*

	*.jsp
		/js/lib/_bower.js
		/css/lib/_bower.css
		/js/*.js	→	/js/*.min.js
		/css/*.css	→	/css/*.min.css
		/img/*
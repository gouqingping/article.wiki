Update increasingly front-end engineering, resulting in many engineers ignored IE, so many engineers believe IE browser kernel is a pit, and often very reluctant to go to IE's engineering, in particular the low version of IE compatibility, most of the new engineers will very exclusive IE kernel, while older engineers will find compatible IE is too much trouble.

In fact, I find it very troublesome, beginning with all

	_XXX: XXX; / * IE6 support * /
	* XXX: XXX; / * IE6, IE7 support * /
	* + XXX: XXX; / * IE7 * Support /
	XXX: XXX \ 9; / * IE6, IE7, IE8 support * /
	XXX: XXX \ 0; / * IE8 support * /

Creating conditions stylesheet, and add the appropriate class name of the class in the HTML body inside:

	<-! [If IE6] ->
	<-! [If IE7] ->
	<-! [If IE8] ->
	<-! [If IE9] ->
	<-! [! If IE] ->

Like in such a way to solve some engineering problems above, but still feel very tired, each piece must be equivalent to an independent write a CSS, the other part is also not compatible with CSS3, but now people in the face , focusing on the beauty, which makes the front end of the siege lion heads are very large, so I browse the site to see how they solve this problem.

Part is prohibited IE version lower display, pop up a pop-up layer, prompted to download other browsers, but also in part directly give some tips to get open ...... for us, God is the users use other browsers, so we IE can not be excluded in part of the brain residual powder.

So let's see how they solve these problems:

Github:

	<Meta http-equiv = "X-UA-Compatible" content = "IE = edge">


Tencent says:

	<Meta http-equiv = "X-UA-Compatible" content = "IE = edge">

	<-! [If IE 8]>
	<Body class = "ie8">
	<! [Endif] ->

	<-! [If lt IE 8]>
	<Link href = "// imgcache.qq.com/qcloud/mc/css/ie67sucks.min.css" rel = "stylesheet" />
	<Script src = "// imgcache.qq.com/qcloud/mc/ie67sucks.min.js?v=20150331"> </ script>
	<! [Endif] ->

Baidu:

	<Meta http-equiv = "X-UA-Compatible" content = "IE = edge, chrome = 1">

npm:

	<-! [If lt IE 9]>
	    <Script src = "// cdnjs.cloudflare.com/ajax/libs/html5shiv/3.7.2/html5shiv.min.js"> </ script>
	<! [Endif] ->

GitLab:

	<-! [If lt IE 9]>
	<Script src = "http://html5shim.googlecode.com/svn/trunk/html5.js"> </ script>
	<! [Endif] ->

Know almost :

	<Meta http-equiv = "X-UA-Compatible" content = "IE = edge, chrome = 1">
	<-! [If lt IE 9]>
	<Script src = "https://static.zhihu.com/static/components/respond/dest/respond.min.js"> </ script>
	<Link href = "https://static.zhihu.com/static/components/respond/cross-domain/respond-proxy.html" id = "respond-proxy" rel = "respond-proxy" />
	<Script src = "/ static / components / respond / cross-domain / respond.proxy.js"> </ script>
	<! [Endif] ->


............

Most parts are quoted
<Meta http-equiv = "X-UA-Compatible" content = "IE = edge">
<Script src = "http://html5shim.googlecode.com/svn/trunk/html5.js"> </ script>

Then that these two things can be resolved the problem of IE.

In addition, I give you a bunch troubleshoot font icons compatible with IE's JavaScript code

function () {

	var patterns = {
		text: /^['"]?(.+?)["']?$/,
		url: /^url\(["']?(.+?)['"]?\)$/
	};

	function clean (content) {
		if (content && content.length) {
			var text = content.match (patterns.text) [1],
			url = text.match (patterns.url);
			? Return url '<img src = "' + url [1] + '" />': text;
		}
	}

	function inject (prop, elem, content) {
		if (! prop = 'after') prop = 'before';
		if (content = clean (elem.currentStyle [prop])) {
			$ (Elem) [? Prop == 'before' 'prepend': 'append'] (
			$ (Document.createElement ( 'span')). ​​AddClass (prop) .html (content));
		}
	}

	$ .pseudo = Function (elem) {
		inject ( 'before', elem);
		inject ( 'after', elem);
		elem.runtimeStyle.behavior = null;
	};

	if (document.createStyleSheet) {
		var o = document.createStyleSheet (null, 0);
		o.addRule ( '. dummy', 'display: static;');
		o.cssText = 'html, head, head *, body, * .before, * .after, * .before *, * .after * {behavior: none;} * {behavior: expression (. $ pseudo (this)) ;} ';
	}

};


Each browser compatible CSS Code:

Firefox

	@ -moz-Document url-prefix () {
		.css {
			color: lime;
		}
	}

	There are several support Firefox's wording:

	/ * Supports all versions of firefox * /

	#selector [id = selector] {
		color: white;
	}

	Or:

	@ -moz-Document url-prefix () {
		.css {
			color: white;
		}
	}

	/ * Supports all Gecko-browsers (including Firefox) * /

	*>. Css {
		color: white;
	}

Webkit core tenon (chrome and safari)

	@media screen and (-webkit-min-device-pixel-ratio: 0) {
		.css {
			color: white;
		}
	}

	The above written mainly for Webkit core browser, such as Google Chrome and Safari

	Opera

	html: first-child> body .css {
		color: white;
	}

	Or:

	@media all and (min-width: 0) {
		.css {
			color: white;
		}
	}

	Or:

	@media all and (-webkit-min-device-pixel-ratio: 10000), not all and (-webkit-min-device-pixel-ratio: 0) {
		head ~ body .css {
			color: white;
		}
	}


IE9

	: Root .css {
		color: white9;
	}

	They are compatible with IE9 +

IE8

	.css {
		color: white /;
	}

	Or:

	@media? screen {
		.css {
			color: white;
		}
	}

	They are compatible with IE8 +


IE7

	* + Html .css {
		color: white;
	}

	Or

	*: First-child + html .css {
		color: white;
	}

	Only compatible with IE7

IE6

	.css {
		_property / ** /: / ** / white;
	}

	Or:

	.css {
		_property: white;
	}

	Or:

	* Html .css {
		color: white;
	}

	Only compatible with IE6
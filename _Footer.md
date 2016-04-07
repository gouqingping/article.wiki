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
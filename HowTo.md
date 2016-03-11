HowTo: Mode
===========

Error-Page
----------

How to _pipe_ to URL, if request failed.

1. you can add the following lines to `private/web.ini`

		[mode]
		; HTML
		site[err403-pipe]      = '/forbidden'
		site[err404-pipe]      = '/notFound'
		; CSS
		style[err404-pipe]     = '/notFound'
		; JavaScript
		script[err404-pipe]    = '/notFound'
		; PNG
		graphic[err404-pipe]   = '/notFound'
		; JPEG
		photo[err404-pipe]     = '/notFound'
		; GIF
		animation[err404-pipe] = '/notFound'


HowTo: Site-Mode
================

Create Page
-----------

How to create your first page __home__ in the area __base__.

1. create Class (PHP): `private/src/area/base/logic/site/HomePage.class.php`

		<?php
		namespace area\base\logic\site;

		use extension\AbstractSitePage;

		final class HomePage extends AbstractSitePage {

			/**
			* @return bool
			*/
			public function access() {
				return true;
			}

			/**
			* @return void
			*/
			public function setUp() {
				# ...
			}

			/**
			* @return bool
			*/
			public function check() {
				# ...
			}

		}
	
2. create StyleSheet (XSL): `private/src/area/base/app/view/site/home.xsl`

		<?xml version="1.0"?>
		<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0">

			<xsl:template match="/">
				<h1>
					My first Page!
				</h1>
			</xsl:template>

		</xsl:stylesheet>

3. you can open the page with each of this URLs:

	- `http://example.org`
	- `http://example.org/home`
	- `http://example.org/base/home`
	- `http://example.org/site/base/home`
[MAP-Url]:      "#MAP-Url"
[Config-Files]: "#Config-File"


HowTo: Mode
===========

Error-Page
----------

You can redirect to URL, if the request failed. Add the following lines below to [Config-Files].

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

Lang-File
---------

### Auto-Loading

On each request, there is only one Auto-Loading Lang-File. Below the path syntax:

	area/$areaName/text/$language/page/$pageName.ini

If the file not exists, you can find a __WARNING__ in the loggs.

#### Disable Auto-Loading

You can add the lines below in [Config-Files], to disable Auto-Loading Lang-Files.

	[multiLang]
	autoLoading = FALSE

### Additional
--------------

To load additionally Lang-Files, you can add the following lines into [Config-Files].

	[multiLang]
	loadList[] = '$path'

A few examples:

	[multiLang]
	loadList[] = 'area/base/text/%(lang)/person.ini'
	loadList[] = 'common/text/%(lang)/color.ini'


HowTo: Site-Mode
================

Create Page
-----------

How to create your first page __home__ in the area __base__.

1. create Class (PHP): `area/base/logic/site/HomePage.class.php`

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

			/**
			* @see    AbstractSitePage::checkExpectation
			* @return array
			*/
			public function getExpectList() {
				return array();
			}

		}
	
2. create StyleSheet (XSL): `area/base/app/view/site/home.xsl`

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
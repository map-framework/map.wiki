Unit-Tests
==========

Before
------

	cd /var/www/after
	

Run all tests
-------------
	phpunit --exclude-group ignore --bootstrap public/src/core/misc/autoloader.php public/tests

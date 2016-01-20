Request
=======

General:
--------

	http://example.org/{mode}/{area}/{page}/{input}...

Alias:
------

	[alias]
	host[raw.domain.de][mode] = 'text'
	host[raw.domain.de][area] = 'cloud'
	host[raw.domain.de][page] = 'load'
	mode[st]                  = 'style'
	area[awpr]                = 'awesome-project'
	page[404]                 = 'error404'

#### Request / Calls:

| Request-URL                                 | MODE         | AREA      | PAGE      | INPUT                |
|---------------------------------------------|--------------|-----------|-----------|----------------------|
| `'http://exam.ple/'`                        | `DEFAULT`    | `DEFAULT` | `DEFAULT` | `[ ]`                |
| `'http://exam.ple/side'`                    | `'side'`     | `DEFAULT` | `DEFAULT` | `[ ]`                |
| `'http://exam.ple/side/admin'`              | `'side'`     | `'admin'` | `DEFAULT` | `[ ]`                |
| `'http://exam.ple/side/admin/login'`        | `'side'`     | `'admin'` | `'login'` | `[ ]`                |
| `'http://exam.ple/side/admin/login/failed'` | `'side'`     | `'admin'` | `'login'` | `[ 'failed' ]`       |
| `'http://exam.ple/admin'`                   | `DEFAULT`    | `'admin'` | `DEFAULT` | `[ ]`                |
| `'http://exam.ple/login'`                   | `DEFAULT`    | `DEFAULT` | `'login'` | `[ ]`                |
| `'http://exam.ple/login/failed/db'`         | `DEFAULT`    | `DEFAULT` | `'login'` | `[ 'failed', 'db' ]` |

Defaults:
---------

| Variable  | Default-Value |
|-----------|---------------|
| `{mode}`  | `'side'`      |
| `{area}`  | `'base'`      |
| `{page}`  | `'home'`      |
| `{input}` | `[ ]`         |

#### Change Defaults:

	[global]
	mode = 'new-default-mode'
	area = 'new-default-area'
	page = 'new-default-page'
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

| Request-URL                           | MODE          | AREA          | PAGE      | INPUT |
|---------------------------------------|---------------|---------------|-----------|-------|
| `http://exam.ple/`                    | `DEFAULT`     | `DEFAULT`     | `DEFAULT` | `[ ]` |
| `http://exam.ple/validMode`           | `'validMode'` | `DEFAULT`     | `DEFAULT` | `[ ]` |
| `http://exam.ple/validMode/validArea` | `'validMode'` | `'validArea'` | `DEFAULT` | `[ ]` |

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
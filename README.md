my-first-cli
=================

A new CLI generated with oclif


[![oclif](https://img.shields.io/badge/cli-oclif-brightgreen.svg)](https://oclif.io)
[![Version](https://img.shields.io/npm/v/my-first-cli.svg)](https://npmjs.org/package/my-first-cli)
[![Downloads/week](https://img.shields.io/npm/dw/my-first-cli.svg)](https://npmjs.org/package/my-first-cli)


<!-- toc -->
* [Usage](#usage)
* [Commands](#commands)
<!-- tocstop -->
# Usage
<!-- usage -->
```sh-session
$ npm install -g my-first-cli
$ my-first-cli COMMAND
running command...
$ my-first-cli (--version)
my-first-cli/0.0.0 darwin-arm64 node-v22.16.0
$ my-first-cli --help [COMMAND]
USAGE
  $ my-first-cli COMMAND
...
```
<!-- usagestop -->
# Commands
<!-- commands -->
* [`my-first-cli hello PERSON`](#my-first-cli-hello-person)
* [`my-first-cli hello world`](#my-first-cli-hello-world)
* [`my-first-cli help [COMMAND]`](#my-first-cli-help-command)
* [`my-first-cli plugins`](#my-first-cli-plugins)
* [`my-first-cli plugins add PLUGIN`](#my-first-cli-plugins-add-plugin)
* [`my-first-cli plugins:inspect PLUGIN...`](#my-first-cli-pluginsinspect-plugin)
* [`my-first-cli plugins install PLUGIN`](#my-first-cli-plugins-install-plugin)
* [`my-first-cli plugins link PATH`](#my-first-cli-plugins-link-path)
* [`my-first-cli plugins remove [PLUGIN]`](#my-first-cli-plugins-remove-plugin)
* [`my-first-cli plugins reset`](#my-first-cli-plugins-reset)
* [`my-first-cli plugins uninstall [PLUGIN]`](#my-first-cli-plugins-uninstall-plugin)
* [`my-first-cli plugins unlink [PLUGIN]`](#my-first-cli-plugins-unlink-plugin)
* [`my-first-cli plugins update`](#my-first-cli-plugins-update)

## `my-first-cli hello PERSON`

Say hello

```
USAGE
  $ my-first-cli hello PERSON -f <value>

ARGUMENTS
  PERSON  Person to say hello to

FLAGS
  -f, --from=<value>  (required) Who is saying hello

DESCRIPTION
  Say hello

EXAMPLES
  $ my-first-cli hello friend --from oclif
  hello friend from oclif! (./src/commands/hello/index.ts)
```

_See code: [src/commands/hello/index.ts](https://github.com/workspaces/my-first-cli/blob/v0.0.0/src/commands/hello/index.ts)_

## `my-first-cli hello world`

Say hello world

```
USAGE
  $ my-first-cli hello world

DESCRIPTION
  Say hello world

EXAMPLES
  $ my-first-cli hello world
  hello world! (./src/commands/hello/world.ts)
```

_See code: [src/commands/hello/world.ts](https://github.com/workspaces/my-first-cli/blob/v0.0.0/src/commands/hello/world.ts)_

## `my-first-cli help [COMMAND]`

Display help for my-first-cli.

```
USAGE
  $ my-first-cli help [COMMAND...] [-n]

ARGUMENTS
  COMMAND...  Command to show help for.

FLAGS
  -n, --nested-commands  Include all nested commands in the output.

DESCRIPTION
  Display help for my-first-cli.
```

_See code: [@oclif/plugin-help](https://github.com/oclif/plugin-help/blob/v6.2.32/src/commands/help.ts)_

## `my-first-cli plugins`

List installed plugins.

```
USAGE
  $ my-first-cli plugins [--json] [--core]

FLAGS
  --core  Show core plugins.

GLOBAL FLAGS
  --json  Format output as json.

DESCRIPTION
  List installed plugins.

EXAMPLES
  $ my-first-cli plugins
```

_See code: [@oclif/plugin-plugins](https://github.com/oclif/plugin-plugins/blob/v5.4.46/src/commands/plugins/index.ts)_

## `my-first-cli plugins add PLUGIN`

Installs a plugin into my-first-cli.

```
USAGE
  $ my-first-cli plugins add PLUGIN... [--json] [-f] [-h] [-s | -v]

ARGUMENTS
  PLUGIN...  Plugin to install.

FLAGS
  -f, --force    Force npm to fetch remote resources even if a local copy exists on disk.
  -h, --help     Show CLI help.
  -s, --silent   Silences npm output.
  -v, --verbose  Show verbose npm output.

GLOBAL FLAGS
  --json  Format output as json.

DESCRIPTION
  Installs a plugin into my-first-cli.

  Uses npm to install plugins.

  Installation of a user-installed plugin will override a core plugin.

  Use the MY_FIRST_CLI_NPM_LOG_LEVEL environment variable to set the npm loglevel.
  Use the MY_FIRST_CLI_NPM_REGISTRY environment variable to set the npm registry.

ALIASES
  $ my-first-cli plugins add

EXAMPLES
  Install a plugin from npm registry.

    $ my-first-cli plugins add myplugin

  Install a plugin from a github url.

    $ my-first-cli plugins add https://github.com/someuser/someplugin

  Install a plugin from a github slug.

    $ my-first-cli plugins add someuser/someplugin
```

## `my-first-cli plugins:inspect PLUGIN...`

Displays installation properties of a plugin.

```
USAGE
  $ my-first-cli plugins inspect PLUGIN...

ARGUMENTS
  PLUGIN...  [default: .] Plugin to inspect.

FLAGS
  -h, --help     Show CLI help.
  -v, --verbose

GLOBAL FLAGS
  --json  Format output as json.

DESCRIPTION
  Displays installation properties of a plugin.

EXAMPLES
  $ my-first-cli plugins inspect myplugin
```

_See code: [@oclif/plugin-plugins](https://github.com/oclif/plugin-plugins/blob/v5.4.46/src/commands/plugins/inspect.ts)_

## `my-first-cli plugins install PLUGIN`

Installs a plugin into my-first-cli.

```
USAGE
  $ my-first-cli plugins install PLUGIN... [--json] [-f] [-h] [-s | -v]

ARGUMENTS
  PLUGIN...  Plugin to install.

FLAGS
  -f, --force    Force npm to fetch remote resources even if a local copy exists on disk.
  -h, --help     Show CLI help.
  -s, --silent   Silences npm output.
  -v, --verbose  Show verbose npm output.

GLOBAL FLAGS
  --json  Format output as json.

DESCRIPTION
  Installs a plugin into my-first-cli.

  Uses npm to install plugins.

  Installation of a user-installed plugin will override a core plugin.

  Use the MY_FIRST_CLI_NPM_LOG_LEVEL environment variable to set the npm loglevel.
  Use the MY_FIRST_CLI_NPM_REGISTRY environment variable to set the npm registry.

ALIASES
  $ my-first-cli plugins add

EXAMPLES
  Install a plugin from npm registry.

    $ my-first-cli plugins install myplugin

  Install a plugin from a github url.

    $ my-first-cli plugins install https://github.com/someuser/someplugin

  Install a plugin from a github slug.

    $ my-first-cli plugins install someuser/someplugin
```

_See code: [@oclif/plugin-plugins](https://github.com/oclif/plugin-plugins/blob/v5.4.46/src/commands/plugins/install.ts)_

## `my-first-cli plugins link PATH`

Links a plugin into the CLI for development.

```
USAGE
  $ my-first-cli plugins link PATH [-h] [--install] [-v]

ARGUMENTS
  PATH  [default: .] path to plugin

FLAGS
  -h, --help          Show CLI help.
  -v, --verbose
      --[no-]install  Install dependencies after linking the plugin.

DESCRIPTION
  Links a plugin into the CLI for development.

  Installation of a linked plugin will override a user-installed or core plugin.

  e.g. If you have a user-installed or core plugin that has a 'hello' command, installing a linked plugin with a 'hello'
  command will override the user-installed or core plugin implementation. This is useful for development work.


EXAMPLES
  $ my-first-cli plugins link myplugin
```

_See code: [@oclif/plugin-plugins](https://github.com/oclif/plugin-plugins/blob/v5.4.46/src/commands/plugins/link.ts)_

## `my-first-cli plugins remove [PLUGIN]`

Removes a plugin from the CLI.

```
USAGE
  $ my-first-cli plugins remove [PLUGIN...] [-h] [-v]

ARGUMENTS
  PLUGIN...  plugin to uninstall

FLAGS
  -h, --help     Show CLI help.
  -v, --verbose

DESCRIPTION
  Removes a plugin from the CLI.

ALIASES
  $ my-first-cli plugins unlink
  $ my-first-cli plugins remove

EXAMPLES
  $ my-first-cli plugins remove myplugin
```

## `my-first-cli plugins reset`

Remove all user-installed and linked plugins.

```
USAGE
  $ my-first-cli plugins reset [--hard] [--reinstall]

FLAGS
  --hard       Delete node_modules and package manager related files in addition to uninstalling plugins.
  --reinstall  Reinstall all plugins after uninstalling.
```

_See code: [@oclif/plugin-plugins](https://github.com/oclif/plugin-plugins/blob/v5.4.46/src/commands/plugins/reset.ts)_

## `my-first-cli plugins uninstall [PLUGIN]`

Removes a plugin from the CLI.

```
USAGE
  $ my-first-cli plugins uninstall [PLUGIN...] [-h] [-v]

ARGUMENTS
  PLUGIN...  plugin to uninstall

FLAGS
  -h, --help     Show CLI help.
  -v, --verbose

DESCRIPTION
  Removes a plugin from the CLI.

ALIASES
  $ my-first-cli plugins unlink
  $ my-first-cli plugins remove

EXAMPLES
  $ my-first-cli plugins uninstall myplugin
```

_See code: [@oclif/plugin-plugins](https://github.com/oclif/plugin-plugins/blob/v5.4.46/src/commands/plugins/uninstall.ts)_

## `my-first-cli plugins unlink [PLUGIN]`

Removes a plugin from the CLI.

```
USAGE
  $ my-first-cli plugins unlink [PLUGIN...] [-h] [-v]

ARGUMENTS
  PLUGIN...  plugin to uninstall

FLAGS
  -h, --help     Show CLI help.
  -v, --verbose

DESCRIPTION
  Removes a plugin from the CLI.

ALIASES
  $ my-first-cli plugins unlink
  $ my-first-cli plugins remove

EXAMPLES
  $ my-first-cli plugins unlink myplugin
```

## `my-first-cli plugins update`

Update installed plugins.

```
USAGE
  $ my-first-cli plugins update [-h] [-v]

FLAGS
  -h, --help     Show CLI help.
  -v, --verbose

DESCRIPTION
  Update installed plugins.
```

_See code: [@oclif/plugin-plugins](https://github.com/oclif/plugin-plugins/blob/v5.4.46/src/commands/plugins/update.ts)_
<!-- commandsstop -->

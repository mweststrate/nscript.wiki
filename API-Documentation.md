# Command

A command is function that, on invocation, starts an executable. Commands are created through the `shell.alias` or `shell.cmd` functions. Commands will be created automatically and injected in the the nscript function if a parameter is named after the command. For example the following two constructions are semantically equal:

```javascript
module.exports = function(shell) {
	var echo = shell.alias("echo");
	echo("hi");
}

module.exports = function(shell, echo) {
	echo("hi");
}
```

Commands might have multiple predefined arguments. For example, `gitAmend` could be defined as: `var gitAmend = shell.alias('git', 'commit', '--amend');`. For more details see [shell.alias](#shell-alias).

A command is both a function and an object with functions. Basically, `echo()` is sugar for `echo.run()`.

Method of command are always bound to the instance, so you can safely alias methods and invoke them directly:
```javascript
var gitLog = shell.alias("git","log").get;
gitLog(); //returns the current git log
```

## command.args(arguments)

Passes additionals arguments to the current command. Returns a clone of the original command. Example:

```javascript
var echo = shell.alias('echo','hello');
echo.args("world").run(); // hello world
echo.args("universe").run(); // hello universe
```

## command.spawn()

Starts the current command. Returns a new `Process` object which can be used to manipulate the output streams and inspect the exit code.

## command.run(args)

Runs the command represented by this command and passes in any arguments after [processing](#nscript-command-parameters) them. The standard output and error are printed. `run` returns the exit code of executed command. By default, `run` throws an exception if the exit code is non-zero. `command.run(args)` can be written shorter as just `command(args)`. `command.run(args)` itself is just sugar for `command.spawn(args).wait()`.

Example:

```javascript
ls.run("-a", "*.js")
//prints: index.js test.js
//returns: 0
```

## command.code(args)

Invokes and gets the exit code of a command. Same as `run`, but does not throw an error if the exit code is non zero. Sugar for `command.relax().run(args)`

## command.test(args)

Invokes the command and checks whether it exited successfully. Sugar for `command.code(args) === 0`.

## command.get(args)

Invokes the command and returns the standard output (as string) of the command instead of the exit code. Also, the standard output of the command will no longer be printed. To still read the exit status of the command, use `command.relax().get(args)` and `shell.lastExitCode()`.

Example:

```javascript
var fileNames = ls.get("-a", "*.js").split(/\n/g);
```

## command.getLines(args)

Returns the standard output, splitted by lines.

```javascript
var fileNames = ls.getLines("-a", "*.js")
```

## command.input(data)

Upon next invocation, passes `data` as standard input to the command. The data parameter can either be a string, Buffer, InputStream or file descriptor (number). Returns the command for chaining. Note that if no `read` is set for a command, the command will read user input from the standard input stream (probably a terminal).

Example:
```javascript
sort.read("Adelaide\nBanana\Ada").run();
//prints:
//Ada
//Adelaide
//Banana
```

## command.read(filename)

Similar to `input`; opens the file `filename` and uses it as input for the next command invocation. Returns the command for chaining. Note that the file is streamed to the process, so it is a lot more memory efficient than using `input`.

Example:
```javascript
//equivalent to shell command: sort < groceries.txt
sort.readFrom('groceries.txt').run();
```

## command.pipe(cmd, args)

Sugar for `command.spawn().pipe(cmd, args)`.

Starts this process, and pipes it into the process described by the `args`. The first argument should either be the name of an executable, or an unstarted command. The command passed to `pipe` will be started and the `process` of the newly started command will be returned. If you want to pass in additional arguments to the current command first, use `spawn`.

Example:
```javascript
//both equivalent to shell command: ls | grep '.js' | sort
ls.pipe(grep, ".js").pipe(sort)
ls.pipe("grep", ".js").pipe("sort")
```

## command.write(filename)

Spawns this command and writes its standard output to the specified file. Sugar for `command.spawn().write(filename).wait()`.

Example:
```javascript
//shell: sort < groceries.txt > sorted_groceries.txt
sort.read('grociers.txt').write('sorted_groceries.txt')
```

## command.append(filename)

Similar to `command.write`, but appends the target file rather than replacing it.

## command.writeError(filename)

Spawns this commands and writes its standard output stream to the specified filename. Unlike `write`, this call doesn't block until the process has finished, but rather returns the started `process`, for easy chaining. Sugar for `command.spawn().writeError()`.

## command.appendError(filename)

Similar to `writeError`, but appends the file instead of replacing it.

## command.silent()

Suppresses the command output during the next invocation; output is no longer printed to STDOUT or STDERR. Returns the command for easy chaining.

## command.relax()

Relaxes the execution of a command; do not throw an exception if the command exits with a non-zero exit status upon next invocation. Returns the command for easy chaining. So `command.relax().run()` is basically equivalent to `command.code()`.

## command.env(name, value)

Sets the environment variable with the given `name` to the specified `value` when the command is spawned. If `name` is a map, all specified key/value pairs in the map will be passed to the new process. Returns the command for chaining.

## command.boundArgs

Returns an array; the original args with which this command was constructed: `shell.cmd("git", "commit").boundArgs == ["git", "commit"]`

## command.detach(args)

Same as `command.run`, but starts the process in the background, or `detached` mode. This means that nscript will continue executing without waiting for this command to finish. Also, if nscript is done and quits, the command might still be running in the background. Detach returns the process id (pid) of the spawned process.

# process

Object returned by `command.spawn()`. Can be used to wait until the process finishes and redirect its outputs.

## process.wait(), process.code(), process.test()

## process.get(), process.getError()

## process.pipe(cmd, args), pipeEror(cmd, args)

## process.write(f), append(f), writeError(f), appendError(f)

## process.onClose(callback)

## process.onOut(callback), process.onError(callback)

## process.pid

## process.child

# shell

The `shell` variable passed into the nscript function contains the following utility methods that can be used in your nscript function.

Furthermore all methods defined in `command` are available in `shell` as well. For example, `shell.test(args)` is equivalent to `shell.alias().test(args)`. Besides that, shell is a function as well, `shell(args)` is equivalent to `shell.run(args)`.

## shell.alias(boundArgs)

An alias creates a new `command` with predefined arguments. Usually one, but there can also be many predefined arguments, or none at all.

Note that the following aliases and commands all return the same output:

```javascript
var ls = shell.alias("ls");
ls("-l", "*.js")

var ll = shell.alias("ls", "-l")
ll("*.js")

var lljs = shell.alias("ls", "-l", "*.js")
lljs();

var emptyCommand = shell.alias();
emptyCommand("ls", "-l", "*.js");
```

`nscript` injects aliases automatically for all variables that do not start with a `$` into the nscript function:
```javascript
module.exports = function(shell, echo) {
    echo("hi") //echo has been created using shell.alias('echo') automatically
}
```

## shell.cmd(args)

just an alias for `shell.alias(args)`.

## shell(args)

sugar for `shell.cmd(args).run()`

## shell.exit(exitCode [, message])

Stops the current script with the specified exit code. If a message is provided, this message is printed on the error output stream.

## shell.cwd()

Returns the current working directory of the script. Initially, this is the directory from which the script was started, and also the current working directory of any spawned commands.

## shell.cd(dir)

Changes the current working directory. `dir` can be relative to the current working directory, or absolute. If dir starts with `~` it is interpreted as relative to the users home directory. If no dir is passed to the `cd` function, `cd` resets to directory in which the script originally started.

## shell.prompt(prompt [, default])

Aks the user for input. The function returns as soon as the user confirms his input with the return key. If a default value is provided, this value is returned if nothing is entered. For example:

```javascript
module.exports = function(shell, rm, $0) {
    if (prompt("Are you sure you want to remove " + $0 + "? [y/n]") == "y")
        rm("-rf", $0)
    else
        console.log("cancelled.")
}
```

## shell.lastExitCode

Holds the exit code of the last command that was invoked. Commands that are invoked using `pipe` or `detach` will not update this property. Useful in combination `relax` and `get`. Example:

```javascript
module.exports = function(shell, grep) {
    //get all lines that contain milk
    var results = grep.relax().readFile('grociers').get('milk');
    //if there is no match, grep exits with `1` by default
    if (shell.lastExitCode !== 0)
        console.log("Don't forget the milk!")
}
```

## shell.pid

The process id of this script, this is the same as `process.pid`.

## shell.env

The environment variables passed by the OS to this scripts. For example `shell.env.HOME` returns "/home/michel" on my machine. This is an alias for `process.env`

## shell.colors

Shell.colors can be used to print colored output. For example: `console.log(shell.colors.red("Print this in red"))`. For more details, check the documentation of the [colors](https://www.npmjs.com/package/colors) packages.

## shell.nscript(nscriptFunction [, callback])

Runs a nscript function. This is convenient if you want to create local aliases. It is also necessary if you want to run nscript commands from asynchronous callbacks, for example:

```javascript
module.exports = function(shell, echo) {
    setTimeout(function() {
        shell.nscript(shell, whoami) {
            echo("Hello, ");
            whoami(); //prints current user name
        });
    }, 200);
}
```

The `nscript` method optionally receive a node-style callback that will be invoked with either the return value of the nscript function, or any error that occured during execution.

## shell.future()

Returns a new [`Future`](https://github.com/laverdet/node-fibers#futures) object. Futures can be used to express async/wait patterns:

```javascript
module.exports = function(shell, echo) {
    var f = shell.future();
    setTimeout(function() {
        f.return(7);
    }, 200);
    var value = f.wait(); // Blocks until the timeout completes
    console.log(value); // Prints 7.
}
```

## shell.glob(pattern, opts)

Performs file globbing on the current directory. For example: `shell.glob("**/*.js")` returns a string array of all javascript files relative to the current directory. Powered by the excellent [glob](https://www.npmjs.com/package/glob) package.

## shell.verbose(boolean)

If set to true, `nscript` will print lots of debug input. Call `shell.verbose()` without arguments to get the current value.

## shell.useGlobals()

If invoked, all methods and properties of `shell` will be added to the global scope. After the invocation, you can use `run(args)` instead of `shell.run(args)` for example.

## shell.files(dir)

Returns all entries in the given `dir` as string array, relative to the current working directory.

## shell.isFile(path)

## shell.isDir(path)

## shell.read(path)

## shell.write(path, text)

## shell.run(args), shell.code(args), shell.test(args), shell.detach(args), shell.spawn(args), shell.get(args), shell.getError(args)

Sugar for `shell.cmd(args).run()` (or `test` or `code` etc.)

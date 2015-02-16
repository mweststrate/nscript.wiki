# Argument expansion

`nscript` automatically expands values passed into a command, just as a shell does. For variable expansion the following rules are applied.

1. `"~"` is replaced by the home directory; `ls("~/bin")` will be translated to the actual command `ls /home/michel/bin`.
2. `"*"`, `"**"` and similar [globbing patterns](https://github.com/isaacs/node-glob#glob-primer) will be applied before invoking the command. Note that these globbing patterns are even more powerful than in most shell! `cat("**/*.js")` will translate into (for example) `cat index.js test.js lib/command.js lib/utils/test/command.js` etc etc.
3. Maps will be translated into script flags. The keys will be hyphenated. Values should be either booleans (flag present) or strings (named parameter). For example: `git("merge", { squash : false, noFf : true, m : "hi"})` will translate to `git merge --no-ff -m "hi"`
4. Arrays will be turned into flat lists, but no variable expanse will be applied to the values.
5. To pass a value literally to a command, just use an array. For example `rm("*.js")` might translate into `rm a.js b.js`, whereas `grep(["*.js"])` translates into `grep *.js` (instead of `grep a.js b.js`!)
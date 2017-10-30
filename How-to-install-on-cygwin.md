# Steps to Install Emacs Omnisharp plugin on Cygwin

Spawning omnisharp-roslyn from cygwin on the microsoft .net framework will result in hangs as described in:

https://cygwin.com/ml/cygwin/2013-12/msg00345.html

To work around this, you can run it on mono.

- Install latest mono runtime http://www.mono-project.com/download/
- Download and unpack mono release from https://github.com/OmniSharp/omnisharp-roslyn/releases
- Create an `omnisharp` shell script like:
```
#!/bin/sh
exec [cygwin path to mono]/mono "$(cygpath -wa [cygwin path to omnisharp]/OmniSharp.exe)" "$@"
``` 
- Set `omnisharp-server-executable-path` to the shell script.
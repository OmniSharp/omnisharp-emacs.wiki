# Steps to Install Emacs Omnisharp plugin on Cygwin

## 1. omnisharp-roslyn
Unpack the omnisharp-roslyn server from (e.g. tested version):

https://github.com/OmniSharp/omnisharp-roslyn/releases/download/v1.9-beta22/omnisharp-win-x64-net46.zip

## 2. omnisharp-emacs
You'll need to use the `feature-omnisharp-roslyn-support` branch.  For example in spacemacs you can change the layer recipe:
```
    (omnisharp :location (recipe
                           :fetcher github
                           :repo "OmniSharp/omnisharp-emacs"
                           :branch "feature-omnisharp-roslyn-support"
                           :files ("*.el"
                                   "src/*.el"
                                   "src/actions/*.el")
                         ))
```

## 3. wrapper
If I use omnisharp-roslyn net46 directly, omnisharp-emacs hangs when interacting via stdio.  This seems to be a difference in how console IO is handled in newer versions of .Net.  My workaround involves using a wrapper written in C#:

https://gist.github.com/corngood/d982c3c21c016127a2f1600dc895c000

You need to compile the wrapper against an older .net framework (3.5 seems to work).  A simple way to use the wrapper is to create a shell script like:

```
#!/bin/sh
set -e
[path-to-wrapper-exe] "$(cygpath -w [path-to-omnisharp-exe])" "$@"
```

If you name this script OmniSharp, and put it in your path (e.g. /usr/local/bin/OmniSharp), omnisharp-emacs should find it and launch omnisharp correctly.

## 4. start omnisharp in emacs
Open a C# file and run `omnisharp-start-omnisharp-server` (`, s s` in spacemacs).
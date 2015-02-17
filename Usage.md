Import/Drop is automatically done via goimports, however you always have the
option to call explicitly:

Import a package

	:GoImport <path>

Import a package with custom local name

	:GoImportAs <localname> <path>

Drop a package

	:GoDrop <path>

Disable or enable goimports at any time:

	:GoDisableGoimports
	:GoEnableGoimports

Lint your current file, suggestions are listed in quickfix window

	:GoLint

Open relevant Godoc under your cursor or give package name

	:GoDoc
	:GoDoc <identifier>

Fmt your file explicitly

	:GoFmt

Go to a declaration under your cursor or identifier

	:GoDef
	:GoDef <identifier>

Build and run your current main package. By default all main files in your
current directory are used. Use `:Gorun %` to use only for your current file.

	:GoRun 
	:GoRun <expand>

Build your package. Default :make doesn't create any output binary (to not
pollute your working directory). :GoBuild does create a binary. Errors are
populated in quickfix window.

	:make
	:GoBuild

Test your _test.go files via in your current directory. Errors are populated in quickfix window.

	:GoTest

Check for unchecked errors in you current package. Errors are populated in quickfix window.

	:GoErrCheck

Show .go source files for the current package

	:GoFiles

Show dependencies for the current package

	:GoDeps

Update all Go binaries under `g:go_bin_path`:

	:GoUpdateBinaries

Source analysis is implemented via
[Oracle](https://docs.google.com/document/d/1SLk36YRjjMgKqe490mSRzOPYEDe0Y_WQNRv-EiFYUyw/view).
Quickly find which interface is implemented by others, callers of a function,
callees of a function call, etc.  The plugin itself is improved and shows errors
instead of failing silently. Each command works for the word under your cursor
or for a selected idenfifier:

Describe the expression at the current point:

	:GoDescribe

Show possible callees of the function call at the current point:

	:GoCallees

Show the set of callers of the function containing the current point:

	:GoCallers

Show the callgraph of the current program:

	:GoCallgraph

Describe the 'implements' relation for types in the package containing the
current point:

	:GoImplements

Enumerate the set of possible corresponding sends/receives for this channel
receive/send operation:

	:GoChannelPeers
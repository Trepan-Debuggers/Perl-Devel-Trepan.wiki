Even from the early days of Perl4 (and before?), Perl has always had a very good and impressive debugger. 

But also from the early days I always felt that its command set was a little bit one-off. I don't know of many other debuggers which follow its command set. Not that the Perl debugger command set is arcane. But I had always wished it used and followed the usual set of _gdb_ commands. 

As I now look at the code from the vantage point of other debuggers I've written, I think I *just* might be able to do a little better. 

Already here are a couple of cool features that you won't find in _perl5db_.

* Stopping on a return and _setting_ the return value (more recent versions of _perl5db_ can print the value at a return).
* GNU readline command completion of debugger commands. _In truth though much more work is needed here._
* Extensive on-line help for individual commands.
* Extensible command sets
* More modularity and more tests
* An _edit_ command
* Saving values of prior evaluations in global array _@DB::D_
* Specifying the return type in an evaluation
* syntax highlighting
* simple evaluation of a line of source code before it gets run
* built-in POSIX-style `set -x` tracing

and of course... _gdb_-style commands.

Even from the early days of Perl4 (and before?), Perl has always had a very good and impressive debugger. 

But also from the early days I always felt that its command set was a little bit one-off. I don't know of many other debuggers which follow its command set. Not that the Perl debugger command set is arcane. But I had always wished it used and followed the usual set of _gdb_ commands. 

As I now look at the code from the vantage point of other debuggers I've written, I think I *just* might be able to do a little better. 

Already here are a couple of cool features that you won't find in perl5db.

* Stopping on a return and setting the return value
* GNU readline command completion of debugger commands.
* Extensive on-line help for individual commands.
* Command completion for debugger commands
* Extensible command sets
* More modularity and more tests
* And "edit" command

Here are some planned features (that the other trepanning already) that aren't in _perl5db_:

* syntax highlighting
* simple evaluation of a line of source code before it gets run

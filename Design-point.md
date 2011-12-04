In writing _Devel::Trepan_, I have been struggling with how big or all encompassing the debugger should be. How many versions of Perl should it work on in the beginning? 

To get started, I created a subsidiary CPAN module: debuggers or _ruby-debug_, where Linecache is split out separately.  In _Devel::Trepan_, it is bundled along with the rest.

Possibly someday the changes to _DB_ package could split out.

However the modules that _Devel::Trepan_ uses on is a bit large, especially when the modules that _they_ use are considered.  There is something for syntax highlighting, something for displaying variables, _Digest::SHA1_ to allow checking that source text matches
what the debugger is using when debugging remotely; _String::Diff_ is used in integration testing, although I could get by without it. _rlib_ is used for relative loading of modules which helps my style of development.

At one point there was a dependency on _Psh_ to allow going into a shell, but that will probably get replaced by re.pl. And since re.pl pulls in lots of its own dependencies, I suppose I'll make that optional. 

Terminal completion right now is optional - there is no explicit dependency on that. Syntax highlighting could be optional. But I figure if there is to be motion on people using the debugger it should probably come with features that the tried-and-true perl debugger doesn't have. 

The large number of dependencies bothers me a little: one needs to be able to pull in something small in certain situations. But since there is _perl5db.pl_, _Devel::Trepan_ is not likely to be able to compete with that. Still, down the line I would like to see the _DB_ portion split off. There have been efforts before to improve _DB_; it doesn't look to me they are that successful or popular. So holding off on this is probably the right thing for my limited resources.

As for the versions of Perl, I've settled on Perl 5.10 or greater. I have no need for Perl 6 right now. There are probably 5.8 many installations. We even have some where I work. It is possible to revise the debugger to make it work on 5.8. However I would like to get the debugger fairly correct as elegantly as possible initially and later go back and add all the ugliness that is needed to get it to work on older Perls.

I may come up with patches for Perl to allow a better debugger experience. The two things I can think of right now are:

* Better position information
* an _eval_ that works on the call stack and handles _local_ properly.

I've tried suggest some of the variation that is around and where things stand right now. Of course the focus may change as my needs change or if others get involved.







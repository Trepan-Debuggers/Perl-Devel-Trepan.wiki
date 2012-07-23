In writing _Devel::Trepan_, I have been struggling with how big or all encompassing the debugger should be. How many versions of Perl should it work on in the beginning? 

In other debuggers I have written, some of the modules bundled here are split out.  In particular _Devel::Trepan::LineCache_, and the replacement _DB_ package could split out.

Initially modules that _Devel::Trepan_ used was bit large, especially when the modules that _they_ use were considered. But I have since reduced this by splitting off into plugin-like add ons the various commands I find interesting but others may find esoteric. In particular this includes `disassemble` to disassembling B code, and `shell` to enter an interactive shell from the debugger. 

Initially I was using _Digest::SHA1_  to allow checking that source text matches
what the debugger is using when debugging remotely. However later I switched that to _Digest::SHA_ since CPAN will tend to use that. 

_rlib_ is used for relative loading of modules which helps my style of development. Syntax highlighting could be optional. But I figure if there is to be motion on people using the debugger it should probably come with features that the tried-and-true perl debugger doesn't have. 

At one point there was a dependency on _Psh_ to allow going into a shell, but _re.pl_ is a lot nicer. But since _re.pl_ pulls in lots of its own dependencies starting with Moose, I suppose I have made that optional. 

Terminal completion right now is optional - there is no explicit dependency on that. 

Even the reduced number of dependencies bothers me a little: one needs to be able to pull in something small in certain situations. But since there is _perl5db.pl_, _Devel::Trepan_ is not likely to be able to compete with that. 

As for the versions of Perl, I've settled on Perl 5.8 or greater and less than Perl 6. 

I may come up with patches or better XS extensions for Perl to allow a better debugger experience. The two things I can think of right now are:

* Better position information
* an _eval_ that works on the call stack and handles _local_ properly.

So in sum, here I suggest some of the variation that is possible and where things stand right now. Of course the focus may change as my needs change or if others get involved.







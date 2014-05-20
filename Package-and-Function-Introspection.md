Recently Jeffrey Ryan Thalhammer asked about variable, and subroutine completion and this got me thinking.

## Info functions and Info packages
When he asked, there was a debugger command [info functions](https://metacpan.org/pod/Devel::Trepan::CmdProcessor::Command::Info::Functions) which listed functions matching some regular expression. (There is also a *gdb* command of the same name.) That command accepted both fully-qualified and unqualified function names. 

It occurred to me that I could also add an adjunct to that command, [info packages](https://metacpan.org/pod/Devel::Trepan::CmdProcessor::Command::Info::Packages). This commands takes the data used make in `info functions`, but it reindexes the fully-qualified function names keyed by package.

So here are some examples:

```
   (trepanpl): info packages Tie::   
   Tie::ExtraHash    Tie::Hash    Tie::StdHash

   (trepanpl): info packages -s -f Tie::Hash
   Tie::Hash
     BEGIN    CLEAR    EXISTS    TIEHASH    new 
   Tie::Hash is in file /usr/share/perl/5.14/Tie/Hash.pm

   (trepanpl): info functions Tie::Hash::new
   /usr/share/perl/5.14/Tie/Hash.pm
	Tie::Hash::new is at 8-11
   (trepanpl): list Tie::Hash::new  
   /usr/share/perl/5.14.2/Tie/Hash.pm [4-13]
   4    	
   5    	use Carp;
   6    	use warnings::register;
   7    	
   8    	sub new {
   9    	    my $pkg = shift;
  10    	    $pkg->TIEHASH(@_);
  11    	}
  12    	
  13    	# Grandfather "new"
```

## Completion and Complete

Well, now that that's there, folks will probably ask for subroutine, package and filename completion on those above commands. So that's in there now. But wait, there's more! Being something of a geek, I created internal routines for those types of completions. But to give you access to those from the debugger command line, I extended the debugger command [complete](https://metacpan.org/pod/Devel::Trepan::CmdProcessor::Command::Complete). This is also a *gdb* command,
although those specific options are not in gdb's version. That *format* of giving options, though, is how *gdb* would do something like this.

The intent in adding that to the debugger command was not just for interactive use, but to provide something that more sophisticated front-ends could use. Or at least show the way.

In fact, the out-of-process client, `trepan.pl --client` does use this debugger "complete" command under the covers in its readline completion.
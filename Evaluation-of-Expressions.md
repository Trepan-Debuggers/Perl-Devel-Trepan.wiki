<i>Note: See also my [perl blog](http://blogs.perl.org/users/rockyb/2012/08/develtrepan-debugger-evaluation-of-perl-statements.html)</i>

I've been rethinking how evaluation of input should work. The same issues are relevant for <i>Devel::REPL</i> and other shells.

Let's first start with the <i>eval</i> debugger command. Think of it as sort of like "p" or "x" in <i>perl5db</i>. But on closer inspection these commands work a bit differently and I will describe the difference and motivate why I think this better.

A fundamental fact of Perl is that a subroutine can query whether it was called in a scalar or an array context. So that suggests one needs two different kinds of <i>eval</i> for each context. The <i>eval</i> command allows for a suffix '@' or '$' to specify which context to evaluate to. In fact it's even more complicated than that. Like <i>gdb</i>, the debugger saves return values in a global to make it possible to use the results of that evaluation subsequently. So there are is also a hash context  and suffix '%', and what that does is prepend "<i>%hash_var = ...</i>" to the expression typed.

<em>perl5db</em> make no attempt to figure out the context and just treats what you type as a scalar. However I think we can do better and below is the heuristic used.

When no suffix is given, we also look at the sigil of the next token entered. (By "token" I mean that any initial leading blanks are ignored.) If the sigil is '@', '%', or '$', we use that for the "context". Of course, this might not be how Perl would interpret this. For example, <i>eval @ARGV == 0</i> is a scalar even though the leading character of the text is '@'. But I maintain that one could rewrite this as one of the following:

     eval 0 == @ARGV
     eval$ @ARGV == 0  # or eval$ 0 == @ARGV
     eval scalar @ARGV == 0

So it doesn't strike me that this is too constraining.

A couple of last things. Above, I said there is an _eval_ command.  although that is correct, things are a little more complicated in order to make things work more simply in the usual case. The debugger has an "auto evaluation" mode and that is turned on by default. When you type something that isn't a debugger command, the text is automatically considered an _eval_ command and sigils are checked to determine the default type. And to reduce typing, by default I have aliases of _eval$_, _eval%_ and _eval@_ to _$_, _%_ and _@_ respectively. So above where we write: _eval$ @ARGV == 0_, you could also write: _$ @ARGV == 0_. 


With auto evaluation and sigils, the above ways to write `0 == @ARGV` are:

     0 == @ARGV   # Note: not @ARGV == 0
     scalar @ARGV == 0 # or more verbosely eval scalar @ARGV == 0
     $ @ARGV == 0

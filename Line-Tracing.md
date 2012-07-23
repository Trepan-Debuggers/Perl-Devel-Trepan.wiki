I mentioned that I was working a Perl debugger to a colleague, Herbie Chong. He lamented that Perl doesn't have `set -x` tracing like POSIX shells do or according to him it requires some kind of recompilation of Perl. 

This is not the first time I've heard this lament. I added line tracing to _ruby-debug_; The command there is called `set linetrace on`. When I reorganized the command set in Ruby trepanning debuggers, it got renamed `set trace print` as there are other kinds of tracing, such as just saving the events in a buffer for later inspection than immediate printing. 

I said to Herbie that I'd add it to the Perl debugger, so here it is.
The command option is `-x` (same as in POSIX shells) or `--trace`. 

One of the cool things we can provide that the POSIX shells never did have is that we colorize the lines of code. Here is a recent run:

[[Devel::Trepan-linetrace.png]]

------

Also see Devel::Trace / Devel::Trace::More -- awwaiid

Cool! Do these colorize the lines? - rocky



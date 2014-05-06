# How do I run a shell command perl5db: `!!`

To send a command to the shell you basically run the [`eval`](https://metacpan.org/pod/Devel::Trepan::CmdProcessor::Command::Eval) command like:

     eval system echo "hi"

But if you go that route, look at [`set autoeval`](https://metacpan.org/pod/Devel::Trepan::CmdProcessor::Command::Set::Auto::Eval). More slick would be to create a macro for `!!` which does basically the above: 
    
    macro !! sub { system @_ }

Going further you could add the above to your start-up file `~.treplrc`.

# What is the equivalent of `x` ? 

It is eval. You could create an alias for eval as

    alias x eval

But please read the full information on the [eval command](https://metacpan.org/pod/Devel::Trepan::CmdProcessor::Command::Eval) and the links off of that. There is a lot of meat there that is not in perl5db's `x`. 

# How do I invoke from Perl instead of your stupid front end?

I'm used to invoking the perl debugger via `perl -d`:

    perl -d:Trepan -Ilib some_program

How to I swap in *Devel::Trepan* instead? 

Change `-d` to `-d:Trepan`. For example: 

         perl -d:Trepan -Ilib some_program

But if you want to set options, you'll have to do that via the environment variable *TREPANPL_OPTS*. Hold your nose and use the `--verbose` option on *trepan.pl* to see what actually gets passed in *TREPANPL_OPTS*, or run `eval $ENV{TREPANPL_OPTS}` inside the debugger. 

In some cases when you have recommended Perl Modules installed, _Devel::Trepan_ behavior will take advantange of those modules to provide extra features. Here is a list of optional Perl Modules and what features they provide:

# Optional Modules
* [Devel::Callsite](https://metacpan.org/pod/Devel::Callsite) &mdash; allows _Devel::Trepan_ to get and list specific OP addresses so you can know precisely where your program is stopped.
* [Data::Dumper::Concise](https://metacpan.org/pod/Data::Dumper::Concise) &mdash; basically *Data::Dumper* with some options set to make output more concise.
* [Data::Printer](https://metacpan.org/pod/Data::Printer) &mdash; the best of data structure display modules, in my opinion.
* [Eval::WithLexicals](https://metacpan.org/pod/Eval::WithLexicals) &mdash; adds support of evaluation up the call stack of *my* and *our* variables. Alas, there is no way to geta local variable values.
* [Term::ReadLine::Perl5](https://metacpan.org/pod/Term::ReadLine::Perl5) &mdash; gives (much better) command completion and the ability to save readline history.
* [Term::ReadLine::Gnu](https://metacpan.org/pod/Term::ReadLine::Gnu) is the second best in terms of add features
* _Term::ReadLine::Perl_ adds the least features, although it still provides some command editing ability.
* _Term::ReadLine_ &mdash; wrapper which may call one of these, but beware, you may need to coax it to prefer _Term::ReadLine::Perl5_.


# Optional Plugins

Plugins generally add dependencies on other Perl Modules. They are noted below.

* [Devel::Trepan::Shell](https://metacpan.org/pod/Devel::Trepan::Shell) &mdash; Adds command _shell_ which calls [Devel::REPL](https://metacpan.org/pod/Devel::REPL)
* [Devel::Trepan::Deparse](https://metacpan.org/pod/Devel::Trepan::Deparse) &mdash; Add commands _deparse_ which disassembles Perl code via [B::DeparseTree](https://metacpan.org/pod/B::DeparseTree) as well as _deval_ which sometimes a more robust _eval_ or _eval?_.
* [Devel::Trepan::Disassemble](https://metacpan.org/pod/Devel::Trepan::Disassemble) &mdash; Add command _disassemble_ which disassembles Perl code via [B::Concise](https://metacpan.org/pod/B::Concise)
* _Devel::Trepan::TTY_ &mdash; Adds command _set tty_ and options `--server tty`, and `--client_tty` which allow out-of process control via pseudo tty's.

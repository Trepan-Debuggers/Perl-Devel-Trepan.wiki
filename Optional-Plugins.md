Plugins generally add dependencies on other Perl Modules. They are noted below

* [Devel::Trepan::Shell](https://metacpan.org/pod/Devel::Trepan::Shell) &mdash; Adds command _shell_ which calls Devel::REPL
* [Devel::Trepan::Disassemble](https://metacpan.org/pod/Devel::Trepan::Disassemble) &mdash; Add command _disassemble_ which disassembles Perl code via B::Concise
* Devel::Trepan::TTY &mdash; Adds command _set tty_ and options `--server tty`, and `--client_tty` which allow out-of process control via pseudo tty's.
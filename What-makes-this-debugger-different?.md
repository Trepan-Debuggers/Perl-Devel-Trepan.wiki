## Emphasis on precision. 

Most other debuggers work off of the perl5db debugging base and wrap a fancier front-end to that. 
In contrast, I've worked a lot at the runtime interface to provide more accurate information.

### Breakpoints on calls and stopping at returns

In most (all?) other Perl debuggers, when you set a breakpoint on a function, you are in fact setting it at the first line of the function, not at the function call. Admittedly this may not matter in most instances, but there are subtle differences.

Likewise, the "finish" command stops just before returning, and not before the last statement that may cause a return. As a result you can inspect and change the return value.

### Showing OP location. 

This allows you to know exactly _where_ you are n the program. Sometimes even simple statements like 

    grep { $type eq $_ } qw(MSDOS DOS MSWin32 Epoc))

has more than one stopping point per location. And with the "deparse" plugin, you can find out exactly what Perl expression is up for evaluation next. 
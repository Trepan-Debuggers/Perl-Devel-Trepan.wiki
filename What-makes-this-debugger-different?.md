I think this debugger is unique among Perl debuggers in a several ways. It certainly was a _lot_ of work to be able to do things that this debugger does. In some areas it was the first to do these things; in some cases other debuggers have followed features added here.

## Contents

* [Emphasis on Precision](#emphasis-on-precision)
* [Frame Control](#frame-control)

## Emphasis on precision.

Most other debuggers work off of the perl5db debugging base and wrap a fancier front-end to that.
In contrast, I've worked a lot at the runtime interface to provide more accurate information.

### Breakpoints on calls and stopping at returns

In most (all?) other Perl debuggers, when you set a breakpoint on a function, you are in fact setting it at the first line of the function, not at the function call. If you write your subroutines something like this:

```
sub foo {
   $my_first_line = shift
}
```

and you set a breakpoint on the line that foo is at, you won't hit this. That's because most there is no control op (COP address) on the line _foo_ is on. We do a little better in that we tell you there isn't a breakpoint on that line. We also allow you though to set a breakpoint by function. 

Likewise, the "finish" command stops just before returning, and not before the last statement that may cause a return. As a result you can inspect and change the return value.

### Showing and Using the OP Location.

This allows you to know exactly _where_ you are n the program. Sometimes even simple statements like

    grep { $type eq $_ } qw(MSDOS DOS MSWin32 Epoc))

has more than one stopping point per location. And with the "deparse" plugin, you can find out exactly what Perl expression is up for evaluation next.

Going further, you can refine setting a breakpoint on a like with its OP location. The OP location is printed when you stop.

Consider this session:

```
trepan.pl example/square.pl
-- main::(example/multi2.pl:4 @0x437d3d8)
my ($i, $sqr, $odd) = (0, 0, 1);
set auto eval is on.
(trepanpl): disasm
Package Main
    main program:
    LISTOP (0x437d2a8) leave [1]
        OP (0x6557c08) enter
    #4: my ($i, $sqr, $odd) = (0, 0, 1);
        COP (0x437d2f0) dbstate
        BINOP (0x437d350) aassign [4]
            UNOP (0x437d410) null [149]
=>              OP (0x437d3d8) pushmark
                SVOP (0x2122fc8) const  IV (0x21195c8) 0
                SVOP (0x2122f60) const  IV (0x21195e0) 0
                SVOP (0x437d398) const  IV (0x65550e8) 1
            UNOP (0x2123078) null [149]
                OP (0x2123040) padrange [1]
                OP (0x21230f8) padsv [1]
                OP (0x21230c0) padsv [2]
                OP (0x2123008) padsv [3]
    #5: for ($i=0; $i<4; $i++) {
        COP (0x4370120) dbstate
        BINOP (0x437d1e8) sassign
            SVOP (0x437d230) const  IV (0x65550b8) 0
            OP (0x437d270) padsv [1]
        OP (0x43701c8) unstack
        BINOP (0x4370200) leaveloop
            LOOP (0x4370248) enterloop
            UNOP (0x43702a8) null
                LOGOP (0x43702e8) and
                    BINOP (0x437d128) lt
                        OP (0x437d1b0) padsv [1]
                        SVOP (0x437d170) const  IV (0x21196e8) 4
                    LISTOP (0x4370330) lineseq
                        LISTOP (0x4370518) leave
                            OP (0x43703b0) enter
    #6:     $sqr += $odd; $odd += 2
                            COP (0x4370560) dbstate
                            BINOP (0x43705c0) add [6]
                                OP (0x4370640) padsv [2]
                                OP (0x4370608) padsv [3]
    #6:     $sqr += $odd; $odd += 2
                            COP (0x43703f8) dbstate
                            BINOP (0x4370458) add [7]
                                OP (0x43704e0) padsv [3]
                                SVOP (0x43704a0) const  IV (0x653f8e0) 2
                        UNOP (0x437d080) preinc [5]
                            OP (0x437d0f0) padsv [1]
                        OP (0x4370378) unstack
    #8: print "sqr($i) = $sqr\n";
        COP (0x6557c50) dbstate
        LISTOP (0x6557ce8) print
            OP (0x6557cb0) pushmark
            UNOP (0x436fea0) null [68]
                OP (0x6557d30) null [3]
                BINOP (0x436ff10) concat [11]
                    BINOP (0x436ff58) concat [10]
                        BINOP (0x4370018) concat [9]
                            BINOP (0x4370060) concat [8]
                                SVOP (0x4370180) const  PV (0x2119838) "sqr("
                                OP (0x43700e8) padsv [1]
                            SVOP (0x43700a8) const  PV (0x6555148) ") = "
                        OP (0x436ffe0) padsv [2]
                    SVOP (0x436ffa0) const  PV (0x6555118) "\n"

```

Note that line 6 has two statements associated with it. It so happens the second stop location is  at `OP (0x43704e0) padsv [3]`. So to stop at line 6, but only if you are at the 2nd statement:

```
(trepanpl): break 6
Breakpoint 1 set in example/square.pl at line 6
(trepanpl): condition 1 Devel::Trepan::addr == 0x43704e0
(trepanpl): c
xx main::(example/multi2.pl:6 @0x43704e0)
    $sqr += $odd; $odd += 2
```

## Frame Control

Most other debuggers give you access only to the current frame only and evaluation works off of that. I think the reason that only the current frame is available is that in the presence of _local_ variables, evaluation is only accurate here.

Since we try to follow the _gdb_ command sent we include the frame-switching commands _up_, _down_, and _frame_. Even without accurate evaluation, these are conveniences for other commands like _list_, _break_, and _edit_ among other commands.

As for evaluation, although we can't be totally reliable, we can at least make an attempt to be helpful. _Devel::Trepan_ uses _Padwalker_ get values of lexically-scoped variables. To the extent that in Modern Perl, lexical values are used exclusively over _local_, you'll get the right answer. Still, we do give a warning when you do an evaluation in a frame other than the top-most one.

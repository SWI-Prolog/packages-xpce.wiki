# The SWI-Prolog execution profiler

<div align="center">
<img width="1357" alt="Profiler" src="https://github.com/user-attachments/assets/0f78050b-c016-4f06-89a0-f37789d6a73f" />
<div><b>The SWI-Prolog execution profiler</b></div>
</div>
<br><br>

The execution profiler may be used to find bottlenecks in your code.
It is typically invoked using

    ?- profile(my_goal).

On completion of `my_goal`, this shows a window with two sub windows.
The left pane shows all predicates that have been executed by `my_goal`
sorted by the cumulative time spent in them.  Clicking a predicate shows
the details in the right pane.  The details show the callers and callees
and how time is distributed among them.   Predicates are shown as links
and may be clicked to examine the source code.

The profiler may also be triggered from the [[thread]] view.  This allows
collecting data from a running thread for a while and showing this data.

The predicate `profile/2` provides additional options.  Notably the
option `time(wall)` may be used to sample wall time rather than CPU
time.  This may be used to investigate time spent in I/O.  The option
`ports(true)` can be used to get __accurate port counts__.  On some
cases of mutual recursion this can use a lot of resources, which is
why the default is `ports(classic)`.  Classic mode gets the _Call_
ports correct, but may give wrong counts on the other ports.

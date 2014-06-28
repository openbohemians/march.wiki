## Stack Images

**REJECTED**

It occurred to me today that it would be possible to have a Forth that is not purely postfix. In fact in need not be prefix or infix either. It would simply be based on *stack images*. For example,

    x:int avg y:int :
      x + y / 2 ;

    3 avg 5  -> 4
    
It works simply enough: `3` is first put on the stack, then `avg` and finally `5`. With each addition the interpreter is looking for a *stack match*. When `5` finally makes it on the stack it matches our definition --an integer followed by a literal `avg` followed by another integer, so it preforms the calculation resulting in `4`.

It is even possible to handle precedence with this in a very simple way. When the interpreter encounters an open paren `(`, it handles it much the same fashion as calling another definition. It puts the current content of the stack aside, and begins working on the content after the open paren until it gets to a close paren `)`. At which point is retrieves the old stack and starts adding the new *parenthetical stack* to it one token at a time. And so the processing continues as before. That's pretty cool --how basic the process while and still being purely stack based.

One downside is that it makes local variables an absolute must, which should be clear from the example. It also make the rules of matching a little more involved. But that's a minor point --postfix has it's own quarks in that regard too, and either way it isn't terribly difficult to figure out.

Some interesting consequences arise from this. Infix along with either prefix or postfix would most likely come to dominate the language, because heavy method overloading of prefix and postfix would tend to conflict. But it would be largely at the discretion of the developer for a given program. In fact it would even be possible to automatically reverse the orientation of an imported library to suite one's one tastes! But there in lies what is probably the killer issue with this approach. It's too damn flexible and could make reading code too difficult.

    normal-point x:int y:int :
      x / (x + y) 
      y / (x + y)

    x:int y:int plot :
      draw-point (x y normal-point);

In the end this doesn't work. Consider above where in normal-point. If a word `int int /` is defined it is going to mess up the return value.



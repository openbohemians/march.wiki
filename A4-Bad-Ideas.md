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


### Stack Pronouns

Now we are really going to blow your mind. Have you ever heard of the artificial language Loglan or it's off-spring Lojban? These are predicate based languages, which means, just like computer languages, the verb of a sentence takes a set of arguments in a prescribed order. But they have a clever way to rearrange that order if necessary using pronouns. These pronouns all follow a very simple pattern, a constant followed by vowel, such that the vowel conveys a position. In Loglan they are `da`, `de`, `di`, `do`, `du` and in Lojban, `la`, `le`, `li`, `lo` and `lu`.

Can we utilize that idea in March? For kicks and giggles, lets just take these words at face value. Lets say that these words refer to a place on the stack starting with `la` and `da` at the top of the stack and moving backward. When we use a `l*` word it simply copies the word from the location and puts it on the top. Where as `d*` words will do the same but also drop the object from the location; except for `da` which will just remove it (since it is useless to remove it and put it right back).

| Pronoun | Image              |
|---------|--------------------|
| `la`    | (c b a -- c b a a) |
| `le`    | (c b a -- c b a b) |
| `li`    | (c b a -- c b a c) |
| `da`    | (c b a -- c b)     |
| `de`    | (c b a -- c a b)   |
| `di`    | (c b a -- b a c)   |

Now we can say awesome things like `la de da`, and have it actually means something technical. I mean how awesome is that! :wink:

Alas, strange terminology aside, there is a problem with this design. Once a word is used the stack changes, subsequently these words no longer correspond to the same objects they would have prior. While logical, it is very difficult for the human mind to keep track of these "shifting sands". This is not how we use pronouns in actual language. Once a pronoun is used in a sentence it sticks to its reference. And there in, I believe, lies the **whole problem with stack manipulation**.

Okay, so we've had our fun. March won't be implementing loglna/lojban pronouns (at least not until people start speaking those languages commonly). But we have learned a valuable lesson, and fear not, there is a silver lining.

* `this` - top of the local stack
* `that` -  bottom of the local stack
* `these` -  top to bottom, but excluding the bottom
* `those` -  top to bottom, but excluding the top

The nice thing about these pronouns, it that even if you clear the local stack, they refer to the original.


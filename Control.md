March has a single flow control syntax.

    0 #{ "doesn't happen" print }
    1 #{ "does happen" print }
    2 #{ "happens twice" print }

Else condition

    0 #{
        "not this"
      |
        "but this"
      }

Loop

    oo #{ "forever" }

While

    oo #{ i 4 = break? "four times" }


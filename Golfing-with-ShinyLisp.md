# Golfing with ShinyLisp

This page is for those who are familiar with basic Lisp syntax and would like to learn what this language is all about. If you've never seen Lisp code before, I suggest you start with [[Intro to Lisp]] and come back here after that.

The basic need-to-know form in ShinyLisp is `=`, which is used for assignment.

    (= a 3)

This assigns the value `3` to the variable `a`. If the variable does not exist, it is created. If we want to make a function, we simply quote a list.

    (= f '(print "You called the function f"))
    (f)

This will define a function called `f` which prints a predefined string. We then call the function.

For those who have seen Lisp, you might understandably pose the question: With all of those parentheses, how can Lisp possibly act as a golfing language? The answer is quite simple: We find creative ways to tell the code where our parentheses are. Let's take an ungolfed Lisp expression.

    TODO
Hi

Before we begin, let's go over a few definitions.

A "potpat" is a node that has the potential of becoming an assignment- and/or a binding-pattern -- these nodes are`MemberExpression`, `AssignmentExpression`, `ObjectExpression`, `Property` (almost), `Identifier`, and `ArrayExpression`; please note though, that while `[a]` is a `potpat`, `-[a]` is not, because it can't appear to the left of an assignment.

A "parpos" node is a node that can be an arrow parameter. in `([a, { b = [[e], l] = 12}])`, `a` and `b` are parpos nodes; in `-([a])`, there is no parpos, because the `-` behind the `(` will make it impossible for the paren to serve as the parameter list of an arrow function.

A "tricky" situation (as I have no other name for it) is, broadly speaking, a situation in which the node is _probably_ an error, but its erroneousness can not be ascertained.

consider the following cases:
```js
"use strict";
[ eval, // not yet an error, but as a part of a "potpat", it might well turn into an error.
  arguments = 12 // an error, but may not be the first one, so it will not immediately throw
]
; // <-- now we are sure about `arguments = 12` being an actual error

[ eval,
  arguments = 12
]
= // <-- now we are sure about `eval` being an actual error; `arguments = 12` is no longer the first error
12;

[{ a= b }, // possible error #1
 [ arguments ] = 12, // possible error #2
]
= // raise #2
12;

(
   12, // surprisingly, it is not considered tricky, because it is not potpat
   [(a)], // possible error #1 -- if it is a parpos, `(a)` will be an invalid parameter
   e * 12, // this is not tricky either
   {a=b} // possible error #2 -- if it isn't a parpos, it will be an unsatisfied assignment
)
; // raise #2

(
    [(a)], // possible error #1
   12,
    e * 12, 
    {a=b} // possible error #2
) => /* <-- raise #1 */ 12
// please note that, in the case above, if `12` had come first, it'd have been the error finally raised --
// "possible" errors, like their name suggests, are raised if only no error has happened before them.

function* l() {
   "use strict";
   (a=yield, // possible error #1-- it is a parpos node, and if it turns out to be an actual param, 
                 // it is not allowed to contain a yield expression
    arguments=12 // possible error #2
    )
    ; // raise #2

    (a=yield, // possible error #1
     arguments = 12 // possible error #2
    ) => /* <-- raise #1 */ 'l';
}  
```

To generalize,

* container nodes, that is, `ArrayExpressions` and `ObjectExpressions`, that can be at an assignment's left hand side, should maintain an "error state" for when they turn out to be binding patterns (if they are also parpos), another one for when they turn out to be assignment patterns, and yet another one for when they turn out to be actual expressions.

Exmpale:

Actual code:
```js
"use strict";
[[arguments], [eval=12]] = 12
```

Marking process:
```js
1:[                  
// paren1: null assig1: null simple1: null
  10:[                 
  // paren10: null assig10: null simple10: null
    100:arguments        
    // paren100: null assig100: (arguments)@[ea-assig|arguments] simple100: null
  // paren10: null assig10: (arguments)@[ea-assig|arguments] simple10: null
  ] // <p:a:s> = <null:[arguments]@[ea-assig|arguments]:null>
// paren1: null assig1:[arguments]@(ea-assig|arguments) simple1:null
  11:[  
  paren11: null assig11: null simple11:null
    111:eval 
    // paren111: null assig111:eval@(ea-assig|eval) simple111: null
      =        
      // paren111a: null assig111a: eval@(ea-assig|eval) simple111a: eval@(ea-assig|eval)
      12
  ] // <p:a:s> = <null:[eval=12]@(ea-assig|eval):[eval=12]@(ea-assig|eval)>
] // paren1: null assig1:[arguments]@(ea-assig|arguments) simple1:[eval=12]@(ea-assig|eval)
```

There is also an extreme case; considering we are in a generator, what should the error for the following code be?
```js
(yield)=>12
```
looks rather simple -- it should be "yield can not be an array parameter when in a generator".

But what about this one (again considering we are inside a generator)?
```js
(yield = 12) => 12
```
This one should raise the same error as above; but this means we should actually postpone an outright error -- a **syntactic** one (rather than a semantic one, which would've been easier to deal with) --until the `)` is reached.

But of course things are not that hard, and the "syntactical" error we are worrying about is only contextually considered a syntax error, since in a non-generator, non-strict context, `yield = 12` is indeed allowed.

The case is dismissed though -- `yield` is an actual **keyword** inside a generator, so `(yield)=>12` and `(yield=12)=>12` will be just as erroneous as `(while)=>12` and `(while=12)=>12`.

That makes for the foreword.

Jazzle is currently using multiple variables (`firstYS`, `parenYS`, `firstElemWithYS`, `firstParen`, `firstUnassignable`, `firstNonTailRest`, `firstEA`, `firstEAContainer` :sweat_drops:) to track all the issue above, and while it does a decent job tracking all these tricky cases, it still looks like to be doing it in a more complicated fashion than it actually should.

I believe a more straightforward (and more lightweight) approach has got to be found.

As an analogy, there are two ways for counting sheep:

One is to count the hooves, and divide the result by 4; this approach needs top-notch counting skills.

The other is to count the heads; even I can do it.

But looks like jazzle in its current state is counting the hooves, and that is why I've written this note-to-myself.
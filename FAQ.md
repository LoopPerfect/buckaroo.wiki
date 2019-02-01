# Why F#? 

We *really* wanted to use C++ to implement Buckaroo, but the lack of monads and tail-call recursion made it a quite scary task and hard to get it right. We invested quite a lot of time implementing the necessary building blocks (e.g. [Conduit](https://github.com/LoopPerfect/conduit), [Satori](https://github.com/LoopPerfect/satori)), but concluded that the Corotine TS is not _quite_ ready for such a task. We had to fight with many compiler bugs and even ICEs (Internal Compiler Exceptions)!

C++ is _absolutely_ the best tool for many applications, but package management (IO-bound, extremely complex execution flow) is currently not one of them. You need to use the right tool for the job!

Still, we remain hopeful that the standards committee will implement these features! :pray: 


# Do I need to use Mono then?

Nope! _Absolutely not!_ Buckaroo is built using .NET Core AoT compilation to create a native executable that is then bundled into a single portable app. You can just `wget` and go! :sunglasses: 


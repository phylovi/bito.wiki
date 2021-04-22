## C++ programming notes

Let's keep everything as simple as possible, with simple inheritance hierarchies and clear interfaces.


### Development environment

Set up your development environment to provide detailed errors and warnings-- this will teach you a lot about the language as you cod.

I strive to satisfy clang-tidy as per the associated `.clang-tidy` file but you will see that I'm not all the way there.
I use vim + [ALE](https://github.com/dense-analysis/ale) + clangd + clang-tidy.
Sane people will use an IDE.


### Books

You do not need to pick up some huge C++ programming tome.

* Stroustroup's [A tour of modern C++](http://www.stroustrup.com/Tour.html) is small and quite lovely. 
* Martin's [Clean Code](https://www.goodreads.com/book/show/3735293-clean-code) has a lot of thought-provoking information. However, you can get a lot of the main points (as well as some some things that I also disagree with) by reading [this review](https://henrikwarne.com/2015/01/03/book-review-clean-code/). 

### Cppcon back to basics talks

These are really great!

Herb Sutter [did a 2014 talk](https://www.youtube.com/watch?v=xnqTKD8uD64) where he lays out the C++ core guidelines for using pointers and references. That's really valuable. (We don't use his "always use auto even if you want to specify a type" idiom.)

#### [cppcon 2019 back to basics talks](https://www.youtube.com/watch?v=iz5Qx18H6lg&list=PL5qoVlA-tv09ykIIPHP9N6vgJaFPnYWCa) 

I have watched most of these, and they are really good.

* All of the Arthur O'Dwyer talks are great (though type erasure is least important and should come last)
* The move semantics talks are good (if quite detailed)
* The C++ code smells talk is very recommended and entertaining
* [here is the key several minutes of the "Const as a promise" talk](https://youtu.be/NZtr93iL3R0?t=1592)

### Scott Meyers talks

* The [Effective Modern C++ sampler](https://www.youtube.com/watch?v=IqVZG6jWXvs) contains most of what you want to know from his book of the same title; there is [an entire playlist](https://www.youtube.com/watch?v=fhM24zs1MFA&list=PLmxXlAVb5hkyq5njldMEPYdOqTAQPLChR) that appears to go into a lot more detail (e.g. decltype magic)
* [CPU Caches and why you care](https://www.youtube.com/watch?v=WDIkqP4JbkE) is great for understanding and planning for performance

### Other talks

* [Sean Parent's C++ Seasoning](https://www.youtube.com/watch?v=W2tWOdzgXHA) talk is a classic. I've listened to a few other talks on the [Sean Parent playlist](https://www.youtube.com/playlist?list=PL6aMetZBFXsxN5rLng0Ptd6yAkxi4Zf-t) and they are all worthwhile.
* Matt Godbolt's [talk about compilers](https://www.youtube.com/watch?v=w0sz5WbS5AM) should convince you that you don't have to worry about optimizing little things in your code and should focus on clarity and larger structure
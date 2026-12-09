title=On "Readable Code"
date=2026-12-9
type=post
tags=thinking, programming, engineering, language, language design
status=published
description=A deeper dive into what was probably intended as a meme on LinkedIn.
~~~~~~

*tl;dr* While spending the evening cruising (where else?) LinkedIn, an interesting post crossed my feed. One of those "Which is better?" posts, it shows the same function, written two ways, one in a very verbose, baby-step after baby-step style, and the other clearly written by a C programmer whose life is being trimmed with every keystroke. My take on it? "Better" is a relative term--and the relativity is relatively easy to unpack.

<!--more-->

But first, the code in question (both are JavaScript, presumably):

```
const countWords = s =>
  s.split(/\s+/).reduce(
    (a, w) => (a[w] = (a[w] || 0) + 1, a), {}
  )
```

vs

```
function countWords(text) {
    const words = text.split(/\s+/);
    const counts = {};
    for (const word of words) {
        if (counts[word] === undefined) {
            counts[word] = 0;
        }

        counts[word]++;
    }
    return counts;
}
```

Quick caveat: I'm taking on faith that both do the same thing--if there's a bug in there, it's probably in my re-typing of the code, but eyeballing it, they both look correct.

And, interestingly enough, both rely foundationally on the use of a RegEx to do the actual splitting of the words into constituent parts--the more verbose function would be even more verbose if the RegEx were abandoned in favor of a simpler "string-split" that takes an array of characters to split on (commas, spaces, punctuation, and so on).

But I digress: The question asked is, **Which one is better?** And the obvious answer is, "The more readable one." Code often strives to be "human readable", but that's a definition that doesn't say anything--by virtue of the fact that you have eyeballs (or a screen reader, if you're hard-of-sight) and are reading this post, both fit the definition of "human readable." People groan when I say that, and then say, "You know what I mean." Sure, but what you *mean* is inside your head, whereas all I can do is work with what you *say*. You say you want the "more readable" one. But which one is that? 

Believe it or not, I'm not automatically assuming that the second one is more readable than the first, because to make the case that it's "more readable", we have to ***consider the reader***.

### Historical Interlude
Let's take a quick aside for a moment: If you recognize what this C code does:

```
char* src = /* ... some string */
char* dst = /* ... an allocated buffer */
while (*dst++ = *src++)
    ;
```

... make sure you've scheduled your colonoscopy for next year. *(NOTE: I cannot claim credit for this example--James Coplien used it in the introduction of his C++ Patterns and Idioms book.)*

If you are a Java, C#, JavaScript, Ruby, hell almost any kind of programmer *other* than a C programmer, you really have no idea what this is doing, and probably suspect it to be a bug because you've seen articles that talk about how the conditional expression in a loop like this should never use the assignment (`=`) operator, but the comparison (`==`) operator. But I assure you, it is correct as written, and what it does is very simple and very fast: It copies the contents of `src` into `dst`, and when it hits the `0` that ends every C string, the assignment of 0 yields an expression result of 0, which is considered "falsy" in traditional C, and the loop terminates. That's why there's no body to the loop--all the work is done dereferencing the `src` pointer, which yields a character, assigns it to the current location of the `dst` pointer, then after each pointer is dereferenced, increments each pointer by one byte (this happens after the dereference because it's a postfix increment). Literally everything takes place in the conditional expression.

Some call this elegance. Some call this a hack. I call it idiomatic for C developers of a certain number of years of experience.

You see, every language has idioms to them--that was Cope's point in his book all those years ago. Idioms are the common patterns we repeat because the language encourages us to think in particular ways and/or runs into limitations on how we express our thinking into the language. C was always intended as a low-abstraction replacement for assembly language, so it makes sense that a lot of its idioms are going to be to play around with pointers and have "raw" access to what's going on around you in your program. That's not a failure--that's literally C "behaving as intended".

### Second Historical Interlude
When Bjarne Stroustrup created C++, he wanted to put object-oriented semantics around the C language. Some today say he wanted to put lipstick on a pig, but the truth is, most GUI programs of the late-80s and early-90s were already object-oriented and written in C: the Windows API, the X/Window API, the Mac API, they all had whole encyclopedias of C procedures that took a common opaque type as the first parameter:

```
/* Windows C API code */
HWND hWnd = CreateWindow(...);
char* windowText = GetWindowText(hWnd, ...);
SetWindowText(hWnd, ...);
CloseWindow(hWnd, ...);
```

If you remember the days of C++, one of the syntactic sugars that C++ introduced was that of the *implicit this pointer*, meaning every C++ method had an implicit first parameter--named `this` by the language--that was available and uniquely identified the object being called/used. That "this" pointer is essentially the same thing as that "hWnd" in my example.

In other words, Bjarne wasn't diving off a high dive, he was really codifying the common usage pattern of the day into syntax that was easier for all of us. If you are coming to the C++ language for the first time  in 2026, you don't have the context and the history and everything just feels weird and arcane. You probably don't care about pointers (and you *certainly* don't want to *shudder* manage memory by hand!), and you definitely don't think about iterating through an array as a byte-based thing. Particularly if you learned programming using Python or Ruby, or even C# or Java, you think about iterating through a container using an iterator object (which, by the way, was another thing C++ pioneered, but by the time they got that all standardized people were already all ga-ga over the new Java kid on the block).

I'm not here to bemoan the poor treatment of C++ by the world, by the way. (Though my understanding is that Bjarne is a little bitter.) I'm here to point out that if you're not in the same headspace (context, experience, familiarity) as the person who wrote the code, ***it will always look foreign to you. No matter the language, no matter the syntax.***

### Wrapping Up
Which brings us back around to the meme: Neither is "better" because we don't know the context of the reader. First-year student who's got no clue was RegEx is? Neither is acceptable. Professional JavaScript developer who learned after doing Java for a few years? The second is probably more comfortable, though the Java community's tendency to avoid RegEx will probably make fingers twitch to pull it out. Professional JavaScript developer who learned after doing C/C++ for a few years? Probably the first. A Ruby developer will probably want to rewrite the thing in [Opal](https://opalrb.com/) just because, and the Haskell developer will mutter something about "monads" and stomp away yelling at the cloud about something.

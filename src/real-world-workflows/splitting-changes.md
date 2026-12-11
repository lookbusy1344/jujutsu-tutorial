# Splitting a change with `jj split`

`jj squash` takes two changes and makes them one. Sooner or later, we'll want to
go the other way. Maybe we sat down to fix a bug, noticed something unrelated,
tidied it up while we were there, and ended up with one change doing two jobs.
Those jobs will be easier to understand and review if we separate them.

That's what `jj split` is for.

Here's the situation. We meant to add a function, but we wrote some
documentation at the same time:

```console
$ jj st
Working copy changes:
A DOCS.md
A main.rs
Working copy  (@) : ynplyknw dce433ae two unrelated things at once
Parent commit (@-): mllnrzow 4d1201b4 initial
```

Two files, two unrelated jobs, one change. Let's pull the docs out:

```console
$ jj split DOCS.md -m "add some docs"
Selected changes : ynplyknw cd1826ed add some docs
Remaining changes: mxvnxuyl 618910f4 two unrelated things at once
Working copy  (@) now at: mxvnxuyl 618910f4 two unrelated things at once
Parent commit (@-)      : ynplyknw cd1826ed add some docs
```

We named the paths we wanted to peel off, and `-m` gave the new change its
description. Now there are two:

```console
$ jj log --limit 3
@  mxvnxuyl steve@steveklabnik.com 2024-03-20 11:44:17 618910f4
│  two unrelated things at once
○  ynplyknw steve@steveklabnik.com 2024-03-20 11:44:17 cd1826ed
│  add some docs
○  mllnrzow steve@steveklabnik.com 2024-03-20 11:43:36 4d1201b4
│  initial
```

The docs went into the first change, and everything else stayed in the second.
The second still has the old description, "two unrelated things at once", which
isn't accurate any more. We should use `jj describe` to give it a better name.
`jj` can split the change for us, but it can't know what the two parts mean.

We can also name both halves during the split. If we leave off `-m`, `jj` opens
one editor with both descriptions in it, one after the other:

```text
JJ: describe 5c0e8a1d93f2 -------
JJ: Enter a description for the selected changes.
two unrelated things at once

JJ: Change ID: ynplyknw
JJ: This commit contains the following changes:
JJ:     A DOCS.md
JJ:
JJ: describe 7b42d6e0a1c8 -------
JJ: Enter a description for the remaining changes.
two unrelated things at once

JJ: Change ID: mxvnxuyl
JJ: This commit contains the following changes:
JJ:     A main.rs
```

Each description sits under its own `JJ: describe` line, and the file list
reminds us which half is which. We edit both, save, and the split is done with
nothing left to fix up.

One detail worth noticing: the *selected* part kept the original change ID,
`ynplyknw`, and the remainder got a fresh one. The part you pull out is treated
as the continuation of the original change.

## Splitting interactively

Naming paths works when the split falls on file boundaries. Often it doesn't,
and we have two jobs tangled up in the same file. Let's say we set out to make
our program a bit friendlier, and improved a few comments along the way:

```console
$ jj diff --git
diff --git a/src/main.rs b/src/main.rs
index ba1a7af2a4..a5b9d9afa0 100644
--- a/src/main.rs
+++ b/src/main.rs
@@ -1,6 +1,10 @@ fn main() {
 /// A "Hello, world!" program.
+///
+/// It is very polite.
 
 fn main() {
     println!("Hello, world!");
+    println!("How are you?");
+    // Always finish with a farewell.
     println!("Goodbye, world!");
 }
```

The new `println!` is our feature. The other three lines are comments, and one
of them is right up against the line we want to separate it from. With `git`,
we'd use `git add -p` here, and we'd have to edit the hunk by hand to get
between those two lines.

Let's run `jj split` without any paths:

```console
$ jj split -m "explain the program"
```

This opens the same TUI we saw with `jj squash -i`. It starts out folded, so
let's hit `f` to see what's inside our file:

```text
[File] [Edit] [Select] [View]
( ) src/main.rs                                                            (-)
        1 /// A "Hello, world!" program.⏎
  [ ] Section 1/2                                                          [-]
    [ ] + ///⏎
    [ ] + /// It is very polite.⏎
        2 ⏎
        3 fn main() {⏎
        4     println!("Hello, world!");⏎
  [ ] Section 2/2                                                          [-]
    [ ] +     println!("How are you?");⏎
    [ ] +     // Always finish with a farewell.⏎
        5     println!("Goodbye, world!");⏎
        6 }⏎
```

Nothing is selected yet. The round brackets show where our cursor is, and
everything with a pair of brackets can be selected: the whole file, a section,
or a single line.

We want all of the first section, so we press the down arrow to move to it and
then space to select it. From the second section we only want the comment, so we
keep going down until we're on that line, and press space again:

```text
[File] [Edit] [Select] [View]
[◐] src/main.rs                                                            [-]
        1 /// A "Hello, world!" program.⏎
  [●] Section 1/2                                                          [-]
    [●] + ///⏎
    [●] + /// It is very polite.⏎
        2 ⏎
        3 fn main() {⏎
        4     println!("Hello, world!");⏎
  [◐] Section 2/2                                                          [-]
    [ ] +     println!("How are you?");⏎
    (●) +     // Always finish with a farewell.⏎
        5     println!("Goodbye, world!");⏎
        6 }⏎
```

A `●` means that everything there is selected, and a `◐` means that only some of
it is. The first section is full, the second is half and half, and so the file
is too. That's what we wanted, so we hit `c` to confirm:

```console
Selected changes : kuplmqtv 23d99a03 explain the program
Remaining changes: vszzxyxv 8ee3c72b ask how the world is doing
Working copy  (@) now at: vszzxyxv 8ee3c72b ask how the world is doing
Parent commit (@-)      : kuplmqtv 23d99a03 explain the program
```

What we selected went into the first change, and what we didn't went into the
second. Let's check that they contain what we think they do. The first one is
now our parent:

```console
$ jj diff --git -r @-
diff --git a/src/main.rs b/src/main.rs
index ba1a7af2a4..78a4bcae7b 100644
--- a/src/main.rs
+++ b/src/main.rs
@@ -1,6 +1,9 @@ fn main() {
 /// A "Hello, world!" program.
+///
+/// It is very polite.
 
 fn main() {
     println!("Hello, world!");
+    // Always finish with a farewell.
     println!("Goodbye, world!");
 }
```

All of our comments, and nothing else. And here's what's left in `@`:

```console
$ jj diff --git
diff --git a/src/main.rs b/src/main.rs
index 78a4bcae7b..a5b9d9afa0 100644
--- a/src/main.rs
+++ b/src/main.rs
@@ -4,6 +4,7 @@ fn main() {
 
 fn main() {
     println!("Hello, world!");
+    println!("How are you?");
     // Always finish with a farewell.
     println!("Goodbye, world!");
 }
```

If you get lost in the TUI, hit `q` to quit, and `jj` leaves the change as it
was. If you only notice a mistake after confirming, `jj undo` puts the two
halves back together and you can try again.

We can also pass `-i` along with some paths, and the TUI will only show us those
files. That's handy when a change is large and we already know roughly where the
tangled part is.

## Splitting something other than the working copy

Everything so far has split `@`. Use `-r` for any other change:

```console
$ jj split -r mxvnxuyl extra.txt -m "just the extra file"
Rebased 1 descendant commits.
Selected changes : mxvnxuyl 14798ea1 just the extra file
Remaining changes: nkrkylxx 6f0f5589 the middle commit
Working copy  (@) now at: uwmkvzlt f2e56704 a child commit
Parent commit (@-)      : nkrkylxx 6f0f5589 the middle commit
```

That change was in the middle of a stack with work on top of it, and we can see
that `jj` rebased the descendants automatically. Just like our earlier
rewrites, the working copy didn't move.

The automatic rebase is especially useful when the change is in the middle of
a stack. With `git`, we would usually start an interactive rebase, stop at the
commit, separate its contents, and then continue the rebase. Here we can name
any commit we're still allowed to rewrite, and `jj split` takes care of its
descendants for us.

## Two children instead of a parent and a child

By default the halves end up stacked, one on top of the other. If they're
genuinely independent, `-p` makes them siblings instead:

```console
$ jj split -p DOCS.md -m "add some docs"
```

Now you have two changes side by side, both on the original parent. That's an
anonymous branch, and we'll learn all about those in
[the next section](../branching-merging-and-conflicts/anonymous-branches.md).
It's handy when you split one change into two pull requests that don't depend on
each other.

## Where this fits

Between `jj squash` and `jj split`, we can move work in either direction: merge
changes together, break them apart, and move pieces between them. The next
chapter adds `jj absorb`, which places each hunk into whichever ancestor already
touched those lines. Together, these commands make rearranging history feel a
lot more like ordinary editing.

# Setting work aside without a stash

Let's say we're halfway through a feature when somebody points out a bug that
needs fixing right now. Our code doesn't even compile at the moment, and we'd
like a clean copy of the project to work from. With `git`, this is when I'd
reach for `git stash`.

`jj` doesn't have a stash, and we already know everything we need to manage
without one. Our half-finished work is in `@`, and `@` is a commit. We can leave
it where it is and go somewhere else.

## Leaving our work behind

Here's our situation. We've started writing a function that greets people by
name, and we've added a file of notes to ourselves:

```console
$ jj st
Working copy changes:
A NOTES.md
M src/main.rs
Working copy  (@) : wozwoxts afa11d49 (no description set)
Parent commit (@-): krqnknzs ed8d5d56 hello world
```

We'll want to recognize this later, so let's give it a description first:

```console
$ jj describe -m "wip: greet people by name"
Working copy  (@) now at: wozwoxts 4339a1fd wip: greet people by name
Parent commit (@-)      : krqnknzs ed8d5d56 hello world
```

The `wip:` doesn't mean anything to `jj`, it's a note for us. Now we can start
a new change from the last good commit, which is the parent of the one we're on:

```console
$ jj new @-
Working copy  (@) now at: pmoyktoy 05007b4f (empty) (no description set)
Parent commit (@-)      : krqnknzs ed8d5d56 hello world
Added 0 files, modified 1 files, removed 1 files
```

That last line tells us that our files have changed on disk. `src/main.rs` is
back to how it was in `hello world`, and `NOTES.md` is gone. You may remember
that `git stash` leaves untracked files behind unless you pass `-u`. `jj` had
already picked up `NOTES.md` as part of our change, so it was put away with
everything else.

So where did our work go? Let's look at the log:

```console
$ jj log
@  pmoyktoy steve@steveklabnik.com 2024-03-28 15:12:31 05007b4f
│  (empty) (no description set)
│ ○  wozwoxts steve@steveklabnik.com 2024-03-28 15:12:31 4339a1fd
├─╯  wip: greet people by name
○  krqnknzs steve@steveklabnik.com 2024-03-28 15:12:31 ed8d5d56
│  hello world
◆  zzzzzzzz root() 00000000
```

It's right there, next to the change we're about to work on. The history has
forked, and we'll talk much more about that in the chapter on
[anonymous branches](../branching-merging-and-conflicts/anonymous-branches.md).
This is the part I like most. It's easy to forget what's in a stash, or that we
have one at all. Here, the unfinished work shows up every time we run `jj log`,
with a description and a parent like any other change.

## Picking it up again

The bug turned out to be a typo in our greeting. We fix it and commit:

```console
$ jj commit -m "fix typo in greeting"
Working copy  (@) now at: kzwwwkyt c31a9b6f (empty) (no description set)
Parent commit (@-)      : pmoyktoy 7ec87b5e fix typo in greeting
```

To get back to our feature, we could run `jj edit wozwoxts` and carry on from
where we were. But our feature still sits on top of the old `hello world`,
without the typo fix. I'd like to have the fix too, so let's move our work on
top of it and then edit it:

```console
$ jj rebase -r wozwoxts -o pmoyktoy
Rebased 1 commits to destination.
$ jj edit wozwoxts
Working copy  (@) now at: wozwoxts d38af3d8 wip: greet people by name
Parent commit (@-)      : pmoyktoy 7ec87b5e fix typo in greeting
Added 1 files, modified 1 files, removed 0 files
```

`jj rebase` moves changes around the graph: `-r` is the one we want to move, and
`-o` is the one it should go onto. Our notes and our unfinished function are
back on disk, the typo is fixed, and the log is a straight line again:

```console
$ jj log
@  wozwoxts steve@steveklabnik.com 2024-03-28 15:12:31 d38af3d8
│  wip: greet people by name
○  pmoyktoy steve@steveklabnik.com 2024-03-28 15:12:31 7ec87b5e
│  fix typo in greeting
○  krqnknzs steve@steveklabnik.com 2024-03-28 15:12:31 ed8d5d56
│  hello world
◆  zzzzzzzz root() 00000000
```

The empty change we were on, `kzwwwkyt`, has disappeared. `jj` cleans up an
empty change with no description when we move away from it.

If the fix and the feature had touched the same lines, we'd have a conflict to
deal with, just as `git stash pop` can give us one. We'll see how those work in
[the chapter on conflicts](../branching-merging-and-conflicts/conflicts.md).

## Pulling it into the change we're on

Sometimes we don't want to go back to the old change. We'd rather have its
contents in the change we're working on now, which is closer to what
`git stash pop` does. We can use `jj squash` for that. If we go back to the
moment just after we committed the typo fix, we could have run this instead:

```console
$ jj squash --from wozwoxts
Working copy  (@) now at: kzwwwkyt feba98b2 wip: greet people by name
Parent commit (@-)      : pmoyktoy 7ec87b5e fix typo in greeting
Added 1 files, modified 1 files, removed 0 files
```

We've seen `jj squash` move `@` into its parent. With `--from`, it takes the
contents of another change and moves them into `@`. That leaves `wozwoxts`
empty, so `jj` abandons it. Since our working copy had no description, it took
the one from the change we squashed.

And if we decide we don't want the work after all, `jj abandon wozwoxts` throws
it away. If we regret that, `jj undo` brings it back.

## Setting aside only part of our work

What if we only want to put some of our changes away? Let's go back to
our unfinished feature as it was before we rebased it. We'd like to keep the
function in front of us but get the notes out of the way, so we split them off:

```console
$ jj split -p NOTES.md -m "wip: notes"
Selected changes : wozwoxts 98048951 wip: notes
Remaining changes: xyvuluwk a9664b66 wip: greet people by name
Working copy  (@) now at: xyvuluwk a9664b66 wip: greet people by name
Parent commit (@-)      : krqnknzs ed8d5d56 hello world
Added 0 files, modified 0 files, removed 1 files
```

The `-p` is important here. It puts the two halves side by side, so the notes
aren't underneath the work we're continuing with. `NOTES.md` is gone from disk,
and we're left with only the function:

```console
$ jj st
Working copy changes:
M src/main.rs
Working copy  (@) : xyvuluwk a9664b66 wip: greet people by name
Parent commit (@-): krqnknzs ed8d5d56 hello world
```

As we saw when [splitting a change](splitting-changes.md), we can leave off the
path to choose individual lines instead. Whatever we select is set aside, and
whatever we don't select stays with us.

One thing to watch for: the part we selected keeps the original change ID, so
`wozwoxts` is now the notes, and the work we're continuing with has a new ID.

## Finding what we set aside

With one or two of these around, `jj log` is enough. If they start to pile up,
our `wip:` descriptions give us something to search for:

```console
$ jj log -r 'description(glob:"wip:*")'
@  xyvuluwk steve@steveklabnik.com 2024-03-28 15:12:31 a9664b66
│  wip: greet people by name
~

○  wozwoxts steve@steveklabnik.com 2024-03-28 15:12:31 98048951
│  wip: notes
~
```

That argument to `-r` is a revset, and we'll
[learn about those](../branching-merging-and-conflicts/revsets.md) soon.
`jj show wozwoxts` will show us what's inside one of them.

## If you're used to the index and the stash

Between this chapter and the ones before it, we've covered the everyday uses of
`git`'s index and stash. Here's how they line up:

| With `git` | With `jj` |
|---|---|
| `git add <file> && git commit` | `jj commit <file>` |
| `git add -p && git commit` | `jj commit -i` |
| `git add <file> && git commit --amend` | `jj squash <file>` |
| `git add -p && git commit --amend` | `jj squash -i` |
| `git commit --fixup`, then an autosquash rebase | `jj squash --into <change>`, or `jj absorb` |
| `git stash` | `jj new @-` |
| `git stash -p` | `jj split -p` |
| `git stash list` | `jj log` |
| `git stash show -p` | `jj show <change>` |
| `git stash pop` | `jj squash --from <change>`, or `jj edit <change>` |
| `git stash drop` | `jj abandon <change>` |

We haven't used `jj commit` with a path or with `-i` before, but there's nothing
new to learn. It commits the part we choose, and the rest stays in `@`.

These aren't exact translations. The `git` commands move work between the
working copy, the index, the stash, and commits, while the `jj` ones only ever
move it between commits. That's why so few commands show up on the right, and
why they work just as well on a change from last week as on the one we're
editing.

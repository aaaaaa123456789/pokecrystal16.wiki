# Garbage collector

Since there are more valid 16-bit indexes than there are available 8-bit IDs, the latter will always be in short
supply. Without any way of releasing IDs that are no longer in use, the conversion table would hopelessly fill up and
become useless after some time.

The garbage collector, therefore, is the component that ensures that IDs are recycled when no longer in use. As shown
in the [macro functions page][macros], the garbage collector is part of the function that writes indexes to the
conversion table and allocates IDs; it is executed automatically by the ID allocation routine when there are no more
IDs available.

* [Definition and requirements](#definition-and-requirements)
* [Overview](#overview)

## Definition and requirements

The garbage collector must be defined right after the function that writes indexes to the conversion table. While it
is possible to simply write its code underneath that function's macro, declaring a symbol for the garbage collector
itself (that is, giving it a function name) is strongly recommended, like so:

```
_ConvertSomeIndexToID:
	___conversion_table_store wSomethingTable, SOMETHING_TABLE
	; fallthrough
SomethingTableGarbageCollection:
	; garbage collector goes here
```

The garbage collector function must preserve `de`; all other registers can be freely clobbered by the function. Also,
`rSVBK` must be set to the bank of the conversion table both on input and on output — in other words, the function
will be called with the current WRAMX bank set to the conversion table's bank, and it must preserve that value.

It is permissible to far call a garbage collector; this may be done to take advantage of an idle period (such as
before saving the game) in order to execute this relatively expensive operation. The calling convention for such
manual calls is the same as the one described in the previous paragraph: `rSVBK` must be set to the conversion table's
WRAMX bank, and the function will preserve that and `de` and clobber everything else.

**Garbage collection is expected to eventually succeed.** When the ID allocation routine calls the garbage collector,
it expects to find at least one free ID after the call completes. If there are no free IDs, it will simply call the
garbage collector again, as the free ID search loop won't find any free IDs. This loop will become endless unless and
until the garbage collector frees up at least one ID. (This implies that the conversion table must be large enough to
contain all IDs in use and a few extra.)

## Overview

(WIP)

[macros]: 16-bit-conversion-macro-functions

# Why a shared conformance suite

Why the Seneca cache plugins share one set of test cases, what the
`role:cache` protocol is and why its rules are what they are, how the
suite is built, and what it leaves out.

## Interchangeable caches

Seneca application code does not call a cache library. It sends
messages: `role:cache,cmd:get` with a key, and acts on the reply. Which
plugin answers is decided by pattern matching at run time, so the same
code runs against an in-memory cache during development, against Redis
or memcached in production, and against a stub in a unit test. That only
works if every cache plugin gives the same answers to the same messages.

A written protocol alone does not keep plugins aligned; each author
reads it differently, and plugins drift as they are maintained. A shared
test suite is the protocol in executable form. When a plugin passes
`basictest`, an application that works with one conforming plugin works
with another. When the protocol changes, the suite changes, and every
plugin's tests say what needs updating.

The suite is deliberately small. It contains the operations an
application can rely on from any cache: store, read, add if absent,
delete, count up and down, clear, and access to the native client for
anything beyond that.

## The role:cache protocol

Eight messages, all with `role:cache`:

| Message | Reply |
| ------- | ----- |
| `cmd:set {key, val}` | `{ key }` |
| `cmd:get {key}` | `{ value }` |
| `cmd:add {key, val}` | `{ key }`, or an error if the key exists |
| `cmd:delete {key}` | `{ key }` |
| `cmd:incr {key, val}` | `{ value }`, `{ value: false }` if the key is unknown |
| `cmd:decr {key, val}` | `{ value }` |
| `cmd:clear` | nothing |
| `get:native` | the native cache object or client |

The exact checks are in the [Messages reference](../reference/messages.md).

## Design choices

**Replies are objects.** `{ key }` and `{ value }` rather than the bare
key or value. Seneca rejects scalar replies by default
(`result_not_objarr`), and an object reply can grow (a `ttl`, a `found`
flag) without breaking callers. The 1.x suite accepted scalar replies;
the memcached plugin still has a `legacy.scalar_results` option from
that time.

**`add` refuses an existing key with an error.** This follows the
memcached `add` command, which the operation was modelled on. An error
rather than a flag in the reply because the caller's code path is
different: a failed `add` usually means another process got there first.

**`incr` on an unknown key is not an error.** It replies
`{ value: false }`. A counter that does not exist yet is an ordinary
state for a cache, where keys expire; the caller decides whether to
create it. Redis increments from zero and memcached fails; the protocol
chooses a reply that every backend can produce.

**`get` of a missing key replies with no value, not `false`.** `value`
is `null` or `undefined`, so that `false` remains a storable value. The
cases `delete3` and `clear` check this precisely; `delete0` and
`delete1` only require a falsy value, which is why a plugin can pass the
early cases and fail the later ones.

**Strict equality.** The checks use `node:assert/strict`, so a reply
must have the stored value with its type: the string `'1'`, the number
`2`, and the number `6` after an increment. A backend that stores
strings converts them back, as the Redis plugin does with JSON and the
memcached plugin with its numeric flag. Where the protocol accepts more
than one value, the case says so explicitly: a missing key may reply
`null` or `undefined` (`null == value`).

**Random keys.** Each run generates its own keys, so the cases can run
against a shared cache server and two runs do not interfere, except
through `cmd:clear`, which removes everything.

**`get:native` is part of the contract.** Plugin specific tests (peek,
keys, statistics, expiry) need the underlying client. Making it
available through a message keeps those tests inside Seneca's message
model.

## How the suite is built

`basictest(seneca, done)` is one function with a completion callback.
It creates no Seneca instance and does not close the one it is given:
the test that calls it controls the instance's configuration, the
plugin's options and when it closes. For the same reason the package has
no dependency on `seneca`; the version under test is whatever the
caller installed.

The function waits for `seneca.ready(callback)`, then runs fifteen named
cases in sequence with `async.series`. Each case sends one or more
messages with `seneca.act` and checks the replies with
`node:assert/strict`.
The first failure ends the run.

Three details make failures diagnosable:

* **Assertions run inside a `try`/`catch`.** A check runs inside a
  Seneca action callback. Seneca catches an exception thrown
  there, log it as an `act_callback` error, and do not call the callback
  again. An assertion that simply threw would never reach `done`; the
  test would wait for its timeout with only a log entry as a clue. The
  suite catches the `AssertionError` and passes it to `done`.
* **Every error names its case.** `err.cache_test_case` is
  `basictest/<case>`, and the message and the first line of the stack
  are prefixed with it. Test runners print the stack, so the case name
  is visible without inspecting the error.
* **`done` is called on a fresh tick** (`setImmediate`), outside Seneca's
  callback context, so an exception thrown by the test's own callback is
  not swallowed either.

## Seneca 4

Version 3 of the suite supports Seneca 4 only, and declares the peer
dependency `seneca` `^4.0.0`. The cases are the same as in version 2,
which still serves plugins on Seneca 3. The Seneca 4 behaviour that
matters to cache plugin authors:

| Topic | Seneca 4 | Effect on the suite |
| ----- | -------- | ------------------- |
| `ready` | callback or promise | The suite uses the callback form. |
| Error replies | the plugin's original error; Seneca 3 wrapped it, with the original in `err.orig` | The suite only requires that `cmd:add` on an existing key replies with an error. |
| Exceptions in callbacks | caught by Seneca, logged as `act_callback`, callback not called again | The reason for the `try`/`catch` and for calling `done` on a fresh tick. |
| Close hooks | `this.destroy(fn)` or a prior on `sys:seneca,cmd:close`; a `role:seneca,cmd:close` hook is deprecated | Plugins holding connections must release them on close, or the test process does not exit. |
| Error handler | `seneca.test(errhandler)` receives action errors | Do not pass the test's `done` to `seneca.test()`: the expected error would fail the test. |

The [Upgrade a cache plugin to Seneca 4](../how-to/upgrade-a-cache-plugin-to-seneca-4.md)
guide has the code for each point.

## What the suite does not cover

* Expiry and eviction: no case waits for a value to disappear.
* Value types beyond strings and numbers: objects, arrays, booleans and
  binary data are not stored or compared.
* Concurrency: messages are sent one at a time.
* Large values, many keys, or performance.
* Plugin specific messages: `peek`, `has`, `keys`, `stats`, micro
  caching and others are tested by each plugin.
* Transport: the cases run in process. The messages are plain objects,
  so the same cases pass through a transport if the instance is a
  client of a remote cache service.

A plugin's own tests cover these for its backend, usually through
`get:native`.

## History

* `seneca-cache-test` 1.0.0: the original suite, run from mocha and lab
  by the first cache plugins (Seneca 0.5 era), with `async` 2.
* `@seneca/cache-test` 2.0.0: renamed into the `@seneca` scope, `async`
  3.
* 2.1.0 (not published; its changes ship in 3.0.0): Seneca 4 prerelease
  support, failures reported through the callback with the case name,
  the repository's own tests on `node:test` against an in-memory
  fixture, and this documentation.
* 3.0.0: Seneca 4 only, with the peer dependency `seneca` `^4.0.0`, and
  Node.js 24 or later. See [CHANGES.md](../../CHANGES.md).

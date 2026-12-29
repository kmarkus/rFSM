<div align="center">

<img src="doc/rFSM_logo.jpg" alt="rFSM" width="460">

# Statecharts for Lua

[![pipeline status](https://gitlab.com/kmarkus/rFSM/badges/master/pipeline.svg)](https://gitlab.com/kmarkus/rFSM/-/pipelines)

**[Install](#installing) · [Quickstart](#quickstart) · [Models](#specifying-rfsm-models) · [Running](#executing-rfsm-models) · [Extensions](#extensions) · [Tools](#tools) · [Examples](#examples) · [API](#api) · [FAQ](#faq) · [ChangeLog](#changelog)**

</div>

rFSM is a small *Statechart* implementation in pure Lua. It is mainly
designed for the *Coordination* of complex systems such as robots, but
is not limited to that:

- **hierarchical** (composite) states and **completion events**
- **composable**: state machines are states and can be reused in larger
  state machines
- **extensible**: plugins add time events, event memory, sequential AND
  states and more
- **portable**: runs on Lua 5.1 to 5.5 and LuaJIT, easy to embed
- **real-time safe** operation possible using lua-tlsf/rtp
  <sup>[1]</sup>
- **command-line** tools: `rfsm-sim`, `rfsm2json` and `rfsm2plantuml`

<details>
<summary>Table of contents</summary>

<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
- [Installing](#installing)
- [Quickstart](#quickstart)
- [Specifying rFSM models](#specifying-rfsm-models)
    - [States (`rfsm.state`)](#states-rfsmstate)
        - [The doo function](#the-doo-function)
        - [Configuring a State Machine](#configuring-a-state-machine)
    - [Transitions (`rfsm.transition`)](#transitions-rfsmtransition)
    - [Handling errors (`e_fsm_error`)](#handling-errors-e_fsm_error)
    - [Connector (`rfsm.connector`)](#connector-rfsmconnector)
- [Executing rFSM models](#executing-rfsm-models)
- [Extensions](#extensions)
    - [`rfsm.timeevent`](#rfsmtimeevent)
    - [`rfsm.emem`: event memory extension](#rfsmemem-event-memory-extension)
    - [`rfsm.await`: trigger transition only after receiving multiple events](#rfsmawait-trigger-transition-only-after-receiving-multiple-events)
    - [`rfsm.pp`: configurable and colorized debug output](#rfsmpp-configurable-and-colorized-debug-output)
    - [`rfsm.checkevents`: check for unknown events](#rfsmcheckevents-check-for-unknown-events)
    - [Writing your own extension](#writing-your-own-extension)
- [Tools](#tools)
    - [`rfsm-sim` tool: simple rfsm simulator](#rfsm-sim-tool-simple-rfsm-simulator)
    - [`rfsm2json`: convert a model to JSON](#rfsm2json-convert-a-model-to-json)
    - [`rfsm2plantuml`: PlantUML state diagram export](#rfsm2plantuml-plantuml-state-diagram-export)
- [Examples](#examples)
    - [A more complete example](#a-more-complete-example)
    - [How to compose state machines](#how-to-compose-state-machines)
    - [Using rfsm with Orocos RTT](#using-rfsm-with-orocos-rtt)
- [API](#api)
    - [State specification](#state-specification)
    - [Operational functions](#operational-functions)
    - [Hooks](#hooks)
- [Tests](#tests)
- [License](#license)
- [FAQ](#faq)
    - [How to use a reserved Lua keyword as a state name](#how-to-use-a-reserved-lua-keyword-as-a-state-name)
    - [My `entry` function is executed when the model is loaded](#my-entry-function-is-executed-when-the-model-is-loaded)
    - [Sending `e_done` from the outside has no effect](#sending-e_done-from-the-outside-has-no-effect)
    - [My FSM is using up 100% CPU](#my-fsm-is-using-up-100-cpu)
    - [My FSM is doing nothing and guards are not executed](#my-fsm-is-doing-nothing-and-guards-are-not-executed)
- [ChangeLog](#changelog)
- [Footnotes](#footnotes)
- [Acknowledgement](#acknowledgement)

<!-- markdown-toc end -->

</details>

## Installing

```sh
$ sudo make install
```

This installs rFSM for Lua 5.1, 5.2, 5.3, 5.4 and 5.5. Alternatively,
add the `src/` directory of this repo to your Lua module path:

```sh
$ export LUA_PATH="/path/to/rFSM/src/?.lua;/path/to/rFSM/src/?/init.lua;$LUA_PATH"
```

The only *runtime* dependency is the (pure Lua)
[`uutils`](https://github.com/kmarkus/uutils) module (which itself has
no dependencies). The colorized pretty-printer
([`rfsm.pp`](#rfsmpp-configurable-and-colorized-debug-output))
additionally uses `ansicolors`, which is part of `uutils`.

## Quickstart

A state machine that prints hello and world:

```Lua
return rfsm.state {
   hello = rfsm.state { exit=function() print("hello") end },
   world = rfsm.state { entry=function() print("world") end },

   rfsm.transition { src='initial', tgt='hello' },
   rfsm.transition { src='hello', tgt='world', events={ 'e_done' } },
   rfsm.transition { src='world', tgt='hello', events={ 'e_restart' } },
}
```

![uml diagram of the hello world example](doc/img/example1.png)

The first line defines a new toplevel composite state and returns
it. The root state of an rFSM state machine is always a state
itself. This permits it to be composed as a substate in a different
state machine. The `return` statement facilitates reading rfsm model
files by tools or other state machines.

The second and third line define two leaf states that are part of the
toplevel **composite state**. `hello` defines an `exit` function and
`world` an `entry` function which are called when the state is
exited/entered, respectively.

The next three lines define transition between these states. The first
is from the `initial` connector to the `hello` state. This transition
will be taken the first time the composite state is entered. The
`initial` connector, as an exception, need not be defined and will be
created automatically when referenced from a transition.

The next transition is from `hello` to `world` and is triggered by the
`e_done` event. This event is raised internally when a state
completes, which is either the case when the state's `doo` function
(see below) finishes or immediately, if there is no `doo`, as is the
case here. The third transition is triggered by the `e_restart` event.

Next we execute this statemachine in the rfsm-simulator:

```sh
$ tools/rfsm-sim examples/hello_world.lua
Lua 5.1.4  Copyright (C) 1994-2008 Lua.org, PUC-Rio
rFSM simulator v0.1, type 'help()' to list available commands
INFO: created undeclared connector root.initial
> step()
hello
active: root.hello(done)
queue:  e_done@root.hello
```

We execute `step()` to advance the state machine once. As this is the
first step, the fsm is entered via the `initial` connector to the
`hello` state. After that the state `hello` is active and `done`
(because no `doo` function is defined). Consequently, an `e_done`
completion event has been generated and placed in the queue. So the
next step:

```sh
> step()
world
active: root.world(done)
queue:  e_done@root.world
```

... causes a transition to `world`. As the `world` state completion
event does not trigger any transitions, running `step()` again does
not have any effect:

```sh
> step()
active: root.world(done)
queue:
```

But we can manually send in the `e_restart` event and call `step()`,
which takes us back to `hello`:

```sh
> se("e_restart")
> step()
hello
active: root.hello(done)
queue:  e_done@root.hello
```

## Specifying rFSM models

rFSM state machines are constructed using three model elements:
**states**, **connectors** and **transitions**.

(all functions are part of the `rfsm` module, thus need to be called in
Lua with the `rfsm` prefix, e.g. `rfsm.state{}`)

### States (`rfsm.state`)

States are used to model discrete states of the system and can be
either **composite** or **leaf** states. A *composite* state contains
other states, while a *leaf* state does not. States can define `entry`
and `exit` functions

```Lua
entry(fsm, state, 'entry')
exit(fsm, state, 'exit')
```

that are called when the state is entered or exited respectively. The
arguments passed in are the toplevel statechart, the current state and
the string 'entry' resp. 'exit'. Normally you don't need these
arguments and should not change them either. (The rationale behind the
second and third argument is to permit one function to handle entry
and exit of multiple states and hence needs to identify these).

#### The doo function

Leaf states may additionally define a do function (it is called `doo`
in rFSM to avoid clashes with the identically named Lua keyword).

```Lua
bool doo(fsm, state, 'doo')
```

The doo function is used to perform actions *while* a leaf state is
active. To that end it can be used such that it is repeatedly called
until either the function completes or an event triggers a transition
to a different state.

Implementationwise, this function is treated as a Lua *coroutine*. This
enables the following two use-cases:

1. `doo` is a regular function: `doo` is executed once and a
   completion event `e_done` is raised afterwards (if no `doo`
   function is defined this event is raised immediately after
   execution of the `entry` function).

2. Long running `doo` with voluntary preemption: while possible, it is
   not recommended to define a `doo` function that runs for a longer
   time, because this would prevent incoming events to trigger
   transitions. Therefore, the `rfsm.yield()` call can be inserted at
   appropriate points into a long running `doo` to explicitly return
   control to the rfsm engine, that then checks for new events and
   potentially executes transitions.

(*Note:* `rfsm.yield` is currently only an alias to `coroutine.yield`)

The following example illustrates the second use case:

```Lua
doo = function(fsm)
   while true do
      if min_distance() < 0.1 then
         rfsm.send_events(fsm, "e_close_obj")
      end
      rfsm.yield()
   end
end
```

This `doo` will check a certain condition repeatedly and raise the
`e_close_obj` event if it is true. Each cycle the control is returned
to the rFSM core by calling `rfsm.yield()`.

`rfsm.yield(idle_flag)` accepts a Boolean argument (called the "idle
flag") that influences how `doo` is called by the rFSM core: if `true`
it will cause the rFSM core to go idle, provided there are no other
events. If `false` (the default <sup>[2]</sup> if no
arguments are given) and there are no other events, `doo` will be
called in a tight loop. It depends on each application which
`idle_flag` is appropriate. In general the idle\_flag should always be
true unless the intention is that the `doo` function is executed as
fast as possible (potentially consuming a lot of CPU!).

#### Configuring a State Machine

The root composite state honors some extra fields to refine the global
FSM behavior.

**Configuring error, warning, informational and debug output.** The
`err`, `warn`, `info` and `dbg` fields can be used to fine tune how
these messages are output. The value of these fields can be either
`true` or `false` or set to a function that accepts a variable list of
arguments. The default is to write errors and warnings to *stderr* and
info to *stdout*. Debug messages are turned off by default. Nicer and
configurable pretty printing of debug output is provided by the
[`rfsm.pp`](#rfsmpp-configurable-and-colorized-debug-output) module
(described below).

> **Note:** the names `err`, `warn`, `info`, `dbg` and `getevents` are
> reserved for these toplevel hooks, do not use them as state or
> connector names.

**The** `getevents` **hook.** The `getevents` hook is called by the
rFSM core whenever it needs to check for new events. This function is
the central mechanism to integrate rFSM into existing systems. The
expected behavior is to return a Lua table of events (array part
only). These events are then used to check for enabled transitions.

### Transitions (`rfsm.transition`)

Transitions define how a state machine changes state upon receiving
events:

Example:

```Lua
rfsm.transition {
   src='stateX', tgt='stateY', events = {"e1", "e2"},
   guard=function()
      if getVal() > 0.3 then
         return false
      end
      return true
   end,
   effect=function (fsm, tr, 'effect', events) do_this() end
}
```

The above defines a transition between stateX and stateY which is
triggered by the events `e1` *or* `e2` (i.e. event lists have **OR**
semantics: *any* of the listed events enables the transition). To
trigger only after *several* events have been received, possibly across
different steps, use the [`rfsm.await`](#rfsmawait-trigger-transition-only-after-receiving-multiple-events)
extension.

The `guard` condition (optional) will prevent the transition from being
executed if it returns `false`. The `effect` function (optional) is
executed *while* the transition is taken (after exiting the source and
before entering the target). It receives the toplevel `fsm`, the
transition `tr`, the string `'effect'` and the table of `events` that
enabled the transition. If no events are specified at all, the
transition is enabled by **any** event.

As a shorthand, a single event may be given as a bare string instead of
a one-element table:

```Lua
rfsm.trans{ src='a', tgt='b', events='e_go' }   -- same as events={'e_go'}
```

An event entry may also be a **predicate function**. It is called with
each received event and enables the transition if it returns a truthy
value. This is useful for *wildcard* matching:

```Lua
-- trigger on any event whose name starts with 'e_err'
rfsm.trans{ src='a', tgt='error',
            events={ function(e) return type(e)=='string' and e:match('^e_err') end } }
```

Three ways of specifying the `src` and `target` states are
supported: *local*, *relative* or *absolute*. In the above example
`stateX` and `stateY` are referenced locally and must therefore be
defined within the same composite state as the transition.

Relative references specify states that are more deeply nested
(relative to the position of the transition). Such references
starts with a leading dot. For example:

```Lua
return rfsm.state{
   operational=rfsm.state{
      motors_on = rfsm.state{
         moving = rfsm.state{},
         stopped = rfsm.state{},
         rfsm.trans{src='initial', tgt='stopped'},
      },
      rfsm.trans{src='initial', tgt='motors_on'},
   },
   off=rfsm.state{},
   rfsm.trans{src='initial', tgt=".operational.motors_on.moving" },
   rfsm.trans{src=".operational.motors_on.stopped", tgt='off', events={'e_off'} }
}
```

The first transition is defined between the (locally referenced)
`initial` connector to the relatively referenced `moving` state. This
permits to *refine* the default behavior of the operational state,
namely entering `motors_on.stopped` (due to the initial connectors),
to instead enter the `motors_on.moving` state.

The second transition defines a transition from the relatively
referenced `operational.motors_on.stopped` to `off`. Here the
intention is to constrain the states from which one can reach the
`off` state: turning the device off is only permitted if it is not
moving.

A single dot refers to the composite state that contains the
transition:

```Lua
a = rfsm.state{
   x = rfsm.state{},
   y = rfsm.state{},
   rfsm.trans{ src='initial', tgt='x' },
   rfsm.trans{ src='.', tgt='.y', events={ 'e_y' } },
   rfsm.trans{ src='y', tgt='.', events={ 'e_restart' } },
}
```

With `src='.'` the transition can be taken from any substate, and `a` is
exited and entered again. With `tgt='.'` it leads to the `initial`
connector of `a`, without leaving `a`. `src='.'` is not supported at the
toplevel (root) state.

At last, *absolute* references begin with `root.`. Using absolute syntax
is **strongly discouraged** for anything other than testing, as it breaks
*compositionality*: if a state machine is used within a larger state
machine the absolute reference is broken.

Furthermore, transitions support so called **priority
numbers**. Priority numbers serve to resolve conflicts within one
hierarchical level. In case two transitions are enabled by a set of
events, the transition with the higher priority number will be
executed. Priority numbers are defined with the `pn` keyword on
transitions, as shown below. Transitions without priority numbers are
assumed to have priority 0.

```Lua
rfsm.trans{ src='following', tgt='hitting', pn=10, events={ 't6' } },
```

If possible, statecharts should be designed not to depend on priority
numbers and introduce these rather as an optimization.

### Handling errors (`e_fsm_error`)

If an `entry`, `doo`, `exit` or `effect` function fails, the error is
printed and the event `e_fsm_error` is raised. A single transition on a
composite state handles the errors of all states inside it:

```Lua
rfsm.trans{ src='operational', tgt='error', events={ 'e_fsm_error' } }
```

- The fsm continues as if the function had returned, and the event is
  processed in the next step. After a failed `doo` no `e_done` is raised.
- A failing `guard` only disables its transition, no event is raised.
- Transitions without `events` are also enabled by `e_fsm_error`.
- Avoid handling the event with a transition whose own `exit`, `effect`
  or `entry` always fails and that leads back to the same state: it would
  raise the event again and `rfsm.run` would not return.

### Connector (`rfsm.connector`)

Connectors permit to define so called **compound transitions** by
chaining multiple transition segments together. Connectors are similar
to the *UML junction* element. Compound transitions are *statically
evaluated*, meaning that the compound transition is only executed if
each subtransition is enabled (events match and guards are true).

Also see the examples [`connector_simple.lua`](examples/connector_simple.lua) and
[`connector_split.lua`](examples/connector_split.lua). The latter uses a
connector (rendered as a *choice* diamond) to dispatch to different
error states based on the received event:

![connector_split diagram](doc/img/examples/connector_split.png)

Connectors are useful for defining interfaces (entry and exit points)
that hide internals of a composite state. The following example
defines a error handling state:

```Lua
return rfsm.state {
   software_err = rfsm.state{},
   hardware_err = rfsm.state{},

   initial = rfsm.conn{},
   recovered = rfsm.conn{},
   failed = rfsm.conn{},

   rfsm.trans{src='initial', tgt='software_err', events={'e_sw_err'}},
   rfsm.trans{src='initial', tgt='hardware_err', events={'e_hw_err'}},

   rfsm.trans{src='software_err', tgt='recovered', events={'e_recovered'}},
   rfsm.trans{src='hardware_err', tgt='recovered', events={'e_recovered'}},
   rfsm.trans{src='software_err', tgt='failed', events={'e_failed'}},
   rfsm.trans{src='hardware_err', tgt='failed', events={'e_failed'}},
}
```

Transitions 1 and 2 dispatch to different error handling states based
on the events received. Transitions 3, 4, 5 and 6 connect the states
to different exit connectors based on the events they generate.

*Note*: defining cycles is possible, but dangerous, unsupported and
discouraged. It may make the yogurt in your fridge grow fine grey
beards.

## Executing rFSM models

Before running, a state machine must be **initialized**. This serves to
*validate* the fsm model and *transform* the fsm to be suitable for
execution. Initialization is done using the `rfsm.init(fsm)` function,
that takes a (string) rfsm description as input and returns an
initialized fsm. To load an rfsm from a file and initialize it, the
`rfsm.load(filename)` function can be used:

```Lua
fsm = rfsm.init(rfsm.load("fsm.lua"))
```

If the return value from `rfsm.init` is not `false`, *initialization*
succeeded and the returned fsm can be run.

The function `rfsm.step(fsm, n)` will attempt to step the given fsm
for a maximum of `n` times. A *step* can be either the execution of a
transition *or* a single execution of the `doo` program. `step` will
return either when the state machine is *idle* *or* the given number
of steps has been reached. The boolean return value indicates whether
the fsm is idle (`true`) or the maximum amount of requested steps was
reached (`false`).

For each step the rfsm engine will invoke the `getevents` hook to
retrieve new events and then reason about what to do (which
transitions to execute or `doo`'s to run). After that these events are
discarded. If this seems inconvenient, checkout the event memory
extension.

When omitted, the number of steps argument `n` to `rfsm.step` defaults
to **1**.

`rfsm.run(fsm)` calls `step` as long as the given fsm is not idle. Not
idle means: there are either events in the queue or there is an active
`doo` function that is *not* idle.

To directly send events to the fsm the function `rfsm.send_events(fsm,
e1, e2, ...)` can be used. The first argument is the fsm to which all
subsequent event arguments are sent to.

## Extensions

Extensions are Lua modules that are `require`d alongside your model to
add new *event syntax*, *transition conditions*, or *debug hooks* to
the rFSM engine. They integrate via the `rfsm.preproc` plugin mechanism
and have no effect unless explicitly loaded.

### `rfsm.timeevent`

This module extends the rFSM engine with time events. Time events are
automatically raised *after* the specified time after entering a state
has elapsed. To enable time events, it suffices to load the
`rfsm.timeevent` module. Both **relative** (`e_after`) and **absolute**
(`e_at`) timeevents are supported. These can be specified on transitions
using the `e_after(duration)` / `e_at(abstime)` syntax, as shown in the
following example:

```Lua
local timeevent = require("rfsm.timeevent")
rfsm.trans{ src='A', tgt='B', events={ timeevent.e_after(0.1) } },
```

The timeevent will be raised 100ms after state `A` was entered.

Alternatively, instead of a numeric timeout, a function to retrieve
the timeout can be passed:

``` Lua
rfsm.trans{ src='A', tgt='B', events={ timeevent.e_after(function() return 3 end) } 
```

Optionally, an arbitrary `id` can be passed to the `e_after`
function. This will be used as a unique id in the raised event name
*and* also passed to the `gettimeout` function. This is useful for
using a single gettimeout function to retrieve different timeouts from
a table.

``` Lua
local timeouts = {
	TIMEOUT1 = 3,
	TIMEOUT2 = 10,
}
local function gettimeout(id) return timeouts[id] end
...
rfsm.trans{ src='A', tgt='B', events={ timeevent.e_after(gettimeout, 'TIMEOUT1') },
rfsm.trans{ src='B', tgt='A', events={ timeevent.e_after(gettimeout, 'TIMEOUT2') },
```

`e_at(abstime)` works the same way but fires once the clock reaches the
given **absolute** time (in seconds, in the same epoch as the configured
`gettime` hook) rather than relative to state entry. Like `e_after`, it
also accepts a function and an optional `id`.

The only requirement to use `rfsm.timeevent` is that a `gettime`
function is configured using the `rfsm.timeevent.set_gettime_hook(f)`
function. `f` is expected to return the current time as a **single
value in nanoseconds**.

Examples can be found in
[`examples/timeevent.lua`](examples/timeevent.lua).

**Warning:** these timeevents only work while the rfsm engine is
running and can not magically wake up an idle fsm. Therefore this type
of timeevents typically only makes sense for fsm that are "stepped" at
a fixed frequency or that never go idle.

> **Note**: the old `"e_after(1.5)"` string syntax is still supported,
> but deprecated.

### `rfsm.emem`: event memory extension

This extension adds *memory* of events that occurred to an rFSM
statechart. This is done maintaining a table `emem` for every
state. The keys in this table are event names and the values the
number of times that event occurred while the respective state was
active. The `emem` table is cleared when a state is exited by setting
all values to 0.

This extension is useful for defining transitions that are taken only
after certain events have occurred, but that do not necessarily occur
within one step. Because the rFSM engine drops events after each steps
this information would otherwise be lost.

To enable event memory, all you need to do is load the `rfsm.emem`
module. Checkout the `examples/emem_test.lua` for more details.

### `rfsm.await`: trigger transition only after receiving multiple events

In a nutshell, this plugin permits to trigger transitions only after
multiple events have been received. These events can be received in
different steps.

This is basically a specialized version of the emem plugin. This one
should be preferred if no counting is required, since it is
computationally much less expensive.

**Behavior:** When loaded, the plugin scans for events with the syntax
`await(event1, event2)`. This statement is transformed as follows:

- a guard condition is generated and added to possibly existing guard
  conditions. It will only enable the transition if the both events
  have been received while the source state is active.

- a second hook is installed in the exit function of the source state
  to reset the event counting. So when the source state is exited
  (either via or not via the await transition) and reentered again,
  the counting start from the beginning. It would be trivial to
  provide a variant of await that resets the counts only if the await
  transition is taken, however it is not clear right now if that would
  be useful at all.

For more information checkout the `await.lua` example.

### `rfsm.pp`: configurable and colorized debug output

The `pp.gen_dbgcolor` function generates a configurable and colorful
`dbg` hook.

Usage:

```Lua
pp.gen_dbgcolor(name, dbgids, defshow)
```

- `name` is the (optional) string name to print prefixing the debug
  output
- `dbgids` is a table that enables or disables certain dbg ids by
  setting them to true or false. Known debug ids are: `STATE_ENTER`,
  `STATE_EXIT`, `EFFECT`, `DOO`, `EXEC_PATH`, `ERROR`, `HIBERNATING`,
  `RAISED`, `TIMEEVENT`
- `defshow` (bool) defines whether debug id's not mentioned in the
  dbgids table are shown or not.

Example:

```Lua
local pp = require("rfsm.pp")
local fsm = rfsm.init(...)
fsm.dbg = pp.gen_dbgcolor("fsm1", { STATE_ENTER=true, STATE_EXIT=true}, false)
```

Will show only `STATE_ENTER` and `STATE_EXIT` debug messages.

### `rfsm.checkevents`: check for unknown events

This debugging helper plugin will at load-time construct a list of all
events used in the FSM. If at runtime an event is received which is
not known in the known list, a warning message will be printed.

To use, just require the module before creating your fsm. Important:
load it *after* other plugins that transform events (such as
timeevents), so that it picks up the transformed events.

### Writing your own extension

An extension is a function added to the `rfsm.preproc` list. This one
counts how often each leaf state is entered:

```Lua
local rfsm = require("rfsm")
local utils = require("utils")

local function count_entries(fsm)
   fsm._entries = {}
   rfsm.mapfsm(function (s)
      local function count()
         fsm._entries[s._fqn] = (fsm._entries[s._fqn] or 0) + 1
      end
      s.entry = utils.advise('before', s.entry, count)
   end, fsm, rfsm.is_leaf)
end

rfsm.preproc[#rfsm.preproc+1] = count_entries
```

After running an fsm that was initialized with this extension loaded,
`fsm._entries` contains e.g. `{ ['root.on']=2, ['root.off']=1 }`.

- `rfsm.init` calls each `preproc` function with the root `fsm`, in the
  order in which they were added. This applies to **every** fsm
  initialized afterwards.
- At this point the `src` and `tgt` of transitions are references to the
  states and connectors, `events` is always a table (or `nil`) and
  `e_done` is expanded to `e_done@fqn`. `events` can still be modified.
- Prefix fields that you add to the fsm or its states with `_`. Such
  fields are ignored when the model is traversed.
- Use `utils.advise('before'|'after', oldfun, newfun)` to extend an
  `entry` or `exit` function without losing the existing one.
- To run code in each step, use `pre_step_hook_add` or
  `post_step_hook_add` (see [Hooks](#hooks)). By default a new hook runs
  *after* the existing ones, use `where='before'` to run it first.
- `rfsm.mapfsm(func, fsm, pred)` calls `func(obj, parent, name)` for all
  elements for which `pred` is true, e.g. `rfsm.is_state`,
  `rfsm.is_leaf`, `rfsm.is_conn` or `rfsm.is_trans`.

[`src/rfsm/checkevents.lua`](src/rfsm/checkevents.lua) is a small
complete extension.

## Tools

Command-line programs for working with rFSM models from the outside.

### `rfsm-sim` tool: simple rfsm simulator

A small command line simulator for running a fsm *interactively*. It
drops into an interactive Lua prompt; type `help()` to list the
available commands (`step`, `se`, `run`, `pp`, ...).

```sh
$ tools/rfsm-sim examples/hello_world.lua
```

### `rfsm2json`: convert a model to JSON

Converts an rFSM model to JSON format. Based on the `rfsm.rfsm2json`
module; requires `lua-json`.

```sh
$ tools/rfsm2json examples/hello_world.lua
```

### `rfsm2plantuml`: PlantUML state diagram export

Renders rFSM models as [PlantUML](https://plantuml.com) state diagrams.
It writes a `.puml` file next to each input model:

```sh
$ tools/rfsm2plantuml examples/composite_nested.lua
```

The output can be rendered with the `plantuml` command line tool or any
PlantUML server. The underlying `rfsm.plantuml` Lua module can also be
used directly from code, it is pure Lua with no external dependencies:

```Lua
local plantuml = require("rfsm.plantuml")
local fsm = rfsm.init(rfsm.load("mymodel.lua"))
print(plantuml.encode(fsm, "my model"))   -- return diagram as a string
plantuml.save(fsm, "mymodel.puml")         -- ... or write it to a file
```

## Examples

The [`examples/`](examples) directory contains many small models. A
gallery of rendered state diagrams is available in
[`doc/img/examples/`](doc/img/examples/README.md).

### A more complete example

The graphical model:

![img](doc/img/example2.png)

and the corresponding textual representation:

```Lua
-- any rFSM is always contained in a state
return rfsm.state {
   dbg = true, -- enable debugging

   on = rfsm.state {
      entry = function () print("disabling brakes") end,
      exit = function () print("enabling brakes") end,

      moving = rfsm.state {
         entry=function () print("starting to move") end,
         exit=function () print("stopping") end,
      },

      waiting = rfsm.state {},

      -- define some transitions
      rfsm.trans{ src='initial', tgt='waiting' },
      rfsm.trans{ src='waiting', tgt='moving', events={ 'e_start' } },
      rfsm.trans{ src='moving', tgt='waiting', events={ 'e_stop' } },
   },

   error = rfsm.state {
      doo = function (fsm)
         print ("Error detected - trying to fix")
         rfsm.yield()
         math.randomseed( os.time() )
         rfsm.yield()
         if math.random(0,100) < 40 then
            print("unable to fix, raising e_fatal_error")
            rfsm.send_events(fsm, "e_fatal_error")
         else
            print("repair succeeded!")
            rfsm.send_events(fsm, "e_error_fixed")
         end
      end,
   },

   fatal_error = rfsm.state {},

   rfsm.trans{ src='initial', tgt='on',
               effect=function() print("initializing system") end },
   rfsm.trans{ src='on', tgt='error', events={ 'e_error' } },
   rfsm.trans{ src='error', tgt='on', events={ 'e_error_fixed' } },
   rfsm.trans{ src='error', tgt='fatal_error', events={ 'e_fatal_error' } },
   rfsm.trans{ src='fatal_error', tgt='initial', events={ 'e_reset' } },
}
```

### How to compose state machines

This is easy! Let's assume the state machine is is a file "subfsm.lua"
and uses the strongly recommended `return rfsm.state ...` syntax, it
can be included as follows:

```Lua
return rfsm.state {

   name_of_state = rfsm.load("subfsm.lua"),

   otherstateX = rfsm.state{},
   ...
}
```

Make sure not to forget the ',' after the `rfsm.load()` statement!

### Using rfsm with Orocos RTT

The [LuaCookbook](http://www.orocos.org/wiki/orocos/toolchain/LuaCookbook) page describes how to do this.

## API

### State specification

Functions to define rFSM:

|  Function      | Short aliases          | Description         |
|----------------|------------------------|---------------------|
| `state{}`      | `sista{}`, `csta{}`    | create a state      |
| `connector{}`  | `conn{}`               | create a connector  |
| `transition{}` | `trans{}`              | create a transition |

(`sista` and `csta` are historical aliases for *simple* and *composite*
state; both are identical to `state`: whether a state is composite or
a leaf is derived from whether it contains substates.)

### Operational functions

|  Function                       |  Description                                         |
|---------------------------------|------------------------------------------------------|
| `fsm rfsm.init(fsmmodel)`       | create an initialized rfsm instance from model       |
| `fsm rfsm.load(file)`           | load an (uninitialized) model from a file            |
| `fsm rfsm.load_str(str[,name])` | load an (uninitialized) model from a string          |
| `idle rfsm.step(fsm, n)`        | attempt to transition FSM n times. Default: once     |
| `rfsm.run(fsm)`                 | run FSM until it goes idle                           |
| `rfsm.send_events(fsm, ...)`    | send one or more events to internal rfsm event queue |
| `rfsm.reset(fsm)`               | reset to the inactive state (re-enters on next step) |
| `fqn rfsm.get_actleaf_fqn(fsm)` | fqn of the active leaf state (or `nil`)              |
| `tab rfsm.get_active_conf(fsm)` | list of active state fqns from root down to the leaf |

### Hooks

The following hook functions can be defined for a toplevel
composite state and allow to refine various behavior of the state
machine.

| *Function*          | *Description*                                                                      |
|---------------------|------------------------------------------------------------------------------------|
| `dbg`               | called to output debug information. Set to false to disable. Default: false.       |
| `info`              | called to output informational messages. Set to false to disable. Default: stdout. |
| `warn`              | called to output warnings. Set to false to disable. Default stderr.                |
| `err`               | called to output errors. Set to false to disable. Default stderr.                  |
| `table getevents()` | function which returns a table of new events which have occurred.                  |

Lower level functions (not for normal use):

Use these to manage step hooks. Setting `pre_step_hook` and
`post_step_hook` directly is not permitted anymore:

| *Function*                             | *Description*                                                     |
|----------------------------------------|-------------------------------------------------------------------|
| `pre_step_hook_add(fsm, hook, where)`  | install function hook to be called _before_ each rfsm step of fsm |
| `post_step_hook_add(fsm, hook, where)` | install function hook to be called _after_ each rfsm step of fsm  |
| `pre_step_hook_rm(fsm, hook)`          | remove a previously added pre step hook (returns true if removed) |
| `post_step_hook_rm(fsm, hook)`         | remove a previously added post step hook (returns true if removed)|

`idle_hook(fsm)`: if defined, called *instead* of returning from
step/run functions. Used only for debugging purposes.

## Tests

```sh
$ make test
```

or run them directly with a specific Lua version:

```sh
$ cd tests && lua5.4 run.lua
```

The tests require [`luaunit`](https://github.com/bluebird75/luaunit)
(Debian package `lua-unit`). See [`tests/README.md`](tests/README.md)
for more.

## License

BSD 3-Clause, see [COPYING](COPYING).

## FAQ

### How to use a reserved Lua keyword as a state name

```Lua
['end'] = rfsm.state{...}
```

### My `entry` function is executed when the model is loaded

It is a common mistake to execute externally defined functions instead
of adding references to them:

```Lua
stateX = rfsm.state{ entry = my_func() }   -- wrong: calls my_func
stateX = rfsm.state{ entry = my_func }     -- correct
```

The first line is only valid if `my_func()` returns a function.

### Sending `e_done` from the outside has no effect

`e_done` is a shortcut for the completion event **of the source state**
of the transition which it is defined on. During initialization it is
transformed to `e_done@fqn` (e.g. `e_done@root.stateA.stateB`). If you
send in the expanded completion event it will work.

A completion event only makes sense in the context of a state which
completed. Making this state explicit in the event avoids accidentally
triggering a transition labeled with a higher priority completion event
that has nothing to do with the current one.

The same holds true for `rfsm.timeevent` based timeevents.

### My FSM is using up 100% CPU

Most likely you have defined a long running `doo` function that does not
call `rfsm.yield` with a `true` argument (the idle flag). Therefore the
rFSM engine calls the `doo` function in a tight loop.

### My FSM is doing nothing and guards are not executed

rFSM will only attempt to transition if there is at least one event in
the queue, also if you call `step` or `run` periodically. If you only
want to transition based on guards, raise a dummy event (e.g. `e_any`).

## ChangeLog

- `timeevents`: the `gettime` hook must return the time in nanoseconds.
- transition `effect` functions now receive the triggering `events`
  table as their fourth argument: `effect(fsm, tr, 'effect', events)`.
- the Lua modules now live under `src/rfsm/`; the `require` names are
  unchanged (`rfsm`, `rfsm.pp`, `rfsm.timeevent`, ...).
- `rfsm.init` now fails if the `src` or `tgt` of a transition is not a
  state or connector (e.g. a plain table instead of `rfsm.state{}`).
- `rfsm.init` now fails if `e_done` is used on a transition leaving a
  connector. It never triggered, use it on the transition leaving the
  state.
- the event `e_fsm_error` is raised if an `entry`, `doo`, `exit` or
  `effect` function fails, see
  [Handling errors](#handling-errors-e_fsm_error).

**New, backwards-compatible additions:**

- **String / predicate events**: `events` may be given as a bare string
  (`events='e_foo'`) or contain *predicate functions* for *wildcard*
  matching, see [Transitions](#transitions-rfsmtransition).
- **Absolute time events**: `rfsm.timeevent.e_at(abstime)` fires once the
  clock reaches `abstime`, see [`rfsm.timeevent`](#rfsmtimeevent).
- **`rfsm.load_str(str)`**: build a model from a string instead of a file,
  e.g. `rfsm.init(rfsm.load_str("return rfsm.state{}"))`, see
  [Operational functions](#operational-functions).
- **`rfsm.get_active_conf(fsm)`**: return the active state configuration
  as a list of fqns, see [Operational functions](#operational-functions).
- **`rfsm.pre_step_hook_rm` / `rfsm.post_step_hook_rm`**: remove a
  previously installed step hook, see [Hooks](#hooks).
- **`rfsm.plantuml`**: a pure-Lua *PlantUML* state-diagram exporter, see
  [`rfsm.plantuml`](#rfsm2plantuml-plantuml-state-diagram-export).

## Footnotes

> [1] See
> [this](https://lwn.net/images/conf/rtlws-2011/paper.05.html) Real-time
> Linux Workshop paper, [lua-tlsf](https://github.com/kmarkus/lua-tlsf)
> and the
> [minimal Lua real-time POSIX bindings](https://github.com/kmarkus/rtp).

> [2] The reason for this choice of default is that it fails more
> obviously (100% CPU load) than the opposite (doo function not executed
> properly).

## Acknowledgement

- Funding

  The research leading to these results has received funding from
  the European Community's Seventh Framework Programme
  (FP7/2007-2013) under grant agreement no. FP7-ICT-231940-BRICS
  (Best Practice in Robotics)

- Scientific background

  This work borrows many ideas from the Statecharts by David Harel
  and some from UML 2.1 State Machines. The following publications
  are the most relevant

  David Harel and Amnon Naamad. 1996. The STATEMATE semantics of
  statecharts. ACM Trans. Softw. Eng. Methodol. 5, 4 (October 1996),
  293-333. DOI=10.1145/235321.235322
  <http://doi.acm.org/10.1145/235321.235322>

  The OMG UML Specification:
  <http://www.omg.org/spec/UML/2.3/Superstructure/PDF/>

# Microship Structural Model

MSM 0.1.0 · Released · Examples in MSN 2.1.0

Copyright © 2026 Lucas Nicolás Masiero. All rights reserved.

<nav class="topics" aria-label="Jump to a topic">
<a href="#1-the-boundary-comes-first">Boundary</a><a href="#2-three-areas-two-sets-of-external-pins">Areas</a><a href="#3-counting-pins-and-connections">Counts</a><a href="#4-draw-the-calendar-in-msn">Calendar</a><a href="#5-review-a-design">Review</a><a href="#6-notation-api"><strong>Notation API</strong></a><a href="#62-templates">Templates</a>
</nav>

<style>
  .msd-chapter .topics {display:flex;flex-wrap:wrap;gap:.4em 1.3em;margin:1em 0}
  .msd-chapter .topics a {text-decoration:none;border-bottom:1px solid var(--border)}
  .msd-chapter .msd-svg:has(svg[aria-label="orders"]) {display:block;max-width:100%;margin-inline:auto}
  .msd-chapter summary {color:var(--accent);font-weight:bold;cursor:pointer}
  @media screen {
    .msd-chapter .template pre {max-height:34rem;overflow:auto}
    .msd-chapter .template code {user-select:all;-webkit-user-select:all}
  }
  .msd-chapter h2 {border-top:1px solid var(--border);padding-top:1em}
  .msd-chapter h3 {color:var(--accent)}
  @media screen and (max-width:600px) {
    .msd-chapter :is(td,th) {padding:.5em .27em;overflow-wrap:anywhere}
    .msd-chapter .katex-display {font-size:.88em}
  }
  @media print {
    .msd-ui,.msd-chapter .topics {display:none}
    .msd-chapter :is([id$="-6-notation-api"],[id$="-61-port-map"],[id$="-62-templates"]) {break-before:page}
    .msd-chapter svg[aria-label="orders"] {max-height:620px}
    .msd-chapter .template pre {break-inside:auto;overflow:visible;line-height:1.2;orphans:4;widows:4}
    .msd-chapter .template code {white-space:pre-wrap}
    .msd-chapter {font-size:11.5px;line-height:1.5}
    .msd-chapter :is(h1,h2) {margin-top:0}
    .msd-chapter :is(h2,h3) {break-after:avoid}
    .msd-chapter :is(pre,table,.msd-svg) {break-inside:avoid}
    .msd-chapter pre {font-size:9px;line-height:1.27}
    .msd-chapter details::details-content {display:block;content-visibility:visible}
    .msd-chapter summary {display:none}
    .msd-chapter .template summary {display:block;break-after:avoid}
    .msd-chapter [id$="42-handoff-to-assembly"] {break-before:page}
    .msd-chapter :is(td,th) {padding:.35em .6em}
    .msd-chapter :is([id$="21-entry"],[id$="3-counting-pins-and-connections"],[id$="4-draw-the-calendar-in-msn"],[id$="41-complete-msn-source"]) {break-before:page}
  }
</style>

## 1. The boundary comes first

In MSN a node can contain a circuit. **MSM** applies this idea to a microship. The root owns three areas. Each area can contain leaves and further composites.

A calendar receives a query, reads occupied intervals and returns the gaps. Follow the upper arrows for calls and the lower arrows for replies.

![The calendar receives a query at Entry, computes free intervals in Core and initiates a read at Exit. The lower arrows show replies.](assets/boundary.svg)

The client initiates the query. The calendar initiates the read. The result of each call travels back through the same pin. Only the two pins on the outer rectangle belong to the calendar’s public contract.

## 2. Three areas, two sets of external pins

At the outermost scale, one Entry area exposes the provided contracts and one Exit area exposes the required contracts. Core owns the behavior between them.

$$
m = (I_m, C_m, O_m),\qquad I_m \cap O_m = \varnothing.
$$

| Area | At the boundary | Inside the area |
| --- | --- | --- |
| **Entry** | $I_m$ contains every external pin an outside caller can invoke. | Inbound adapters translate a request or delivery into an operation understood by Core. |
| **Core** | $C_m$ is the internal circuit. All external interactions pass through Entry or Exit. | Use cases, domain rules, interfaces and flow controls can form nested circuits. |
| **Exit** | $O_m$ contains every external pin through which the microship initiates an interaction. | Outbound adapters implement the interfaces Core requires from its environment. |

**The name of an area and the role of a pin answer different questions.** Even the Entry area needs an exit pin to call Core. That pin is internal to the microship. Classify each pin at its own boundary.

### 2.1 Entry

A handler accepts `availability` and translates the request. From the area’s perspective, `ENTRY.accept` receives a call and `ENTRY.query` starts one.

### 2.2 Core

Core computes free intervals. It receives the query on `CORE.query` and asks for a snapshot through `CORE.read`. Core owns the reader interface. Its internal implementation can change without changing the public contract.

### 2.3 Exit

The adapter receives the read on `EXIT.read` and initiates a storage call through `EXIT.lookup`. The adapter can change across environments. A microship with no external dependencies can have $O_m=\varnothing$.

| Owner | Entry pin | Exit pin | Visible from |
| --- | --- | --- | --- |
| `calendar` | `availability` | `availabilityReader` | Other systems |
| `ENTRY` | `accept` | `query` | Calendar |
| `CORE` | `query` | `read` | Calendar |
| `EXIT` | `read` | `lookup` | Calendar |

The area pins have two faces. Inside `CORE` the trace `query -> findGaps.search` leaves the inner face of `query`. From the owner’s perspective, `CORE.query` is still an entry. The leaf `findGaps` owns a separate entry called `search`.

### 2.4 Apply the rule to each contract

| Situation | Classification at this microship | Reason |
| --- | --- | --- |
| A client opens a request and receives a stream of results | One entry | The client starts the exchange. |
| A worker polls a broker and receives a batch | One exit for the poll | The worker initiates the read. |
| A broker independently invokes a delivery endpoint | One entry for delivery | The broker starts the delivery. |
| A supplier calls back later under a separate contract | An entry in addition to the original exit | The supplier starts a new interaction. |
| Either peer can start a request over one socket | Separate entry and exit roles | One transport carries two initiation rights. |

## 3. Counting pins and connections

### 3.1 The pinout

For the boundary view $B_m$, collapse the internal circuit to a single vertex $m$. Draw one incoming half-edge for every entry pin and one outgoing half-edge for every exit pin. Each pin contributes one incidence, including pins that have no caller assigned yet.

$$
d^-_{B_m}(m) = |I_m|,\qquad d^+_{B_m}(m) = |O_m|
$$

For the calendar, $I_m = \{\text{availability}\}$ and $O_m = \{\text{availabilityReader}\}$. The pinout has in-degree one and out-degree one. The handler’s private handoff to Core adds neither.

### 3.2 The connected system

![Web and mobile share one entry on Calendar. Calendar calls storage through one exit.](assets/connections.svg)

In a system graph $G=(V,E)$, vertices represent participants. Each edge represents a distinct designed connection. For two microships $u$ and $v$, an edge joins an exit of the initiating microship to a compatible entry of the receiving microship.

$$
e = ((u,o),(v,i)),\qquad o \in O_u,\quad i \in I_v
$$

One such edge contributes one to $d^+_G(u)$ and one to $d^-_G(v)$. Keep parallel connections distinct. A supplier can also be an external system whose internals are outside the design.

| Change to the calendar system | Pins in / out | Connections in / out |
| --- | --- | --- |
| Declare the pinout before attaching participants | 1 / 1 | 0 / 0 |
| Connect one web client and one storage provider | 1 / 1 | 1 / 1 |
| Attach a mobile client to the same entry | 1 / 1 | 2 / 1 |
| Both clients repeat their queries and receive replies | 1 / 1 | 2 / 1 |

The last row changes only traffic. A walk can visit one connection many times. Use packet counts or rates to describe that workload.

## 4. Draw the calendar in MSN

The client asks for 09:00–11:00. A booking occupies 08:30–09:30. The reader must return this partial overlap so the calendar can answer **09:30–11:00**.

![Calendar, rendered from the MSN 2.1.0 example with MUS Static](assets/availability.svg)

| Leaf | Incoming pin | Outgoing pin | Responsibility |
| --- | --- | --- | --- |
| □ H · `handle` | `receive` | `ask` | Translate the query |
| □ S · `findGaps` | `search` | `load` | Compute free time |
| ○ R · `reader` | `request` | `fetch` | Specify the snapshot contract |
| □ A · `snapshot` | `fetch` | `select` | Read the store |

The two filled I/O markers belong to the ship. The open circles mark area and component pins. The diagram follows initiating calls and omits reply traffic.

**Count at one level at a time.** The ship owns three areas. The areas own four leaves altogether. Only `findGaps` and `reader` belong to Core. The trace between their pins is the one direct connection between Core leaves. The handoffs across the Core boundary are separate.

### 4.1 Complete MSN source

<details>
<summary>Open the calendar schematic with explicit pins</summary>

~~~msn
msn "2.1.0"
ship calendar {
  shape: [3, 1]
  input availability
  output availabilityReader

  area ENTRY {
    space: local
    at: [0, 0] shape: [1, 1] scale: expand
    pin accept { side: west offset: 500 }
    pin query { side: east offset: 500 }
    c handle {
      at: [0, 0] kind: handler
      pin receive { side: west offset: 500 }
      pin ask { side: east offset: 500 }
    }
    accept -> handle.receive
    handle.ask -> query
  }

  area CORE {
    space: local
    at: [1, 0] shape: [2, 1] scale: expand
    pin query { side: west offset: 500 }
    pin read { side: east offset: 500 }
    c findGaps {
      at: [0, 0] kind: service
      pin search { side: west offset: 500 }
      pin load { side: east offset: 500 }
    }
    i reader {
      at: [1, 0] kind: repository port: out
      pin request { side: west offset: 500 }
      pin fetch { side: east offset: 500 }
    }
    query -> findGaps.search
    findGaps.load -> reader.request
    reader.fetch -> read
  }

  area EXIT {
    space: local
    at: [2, 0] shape: [1, 1] scale: expand
    pin read { side: west offset: 500 }
    pin lookup { side: east offset: 500 }
    c snapshot {
      at: [0, 0] kind: adapter
      pin fetch { side: west offset: 500 }
      pin select { side: east offset: 500 }
    }
    read -> snapshot.fetch
    snapshot.select -> lookup
  }

  availability -> ENTRY.accept
  ENTRY.query -> CORE.query
  CORE.read -> EXIT.read
  EXIT.lookup -> availabilityReader
}
~~~

</details>

### 4.2 Handoff to Assembly

Map only the ship’s external pins to MSA ports. Named inner pins mark connections in the design. A single adapter can serve several compatible ports.

| MSM pin | MSN declaration | MSA port | Contract to check |
| --- | --- | --- | --- |
| Entry | `input availability` | `(entry, availability)` | Return free intervals inside the requested window. |
| Exit | `output availabilityReader` | `(exit, availabilityReader)` | Return all overlapping bookings, including partial overlaps. |

Assembly can select a different reader per environment. Compare the same overlapping booking against each candidate implementation. A reader that omits the booking would change externally visible behavior even if it returned the expected data type.

## 5. Review a design

MSM requires explicit I/O pins on every communicating leaf and composite. MSN 2.1.0 accepts additional forms. Review these questions separately from syntax validation.

1. **Boundary.** Can a reviewer list every externally provided and required contract without opening Core?
2. **Initiation.** Does each pin have exactly one role relative to its owner? Trace the initiating call separately from replies and independent callbacks.
3. **Structure.** Does each entry reach internal behavior? Does each external dependency have an exit? A direct call from Core to an undeclared external API exposes a missing exit.
4. **Encapsulation.** Can a compatible adapter replace the original without rewriting the domain rules? Keep internal area pins out of the external inventory.
5. **Composition.** Can a consumer connect each required pin to a compatible supplier and explain any difference between pin counts and connection counts?

## 6. Notation API

**Entry · Core · Exit** is the reusable arrangement. The Orders example shows four incoming operations and seven outgoing dependencies. Start with the source in section 6.2, keep the ports you need and replace `APP` with your own circuit.

![Orders template with HTTP, gRPC, WebSocket and event entries, a central service and seven exit adapters](assets/entry-core-exit.svg)

The traces show available connections. A lookup might use only the cache. A new order might require stock, tax and storage. A walk can describe one such execution.

### 6.1 Port map

**Name each public pin after its operation or dependency.** An adapter can change while the port keeps its name and contract. The transports and counts below belong to this example.

| Entry pin | Inbound adapter | What starts the interaction |
| --- | --- | --- |
| `createOrder` | HTTP handler | A client posts an order. |
| `getOrder` | gRPC handler | A client requests one order. |
| `watchOrder` | WebSocket handler | A client subscribes to updates. |
| `paymentCaptured` | Event consumer | The broker delivers a payment event. |

| Exit pin | Outbound adapter | What Orders initiates |
| --- | --- | --- |
| `orderStore` | SQL adapter | Read or persist an order. |
| `orderCache` | Cache adapter | Look up a cached view. |
| `fulfillmentJobs` | Queue producer | Schedule fulfillment work. |
| `taxService` | HTTP client | Request a tax calculation. |
| `stockService` | gRPC client | Check available inventory. |
| `liveFeed` | WebSocket client | Subscribe to an upstream feed. |
| `orderEvents` | Event publisher | Announce a change to subscribers. |

`watchOrder` and `liveFeed` both use WebSockets. The client initiates the first interaction. Orders initiates the second. A message sent back to a watching client stays on the original exchange.

**Adapt the template**

1. **Ship.** Keep one `ship` with three local areas. Map each `input` to an Entry port and each `output` to an Exit port. Match the public keys in MSA.
2. **Entry.** Copy a handler, its two area pins and their traces. Give the handler a free row. Connect the input to `ENTRY` and the handoff to `CORE`.
3. **Core.** Keep the area pins while replacing `c circuit`. For example, a repository interface can express the contract required by `orderStore`. The SQL adapter stays in Exit.
4. **Exit.** Connect a Core call to the adapter’s receiving pin through `EXIT`. Connect the adapter’s sending pin to the ship output. For an asynchronous handoff use `..>`.
5. **Resize.** Update the row count in `shape`, the `at` positions and matching pin offsets. When removing a port, remove its references at each level.

### 6.2 Templates

Use **one** block per file. Open it in Render or Live. The structure is an MSM convention. `mus vet` checks MSN syntax and schematic rules.

<details class="template" open>
<summary>blank.msn · Start with three empty areas</summary>

~~~msn
msn "2.1.0"
ship component {
  shape: [3, 1]
  area ENTRY {
    space: local
    at: [0, 0] shape: [1, 1] scale: expand
  }
  area CORE {
    space: local
    at: [1, 0] shape: [1, 1] scale: expand
  }
  area EXIT {
    space: local
    at: [2, 0] shape: [1, 1] scale: expand
  }
}
~~~

</details>

<details class="template">
<summary>entry-core-exit.msn · Adapt the complete Orders example</summary>

~~~msn
msn "2.1.0"

// Replace the operation and dependency names with your public port keys.
ship orders {
  shape: [3, 1]

  input createOrder { sub: "createOrder" }
  input getOrder { sub: "getOrder" }
  input watchOrder { sub: "watchOrder" }
  input paymentCaptured { sub: "paymentCaptured" }

  output orderStore { sub: "orderStore" }
  output orderCache { sub: "orderCache" }
  output fulfillmentJobs { sub: "fulfillmentJobs" }
  output taxService { sub: "taxService" }
  output stockService { sub: "stockService" }
  output liveFeed { sub: "liveFeed" }
  output orderEvents { sub: "orderEvents" }

  area ENTRY {
    space: local
    at: [0, 0] shape: [1, 4] scale: expand

    pin createOrder { side: west offset: 125 }
    pin toCreateOrder { side: east offset: 125 }
    c httpHandler {
      at: [0, 0] kind: handler label: "API" sub: "HTTP · POST /orders"
      pin receive { side: west offset: 500 }
      pin send { side: east offset: 500 }
    }
    createOrder -> httpHandler.receive
    httpHandler.send -> toCreateOrder

    pin getOrder { side: west offset: 375 }
    pin toGetOrder { side: east offset: 375 }
    c grpcHandler {
      at: [0, 1] kind: handler label: "RPC" sub: "gRPC · GetOrder"
      pin receive { side: west offset: 500 }
      pin send { side: east offset: 500 }
    }
    getOrder -> grpcHandler.receive
    grpcHandler.send -> toGetOrder

    pin watchOrder { side: west offset: 625 }
    pin toWatchOrder { side: east offset: 625 }
    c socketHandler {
      at: [0, 2] kind: handler label: "WS" sub: "WebSocket · Watch"
      pin receive { side: west offset: 500 }
      pin send { side: east offset: 500 }
    }
    watchOrder -> socketHandler.receive
    socketHandler.send -> toWatchOrder

    pin paymentCaptured { side: west offset: 875 }
    pin toPaymentCaptured { side: east offset: 875 }
    c paymentConsumer {
      at: [0, 3] kind: handler label: "EVT" sub: "Event consumer"
      pin receive { side: west offset: 500 }
      pin send { side: east offset: 500 }
    }
    paymentCaptured ..> paymentConsumer.receive
    paymentConsumer.send ..> toPaymentCaptured
  }

  area CORE {
    space: local
    at: [1, 0] shape: [3, 7] scale: expand
    pin createOrder { side: west offset: 125 }
    pin getOrder { side: west offset: 375 }
    pin watchOrder { side: west offset: 625 }
    pin paymentCaptured { side: west offset: 875 }
    pin orderStore { side: east offset: 71 }
    pin orderCache { side: east offset: 214 }
    pin fulfillmentJobs { side: east offset: 357 }
    pin taxService { side: east offset: 500 }
    pin stockService { side: east offset: 643 }
    pin liveFeed { side: east offset: 786 }
    pin orderEvents { side: east offset: 929 }

    // One service stands in for all internal circuitry.
    c circuit {
      at: [1, 0] span: [1, 7] kind: service label: "APP"
      pin createOrder { side: west offset: 125 }
      pin getOrder { side: west offset: 375 }
      pin watchOrder { side: west offset: 625 }
      pin paymentCaptured { side: west offset: 875 }
      pin orderStore { side: east offset: 71 }
      pin orderCache { side: east offset: 214 }
      pin fulfillmentJobs { side: east offset: 357 }
      pin taxService { side: east offset: 500 }
      pin stockService { side: east offset: 643 }
      pin liveFeed { side: east offset: 786 }
      pin orderEvents { side: east offset: 929 }
    }

    createOrder -> circuit.createOrder
    getOrder -> circuit.getOrder
    watchOrder -> circuit.watchOrder
    paymentCaptured ..> circuit.paymentCaptured
    circuit.orderStore -> orderStore
    circuit.orderCache -> orderCache
    circuit.fulfillmentJobs ..> fulfillmentJobs
    circuit.taxService -> taxService
    circuit.stockService -> stockService
    circuit.liveFeed -> liveFeed
    circuit.orderEvents ..> orderEvents
  }

  area EXIT {
    space: local
    at: [2, 0] shape: [1, 7] scale: expand

    pin toOrderStore { side: west offset: 71 }
    pin orderStore { side: east offset: 71 }
    c sqlAdapter {
      at: [0, 0] kind: adapter label: "DB" sub: "SQL database"
      pin receive { side: west offset: 500 }
      pin send { side: east offset: 500 }
    }
    toOrderStore -> sqlAdapter.receive
    sqlAdapter.send -> orderStore

    pin toOrderCache { side: west offset: 214 }
    pin orderCache { side: east offset: 214 }
    c cacheAdapter {
      at: [0, 1] kind: adapter label: "KV" sub: "Cache"
      pin receive { side: west offset: 500 }
      pin send { side: east offset: 500 }
    }
    toOrderCache -> cacheAdapter.receive
    cacheAdapter.send -> orderCache

    pin toFulfillmentJobs { side: west offset: 357 }
    pin fulfillmentJobs { side: east offset: 357 }
    c jobProducer {
      at: [0, 2] kind: adapter label: "JOB" sub: "Work queue"
      pin receive { side: west offset: 500 }
      pin send { side: east offset: 500 }
    }
    toFulfillmentJobs ..> jobProducer.receive
    jobProducer.send ..> fulfillmentJobs

    pin toTaxService { side: west offset: 500 }
    pin taxService { side: east offset: 500 }
    c taxClient {
      at: [0, 3] kind: adapter label: "API" sub: "HTTP client"
      pin receive { side: west offset: 500 }
      pin send { side: east offset: 500 }
    }
    toTaxService -> taxClient.receive
    taxClient.send -> taxService

    pin toStockService { side: west offset: 643 }
    pin stockService { side: east offset: 643 }
    c stockClient {
      at: [0, 4] kind: adapter label: "RPC" sub: "gRPC client"
      pin receive { side: west offset: 500 }
      pin send { side: east offset: 500 }
    }
    toStockService -> stockClient.receive
    stockClient.send -> stockService

    pin toLiveFeed { side: west offset: 786 }
    pin liveFeed { side: east offset: 786 }
    c feedClient {
      at: [0, 5] kind: adapter label: "WS" sub: "WebSocket client"
      pin receive { side: west offset: 500 }
      pin send { side: east offset: 500 }
    }
    toLiveFeed -> feedClient.receive
    feedClient.send -> liveFeed

    pin toOrderEvents { side: west offset: 929 }
    pin orderEvents { side: east offset: 929 }
    c orderPublisher {
      at: [0, 6] kind: adapter label: "EVT" sub: "Event publisher"
      pin receive { side: west offset: 500 }
      pin send { side: east offset: 500 }
    }
    toOrderEvents ..> orderPublisher.receive
    orderPublisher.send ..> orderEvents
  }

  // Public inputs to Entry.
  createOrder -> ENTRY.createOrder
  getOrder -> ENTRY.getOrder
  watchOrder -> ENTRY.watchOrder
  paymentCaptured ..> ENTRY.paymentCaptured

  // Area handoffs.
  ENTRY.toCreateOrder -> CORE.createOrder
  ENTRY.toGetOrder -> CORE.getOrder
  ENTRY.toWatchOrder -> CORE.watchOrder
  ENTRY.toPaymentCaptured ..> CORE.paymentCaptured
  CORE.orderStore -> EXIT.toOrderStore
  CORE.orderCache -> EXIT.toOrderCache
  CORE.fulfillmentJobs ..> EXIT.toFulfillmentJobs
  CORE.taxService -> EXIT.toTaxService
  CORE.stockService -> EXIT.toStockService
  CORE.liveFeed -> EXIT.toLiveFeed
  CORE.orderEvents ..> EXIT.toOrderEvents

  // Exit to public outputs.
  EXIT.orderStore -> orderStore
  EXIT.orderCache -> orderCache
  EXIT.fulfillmentJobs ..> fulfillmentJobs
  EXIT.taxService -> taxService
  EXIT.stockService -> stockService
  EXIT.liveFeed -> liveFeed
  EXIT.orderEvents ..> orderEvents
}
~~~

</details>

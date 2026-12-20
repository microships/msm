# Microship Structural Model

[MSM 0.1.0](msd/intro.md) defines the Entry, Core and Exit structure of a microship. It belongs to the Design phase of [MSP 0.2.0](https://github.com/microships/msp/tree/v0.2.0) and uses [MSN 2.1.0](https://github.com/microships/msn/tree/v2.1.0) to draw a circuit.

Start with the [calendar schematic](examples/availability.msn). Trace who initiates each interaction, then compare the external pinout with the internal connections. The [rendered example](msd/assets/availability.svg) uses the inherited palette.

## Entry · Core · Exit template

Start with [three empty areas](examples/blank.msn) or copy the [fully wired example](examples/entry-core-exit.msn). The [Notation API](msd/intro.md#6-notation-api) explains how to adapt the [Orders schematic](msd/assets/entry-core-exit.svg). Its four entries and seven exits are examples. Keep the operation and dependency names stable when substituting adapters.

## Check the examples and build the paper

~~~sh
mus vet examples/*.msn
mus static examples/availability.msn --engine 2.1.0 --theme inherited -o msd/assets/availability.svg
mus static examples/entry-core-exit.msn --engine 2.1.0 --theme inherited -o msd/assets/entry-core-exit.svg
make dist
msd pdf --hide-ui -o msd/dist/msm.pdf
~~~

MUS checks MSN syntax and schematic rules. Use the review in section 5 of the paper to evaluate the structure. The paper embeds all three examples for offline reading. Keep the fenced blocks in sections 4.1 and 6.2 in sync with their sources. HTML and PDF build outputs stay under `msd/dist/`.

## Reference index

[Open the GitHub references](msd/index.toml). Run `make dist` to build `msd/dist/index.html` and `msd/dist/index.toml` together. The source index on `main` supports discovery. Resolve stable Git tags for the actual reading list or use the edition required by the component. See the [developer guide](https://github.com/microships/agents/blob/main/developer.md).

## License

Copyright © 2026 Lucas Nicolás Masiero. All rights reserved. See [LICENSE](LICENSE).

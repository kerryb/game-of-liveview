# Game of LiveView

A random experiment to implement [Conway’s Game of
Life](https://en.wikipedia.org/wiki/Conway's_Game_of_Life) on a canvas in a
LiveView, with each living cell modelled by its own process (this would almost
certainly be a terrible idea for a real application).

## Board setup

```mermaid
sequenceDiagram
actor User
participant LiveView
LiveView ->> Registry: start_link
User ->> LiveView: add cell 1,1
create participant 1-1
LiveView ->> 1-1: start_link
1-1 ->> Registry: register({1, 1})
LiveView ->> Registry: keys
Registry -->> LiveView: [{1, 1}]
User ->> LiveView: add cell 2,1
create participant 2-1
LiveView ->> 2-1: start_link
2-1 ->> Registry: register({2, 1})
LiveView ->> Registry: keys
Registry -->> LiveView: [{1, 1}, {2, 1}]
User ->> LiveView: remove cell 1,1
LiveView ->> 1-1: exit
destroy 1-1
1-1 ->> Registry: :down
Registry ->> LiveView: cell_died
LiveView ->> Registry: keys
Registry -->> LiveView: [{2, 1}]
User ->> LiveView: add cell 1,2
create participant 1-2
LiveView ->> 1-2: start_link
LiveView ->> Registry: keys
Registry ->> LiveView: [{1, 1}, {1, 2}]
```

## Simulation

```mermaid
sequenceDiagram
LiveView ->> Registry: keys
Registry ->> LiveView: [{1, 1}, {1, 2}]
LiveView ->> Registry: tick
activate Registry
Registry ->> 1-1: tick
Registry ->> 1-2: tick
deactivate Registry
```

To start your Phoenix server:

* Run `mix setup` to install and setup dependencies
* Start Phoenix endpoint with `mix phx.server` or inside IEx with `iex -S mix phx.server`

Now you can visit [`localhost:4000`](http://localhost:4000) from your browser.

# Functions

## Automaton

### States
- state (name, marked=False)
- is_marked (q)
 
### Events
- event (name, controllable=True)
- is_controllable (e)
 
### Creation and Properties

- dfa (transitions, initial, name)
- initial_state (G)
- events (G)
- states (G)
- marked_states (G)
- transitions (G)

## Operations
 
- parallel_composition (G1, G2)
- product (G1, G2)
- projection (G, remove)
- accessible (G)
- coaccessible (G)
- trim (G)
- minimize (G)
- prefix_closure (G)

## Supervisory Control
 
- monolithic_supervisor (plants, specifications)
- local_modular_supervisors (plants, specifications)
- local_modular_reduced_supervisors (plants, specifications)
- local_modular_localized_supervisors (plants, specifications)
- localized_supervisors (plants, specifications)
- monolithic_reduced_supervisor (plants, specifications)

## IO Operations

- read_ads (path)
- write_ads (G, path)
- read_fsm (path)
- write_fsm (G, path)
- read_wmod (path)
- write_wmod (plants, specs, path)
- read_xml (path, names=True)
- write_xml (G, path)
- read_bin (path)
- write_bin (G, path)
 
## Draw Automata

- show_automaton (G)
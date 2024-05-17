### Automaton

#### States

##### `state(name, marked=False)`

**Description:**
Creates a state for the automaton.

**Parameters:**
- `name` (str): The name of the state.
- `marked` (bool, optional): Indicates whether the state is marked. Default is `False`.

**Returns:**
- State object.

**Example:**
```python
s1 = state("s1", marked=True)
s2 = state("s2", marked=False)
```

##### `is_marked(q)`

**Description:**
Checks if a state is marked.

**Parameters:**
- `q` (State): The state to check.

**Returns:**
- `bool`: `True` if the state is marked, `False` otherwise.

**Example:**
```python
result = is_marked(s1)
```

#### Events

##### `event(name, controllable=True)`

**Description:**
Creates an event for the automaton.

**Parameters:**
- `name` (str): The name of the event.
- `controllable` (bool, optional): Indicates whether the event is controllable. Default is `True`.

**Returns:**
- Event object.

**Example:**
```python
e1 = event("e1", controllable=True)
e2 = event("e2", controllable=False)
```

##### `is_controllable(e)`

**Description:**
Checks if an event is controllable.

**Parameters:**
- `e` (Event): The event to check.

**Returns:**
- `bool`: `True` if the event is controllable, `False` otherwise.

**Example:**
```python
result = is_controllable(e1)
```

### Creation and Properties

##### `dfa(transitions, initial, name)`

**Description:**
Creates a deterministic finite automaton (DFA).

**Parameters:**
- `transitions` (dict): Dictionary defining state transitions.
- `initial` (State): The initial state of the DFA.
- `name` (str): The name of the DFA.

**Returns:**
- DFA object.

**Example:**
```python
transitions = {s1: {e1: s2}, s2: {e2: s1}}
initial = s1
G = dfa(transitions, initial, "exampleDFA")
```

##### `initial_state(G)`

**Description:**
Returns the initial state of the given DFA.

**Parameters:**
- `G` (DFA): The DFA.

**Returns:**
- `State`: The initial state.

**Example:**
```python
init_state = initial_state(G)
```

##### `events(G)`

**Description:**
Returns the set of events of the given DFA.

**Parameters:**
- `G` (DFA): The DFA.

**Returns:**
- `set`: Set of events.

**Example:**
```python
evts = events(G)
```

##### `states(G)`

**Description:**
Returns the set of states of the given DFA.

**Parameters:**
- `G` (DFA): The DFA.

**Returns:**
- `set`: Set of states.

**Example:**
```python
sts = states(G)
```

##### `marked_states(G)`

**Description:**
Returns the set of marked states of the given DFA.

**Parameters:**
- `G` (DFA): The DFA.

**Returns:**
- `set`: Set of marked states.

**Example:**
```python
m_sts = marked_states(G)
```

##### `transitions(G)`

**Description:**
Returns the transitions of the given DFA.

**Parameters:**
- `G` (DFA): The DFA.

**Returns:**
- `dict`: Transitions dictionary.

**Example:**
```python
trans = transitions(G)
```

### Operations

##### `parallel_composition(G1, G2)`

**Description:**
Computes the parallel composition of two DFAs.

**Parameters:**
- `G1` (DFA): The first DFA.
- `G2` (DFA): The second DFA.

**Returns:**
- `DFA`: The resulting DFA after parallel composition.

**Example:**
```python
G_parallel = parallel_composition(G1, G2)
```

##### `product(G1, G2)`

**Description:**
Computes the product of two DFAs.

**Parameters:**
- `G1` (DFA): The first DFA.
- `G2` (DFA): The second DFA.

**Returns:**
- `DFA`: The resulting DFA after product operation.

**Example:**
```python
G_product = product(G1, G2)
```

##### `projection(G, remove)`

**Description:**
Projects the DFA onto a subset of events.

**Parameters:**
- `G` (DFA): The DFA.
- `remove` (set): Set of events to remove.

**Returns:**
- `DFA`: The projected DFA.

**Example:**
```python
G_proj = projection(G, {e2})
```

##### `accessible(G)`

**Description:**
Returns the accessible part of the DFA.

**Parameters:**
- `G` (DFA): The DFA.

**Returns:**
- `DFA`: The accessible part of the DFA.

**Example:**
```python
G_acc = accessible(G)
```

##### `coaccessible(G)`

**Description:**
Returns the coaccessible part of the DFA.

**Parameters:**
- `G` (DFA): The DFA.

**Returns:**
- `DFA`: The coaccessible part of the DFA.

**Example:**
```python
G_coacc = coaccessible(G)
```

##### `trim(G)`

**Description:**
Trims the DFA by removing inaccessible and non-coaccessible states.

**Parameters:**
- `G` (DFA): The DFA.

**Returns:**
- `DFA`: The trimmed DFA.

**Example:**
```python
G_trim = trim(G)
```

##### `minimize(G)`

**Description:**
Minimizes the DFA.

**Parameters:**
- `G` (DFA): The DFA.

**Returns:**
- `DFA`: The minimized DFA.

**Example:**
```python
G_min = minimize(G)
```

##### `prefix_closure(G)`

**Description:**
Computes the prefix closure of the DFA.

**Parameters:**
- `G` (DFA): The DFA.

**Returns:**
- `DFA`: The DFA after computing prefix closure.

**Example:**
```python
G_pref_closure = prefix_closure(G)
```

### Supervisory Control

##### `monolithic_supervisor(plants, specifications)`

**Description:**
Computes the monolithic supervisor for the given plants and specifications.

**Parameters:**
- `plants` (list): List of plant DFAs.
- `specifications` (list): List of specification DFAs.

**Returns:**
- `DFA`: The monolithic supervisor.

**Example:**
```python
supervisor = monolithic_supervisor([G1, G2], [spec1, spec2])
```

##### `local_modular_supervisors(plants, specifications)`

**Description:**
Computes the local modular supervisors for the given plants and specifications.

**Parameters:**
- `plants` (list): List of plant DFAs.
- `specifications` (list): List of specification DFAs.

**Returns:**
- `list`: List of local modular supervisors.

**Example:**
```python
local_supervisors = local_modular_supervisors([G1, G2], [spec1, spec2])
```

##### `local_modular_reduced_supervisors(plants, specifications)`

**Description:**
Computes the local modular reduced supervisors for the given plants and specifications.

**Parameters:**
- `plants` (list): List of plant DFAs.
- `specifications` (list): List of specification DFAs.

**Returns:**
- `list`: List of local modular reduced supervisors.

**Example:**
```python
local_reduced_supervisors = local_modular_reduced_supervisors([G1, G2], [spec1, spec2])
```

##### `local_modular_localized_supervisors(plants, specifications)`

**Description:**
Computes the local modular localized supervisors for the given plants and specifications.

**Parameters:**
- `plants` (list): List of plant DFAs.
- `specifications` (list): List of specification DFAs.

**Returns:**
- `list`: List of local modular localized supervisors.

**Example:**
```python
localized_supervisors = local_modular_localized_supervisors([G1, G2], [spec1, spec2])
```

##### `localized_supervisors(plants, specifications)`

**Description:**
Computes the localized supervisors for the given plants and specifications.

**Parameters:**
- `plants` (list): List of plant DFAs.
- `specifications` (list): List of specification DFAs.

**Returns:**
- `list`: List of localized supervisors.

**Example:**
```python
local_supervisors = localized_supervisors([G1, G2], [spec1, spec2])
```

##### `monolithic_reduced_supervisor(plants, specifications)`

**Description:**
Computes the monolithic reduced supervisor for the given plants and specifications.

**Parameters:

**
- `plants` (list): List of plant DFAs.
- `specifications` (list): List of specification DFAs.

**Returns:**
- `DFA`: The monolithic reduced supervisor.

**Example:**
```python
reduced_supervisor = monolithic_reduced_supervisor([G1, G2], [spec1, spec2])
```

### IO Operations

##### `read_ads(path)`

**Description:**
Reads an ADS file and returns the corresponding DFA.

**Parameters:**
- `path` (str): Path to the ADS file.

**Returns:**
- `DFA`: The DFA read from the ADS file.

**Example:**
```python
G = read_ads("path/to/file.ads")
```

##### `write_ads(G, path)`

**Description:**
Writes the DFA to an ADS file.

**Parameters:**
- `G` (DFA): The DFA to write.
- `path` (str): Path to the output ADS file.

**Returns:**
- `None`

**Example:**
```python
write_ads(G, "path/to/output.ads")
```

##### `read_fsm(path)`

**Description:**
Reads an FSM file and returns the corresponding DFA.

**Parameters:**
- `path` (str): Path to the FSM file.

**Returns:**
- `DFA`: The DFA read from the FSM file.

**Example:**
```python
G = read_fsm("path/to/file.fsm")
```

##### `write_fsm(G, path)`

**Description:**
Writes the DFA to an FSM file.

**Parameters:**
- `G` (DFA): The DFA to write.
- `path` (str): Path to the output FSM file.

**Returns:**
- `None`

**Example:**
```python
write_fsm(G, "path/to/output.fsm")
```

##### `read_wmod(path)`

**Description:**
Reads a WMOD file and returns the corresponding plant and specification DFAs.

**Parameters:**
- `path` (str): Path to the WMOD file.

**Returns:**
- `tuple`: Tuple containing plant DFAs and specification DFAs.

**Example:**
```python
plants, specs = read_wmod("path/to/file.wmod")
```

##### `write_wmod(plants, specs, path)`

**Description:**
Writes the plant and specification DFAs to a WMOD file.

**Parameters:**
- `plants` (list): List of plant DFAs.
- `specs` (list): List of specification DFAs.
- `path` (str): Path to the output WMOD file.

**Returns:**
- `None`

**Example:**
```python
write_wmod([G1, G2], [spec1, spec2], "path/to/output.wmod")
```

##### `read_xml(path, names=True)`

**Description:**
Reads an XML file and returns the corresponding DFA.

**Parameters:**
- `path` (str): Path to the XML file.
- `names` (bool, optional): Whether to include state and event names. Default is `True`.

**Returns:**
- `DFA`: The DFA read from the XML file.

**Example:**
```python
G = read_xml("path/to/file.xml")
```

##### `write_xml(G, path)`

**Description:**
Writes the DFA to an XML file.

**Parameters:**
- `G` (DFA): The DFA to write.
- `path` (str): Path to the output XML file.

**Returns:**
- `None`

**Example:**
```python
write_xml(G, "path/to/output.xml")
```

##### `read_bin(path)`

**Description:**
Reads a binary file and returns the corresponding DFA.

**Parameters:**
- `path` (str): Path to the binary file.

**Returns:**
- `DFA`: The DFA read from the binary file.

**Example:**
```python
G = read_bin("path/to/file.bin")
```

##### `write_bin(G, path)`

**Description:**
Writes the DFA to a binary file.

**Parameters:**
- `G` (DFA): The DFA to write.
- `path` (str): Path to the output binary file.

**Returns:**
- `None`

**Example:**
```python
write_bin(G, "path/to/output.bin")
```

### Draw Automata

##### `show_automaton(G)`

**Description:**
Displays the automaton graphically.

**Parameters:**
- `G` (DFA): The DFA to display.

**Returns:**
- `None`

**Example:**
```python
show_automaton(G)
```

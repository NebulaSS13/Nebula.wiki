## Circuitboard
The /obj/item/stock_parts/circuitboard
### req_components 
List of parts that machine **require** to function. 
When frame is examined during construction, these will be listed.
If any of these are missing or broken, machine is set to broken state.
Mapped machines will auto-spawn these.

### additional_spawn_components
Components that will be spawned on pre-mapped machines, but not on ones built in-round.
Machine will function with these broken/missing (screens or keyboards etc).

## Machine
The /obj/machinery
### uncreated_component_parts 
These are only for non-buildable machines and mapping presets
They will always be created on machine spawn
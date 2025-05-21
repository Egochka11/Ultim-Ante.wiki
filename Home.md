Welcome to the Ultim-Ante wiki!

Here there will be some things to get you started with adding all your extra blinds.

# Referencing extra blinds
Any table that can usually be indexed with `'Small'`, `'Big'` or `'Boss'` can also be indexed with any number fom `4` up to the blind count (if more than 3)
If you'd like to iterate over every blind, you can do this:
```lua
for i=1, ULTIM_ANTE.blind_count do
    G.GAME.round_resets.blind_choices[ULTIM_ANTE.num_to_blind(i)] = 'bl_final_vessel' -- or whatever table you need
end
```
Generally, `ULTIM_ANTE.num_to_blind(num)` returns `'Small'`, `'Big'` and `'Boss'` for values 1-3 of `num` respectively, and `num` otherwise.

## ULTIM_ANTE.blind_count
This is a number that is used to determine how many blinds there will be once the blinds are reset. There is currently no support for changing the amount mid-ante, but it may be added later.

## ULTIM_ANTE.get_new_blind
This is a table of functions that return keys of blinds to place next ante.
For example, vanilla blind behavior can be replicated with:
```lua
ULTIM_ANTE.get_new_blind['Small'] = function() return 'bl_small' end
ULTIM_ANTE.get_new_blind['Big']   = function() return 'bl_big' end
ULTIM_ANTE.get_new_blind['Boss']  = function() return get_new_boss() end
```

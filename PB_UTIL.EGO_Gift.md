> [!NOTE]
> Due to the hardcoding of Sins and lack of utils, E.G.O. Gifts are expecting a partial rewrite in the future!

# Introduction

E.G.O. Gifts (or just gifts for short) are a custom card type based on the Project Moon game universe, these cards reside in the consumable slot but cannot be used, offering passive effects similarly to Jokers.

# API Documentation: `PB_UTIL.EGO_Gift`

Gifts extend from [SMODS.Consumable](https://github.com/Steamodded/smods/wiki/SMODS.Consumable) standard Consumable behaviour applies unless stated otherwise.

Gifts automatically add themselves to the `paperback_ego_gift` set and have predefined behaviour for their `calculate`, `loc_vars`, `set_card_type_badge`, `set_badges`, `in_pool`.

## Object Methods

- `ego_gift_calc(self, card, context)` : Is functionally identical to `calculate` but is called within the aforementioned function.

- `ego_loc_vars(self, info_queue, card)` : Is functionally identical to `loc_vars` but is called within the aforementioned function.

- `ego_add(card, from_debuff)` : Is functionally identical to `add_to_deck` but is called within the aforementioned function.

- `ego_remove(card, from_debuff)` : Is functionally identical to `remove_from_deck` but is called within the aforementioned function.


## Utilities

### Functions

- `PB_UTIL.is_ego_gift(card)`: Returns if `card` belongs to the `paperback_ego_gift` set or has the `c_paperback_golden_bough` key.

- `PB_UTIL.sin_tooltip(type)`: Returns a table of params to generate a tooltip based on the given Sin type for info_queue.

### Tables

- `PB_UTIL.SIN_DEBUFF` : Contains a table of functions whose index is the associated Sin, which are automatically called by the Gift when sold.

- `PB_UTIL.EGO_GIFT_SINS` : Contains a table of various tables whose index is the associated Sin, which are used as the vars for `PB_UTIL.SIN_DEBUFF` and the loc vars of the Sin tooltip.
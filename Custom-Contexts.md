# Contexts

Every context added by Paperback can be easily accessed through the `context` parameter within your `calculate` function, they will all be located under the `context.paperback` field to avoid any conflicts with other mods.

### Entering Shop

This context is used for effects right after entering the shop.

```lua
context.paperback = {
   entering_shop = true,
   create_jokers = true, -- boolean: whether jokers were created instead of loaded
   create_vouchers = true, -- boolean: whether vouchers were created instead of loaded
   create_boosters = true -- boolean: whether booster packs were created instead of loaded
}
```

> [!TIP]
> When adding items to the shop, use the corresponding `create_<item>` field to ensure that your item is not repeatedly added to the shop when loading the save file

### Using Tag

This context is used for effects before a Tag is activated.

```lua
context.paperback = {
   using_tag = true,
   tag = self -- Tag: the tag that was activated
}
```

### Destroying Joker

This context is used for effects after a joker is destroyed.

```lua
context.paperback = {
   destroying_joker = true,
   destroyed_joker = self -- Card: the joker that was destroyed
}
```

> [!WARNING]
> When using this, ensure that your own joker isn't the one being destroyed: `card ~= context.paperback.destroyed_joker`
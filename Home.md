### Instance-based placeholders

Use the specific LootChest instance ID:

- `%lootchests_id_<instanceId>%`
- `%lootchests_chest_<instanceId>%`
- `%lootchests_display_<instanceId>%`
- `%lootchests_guititle_<instanceId>%`
- `%lootchests_world_<instanceId>%`
- `%lootchests_x_<instanceId>%`
- `%lootchests_y_<instanceId>%`
- `%lootchests_z_<instanceId>%`
- `%lootchests_hidden_<instanceId>%`
- `%lootchests_ready_<instanceId>%`
- `%lootchests_time_<instanceId>%`
- `%lootchests_timeformatted_<instanceId>%`
- `%lootchests_items_<instanceId>%`
- `%lootchests_itemsmin_<instanceId>%`
- `%lootchests_itemsmax_<instanceId>%`
- `%lootchests_blocktype_<instanceId>%`
- `%lootchests_hologramsenabled_<instanceId>%`
- `%lootchests_status_<instanceId>%`
- `%lootchests_location_<instanceId>%`

### Nearest chest placeholders

Useful for scoreboards or quick debug:

- `%lootchests_nearest_id%`
- `%lootchests_nearest_chest%`
- `%lootchests_nearest_display%`
- `%lootchests_nearest_time%`
- `%lootchests_nearest_timeformatted%`
- `%lootchests_nearest_items%`
- `%lootchests_nearest_status%`

### Status values

`%lootchests_status_<instanceId>%` can return:

- `ready`
- `cooldown`
- `hidden`

### Notes

- Each placed LootChest has its own unique `instanceId`
- Placeholders are per-instance, not per chest type
- This means multiple chests of the same type can show different cooldowns and item counts


Examples:

%lootchests_display_f3a7c9e2%
Items: %lootchests_items_f3a7c9e2%
Next refill: %lootchests_timeformatted_f3a7c9e2%
Status: %lootchests_status_f3a7c9e2%
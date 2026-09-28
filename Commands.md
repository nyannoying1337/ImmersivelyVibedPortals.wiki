# Commands

All commands are under `/portal` and need operator permission.
They come from the original mod, and **most of them are untested in the port**. The original documentation describes
how they work in detail: [Immersive Portals commands reference](https://qouteall.fun/immptl/wiki/Commands-Reference).

Most portal-editing commands act on the portal you are looking at.

## Creating portals
- `/portal make_portal <width> <height> <to> <dest>`: create a portal in front of you, leading to position `dest` in dimension `to`.
- `/portal complete_bi_way_bi_faced_portal`: turn the portal you look at into a two-way, two-sided portal (like a nether portal).
- `/portal complete_bi_way_portal`, `/portal complete_bi_faced_portal`: add only the other way, or only the back face.
- `/portal create_scaled_box_view ...`: a box that shows a scaled view of another area.
- `/portal turn_info_fake_enterable_mirror`: turn the portal you look at into a mirror you can't enter.

## Editing the portal you look at
`set_portal_destination`, `set_portal_position`, `set_portal_size`, `set_portal_scale`, `move_portal`, `move_portal_destination`,
`rotate_portals_around`, `set_orientation`, `set_portal_custom_name`, `set_portal_nbt`, `view_portal_data`,
`make_portal_round`, `remove_connected_portals`, `eradicate_portal_cluster`.

## Global portals (world wrapping and dimension stacks)
- `/portal global create_inward_wrapping <p1> <p2>` and `create_outward_wrapping <p1> <p2>`: wrap the world in the area between two columns.
- `/portal global remove_wrapping_zone`, `view_wrapping_zones`, `clear_wrapping_border`
- `/portal global connect_floor <from> <to>` and `connect_ceil <from> <to>`: stack dimensions vertically.
- `/portal global connection_floor_remove <dim>`, `connection_ceil_remove <dim>`
- `/portal global view_global_portals`, `convert_normal_portal_to_global_portal`, `convert_global_portal_to_normal_portal`, `delete_global_portal`

## Teleportation
- `/portal tp <from> <to>`: teleport entities (also across dimensions).
- `/portal tpme <target>`: teleport yourself to a target.

## Other
`/portal animation ...` (portal animations), `/portal euler ...` (rotation by Euler angles), `/portal debug ...` (debugging).

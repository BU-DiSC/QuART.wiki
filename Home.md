Welcome to the Qu-ART wiki!

# NODE IDS

## root_id

This is the id of the root node. It is valid at all times. It is initially a `LEAF` node. It is updated only
by `insert` where it becomes an `INTERNAL` node.

## tail_id

This is the id of the right most node. It is valid at all times. It is always a `LEAF` node.

# FAST PATH

## fp_id

This is the id of the fast node (tail/lil/lol). It is valid at all times. It is always a `LEAF` node. It is updated
according to the update policy of the strategy.

- tail: it is always equal to the `tail_id`.
- lil: it is updated to the node id that got the latest insert.

## fp_min

This is the minimum value that the fast node accepts (inclusive). It is valid only when `fp_id` is not equal
to `head_id`.

## fp_max

This is the maximum value that the fast node accepts (exclusive). It is valid only when `fp_id` is not equal
to `tail_id`.

## fp_path

This is the path from leaf to root. It can hold up to `MAX_DEPTH` node ids.
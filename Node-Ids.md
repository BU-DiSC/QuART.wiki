# Node Ids

## root_id

This is the id of the root node. It is valid at all times. It is initially a `LEAF` node. It is updated only
by `create_new_root` where it becomes an `INTERNAL` node.

## head_id

This is the id of the head node. It is valid at all times. It is always a `LEAF` node. It is never updated because there
is no delete operation. Any `LEAF` that has a different id is guaranteed to have a previous node. If the fast path does
not point to this node, `fp_min` is the lower bound of the fast node.

## tail_id

This is the id of the tail node. It is valid at all times. It is always a `LEAF` node. It is updated whenever the tail
splits. Any `LEAF` that has a different id is guaranteed to have a next node. If the fast path does not point to this
node, `fp_max` is the upper bound of the fast node.
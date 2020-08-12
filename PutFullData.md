This page deals with the elaboration of `PutFullData` operation. This operation is initiated by the host on channel A and expects a response of `AccessAck` from the device on channel D. 

The **main** difference between `PutFullData` and `PutPartialData` is that the former operation **must** write all the data indicated by `a_size` while the latter **can** write all the data indicated by `a_size` or it can write less than it depending upon the configuration of `a_mask`.

The other difference that the specification indicates is that in `PutFullData` the `a_mask` must have contiguous bits set for example in a 2 byte data write, `a_mask` can only be `'b0011` or `'b1100` **not** `b0101` or any other configuration like this, however there is no such contiguous bits restriction for the `a_mask` in the `PutPartialData` operation.

**Note**: For our implementation we make sure that `PutPartialData` also has contiguous bits of `a_mask` set.

### When a_size = 0
This means that the host wants to write 2<sup>a_size</sup> = 2<sup>0</sup> = 1 byte of data. Under this condition `a_mask` can only be of the following values:

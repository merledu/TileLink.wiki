This page deals with the elaboration of `PutFullData` operation. This operation is initiated by the host on channel A and expects a response of `AccessAck` from the device on channel D. 

The **main** difference between `PutFullData` and `PutPartialData` is that the former operation **must** write all the data indicated by `a_size` while the latter **can** write all the data indicated by `a_size` or it can write less than it depending upon the configuration of `a_mask`.

The other difference that the specification indicates is that in `PutFullData` the `a_mask` must have contiguous bits set for example in a 2 byte data write, `a_mask` can only be `'b0011` or `'b1100` **not** `'b0101` or any other configuration like this, however there is no such contiguous bits restriction for the `a_mask` in the `PutPartialData` operation.

**Note**: For our implementation we make sure that `PutPartialData` also has contiguous bits of `a_mask` set.

For this overview we will be using this figure of memory for convenience:

![Memory](https://github.com/hadirkhan10/TileLink/blob/master/docs/assets/tilelink-putfulldata.png)

### When a_size = 0
This means that the host wants to write 2<sup>a_size</sup> = 2<sup>0</sup> = 1 byte of data. The address can be word aligned as well as subword aligned which means we do not need to check for address, what matters is `a_mask`. This is exactly the same as we discussed in the [Get:(a_size = 0)](https://github.com/hadirkhan10/TileLink/wiki/Get:-(a_size-=-0)) operation earlier. Read the Get operation first before reading further as that section elaborates in detail what is happening. Following are the possibilities of `a_address` and `a_mask` as covered previously:

| a_address[31:0] | a_mask[3:0] |
| --------------- | ----------  |
| 'd0 | 'b0001
| 'd1 | 'b0010
| 'd2 | 'b0100
| 'd3 | 'b1000
| 'd4 | 'b0001
| 'd5 | 'b0010
| 'd6 | 'b0100
| 'd7 | 'b1000
| . | . 
| . | .

**Note**: The 'd in above table indicates decimal representation and the 'b indicates binary representation.

#### Example 1: Writing Byte FF to Memory at address 0.
For this, we will set the `a_mask = 'b0001` and `a_address = 'h0`. This will write one byte of data to the memory at address 0 on the byte lane set by `a_mask`. 

Here is a little animation to demonstrate what is happening:

![PutFullData Write](https://github.com/hadirkhan10/TileLink/blob/master/docs/assets/putfulldata.gif)
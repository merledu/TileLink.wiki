This is the elaboration of the `Get` operation in TL-UL. The `Get` operation is initiated by the Host or TileLink Master and is responded by the slave with an `AccessAckData`.

## Get: (a_size = 0)
This configuration means that the master wants to read a single byte of data. It expects the response `AccessAckData` to have `d_size = 0` which means `d_data` carries an 8-bit data payload.

For this overview we will assume the following memory organisation

![Memory](https://github.com/hadirkhan10/TileLink/blob/master/docs/assets/tilelink.png)

### a_address and a_mask Possibilities
Since we are reading a single byte (`a_size = 0`) the `a_address` can not only have word aligned but subword aligned addressing as well. The `a_mask` selects the byte lane to read from. Which means if we want to read from the zeroth byte lane then `a_mask = 'b0001`. One HIGH bit of 
`a_mask` indicates the active byte lane.

**Note**: When `a_size = 0` which means 2<sup>a_size</sup> = 2<sup>0</sup> = 1 byte then `a_mask` must have only one bit HIGH since we need to read only one byte of data. 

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
#### Example 1: Reading Byte EF from Memory
So if we want to read the zeroth byte `E F` from the above memory we will set `a_address = 'd0` and `a_mask = 'b0001`.
#### Example 2: Reading Byte FF from Memory
So if we want to read the second byte `F F` from the above memory we will set `a_address = 'd6` and `a_mask = 'b0100`.

### Functional verification design
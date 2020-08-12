This is the elaboration of the `Get` operation in TL-UL. The `Get` operation is initiated by the Host or TileLink Master and is responded by the slave with an `AccessAckData`.

The details got longer than expected so the `Get` operation is divided into their own pages depending upon `a_size` which indicates the bytes to be read in terms of `log2(bytes)` for example `a_size = 0` means 2<sup>a_size</sup> = 2<sup>0</sup> = 1 byte.

It is strongly recommended to read the pages provided below in a linear order.

1. [Get: (a_size = 0)](https://github.com/hadirkhan10/TileLink/wiki/Get:-(a_size-=-0)) (Read 1 byte)
2. [Get: (a_size = 1)](https://github.com/hadirkhan10/TileLink/wiki/Get:-(a_size-=-1)) (Read 2 bytes)
3. [Get: (a_size = 2)](https://github.com/hadirkhan10/TileLink/wiki/Get:-(a_size-=-2)) (Read 4 bytes)
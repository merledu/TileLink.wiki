This page deals with one bus primitive that is a 1:N Socket for connecting a single master or host to multiple (N) devices. 

Below is the visual representation of the 1:4 Socket:

<img src="https://github.com/hadirkhan10/TileLink/blob/master/docs/assets/tilelink1:N.png" width="800" height="600">

## Ports of the socket

| Signal | Name | Direction | Description
| ---- | ------ | ----- | -----------
| tl_h_i | TL-UL Host Bundle | Input | The TL-UL host bundle which receives the request from the host.
| tl_h_o | TL-UL Device Bundle | Output | The TL-UL device bundle that gives the response of the device back to the output.
| dev_sel | Device select | Input | The input coming from the address decoder which tells which device to respond back to the host request.
| tl_d_o[n] | TL-UL Host Bundle | Output | _N_ TL-UL host bundles going out from the socket to route the request from the host to the devices
| tl_d_i[n] | TL-UL Device Bundle | Input | _N_ TL-UL device bundles receiving the response from the devices and routing them back to the host.

## Creating the IO of the module
```scala
class TLSocket1_N(N: Int)(implicit val conf: TLConfiguration) extends Module {
  val io = IO(new Bundle {
    val tl_h_i = Flipped(new TL_H2D)
    val tl_h_o = new TL_D2H

    val tl_d_o = Vec(N, new TL_H2D)
    val tl_d_i = Flipped(Vec(N, new TL_D2H))

    val dev_sel = Input(UInt(log2Ceil(N+1).W))
  })
}
```
According to the diagram above our 1:N socket has an input port of TL-UL host bundle `tl_h_i` which takes all the Channel A inputs from the Host connected outside this socket. Since the bundle class `TL_H2D` has wires created as `Output` we need to flip them to convert them into `Input` ports using the `Flipped()`.

The socket also has an output bundle `tl_h_o` which has all the Channel D wires that contain the response from one of the _N_ devices connected with the socket. This response is outputted and received by the Host outside the socket. Here we don't use the `Flipped` while creating the bundle `val tl_h_o = new TL_D2H` because the bundle class `TL_D2H` already has wired created as `Output` ports. 

The socket also has _N_ output bundles `tl_d_o` of type `TL_H2D` which carry the Channel A signals received from the host input and route them to the output of this socket so that devices can receive the request from the host. The `Vec` class is used to create _N_ bundles of `tl_d_o` so that _N_ devices outside the socket can receive the request from the host.

The socket has _N_ input bundle `tl_d_i` of type `TL_D2H` which carry the Channel D signals produced by the devices back to the host. The _N_ devices outside the socket will receive the request from the host through the `tl_d_o` ports, process the request and then respond back to the `tl_d_i` ports of the socket. These bundles will all be `Input` ports of the socket hence we used `Flipped` to initialise them.
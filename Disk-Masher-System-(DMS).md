Reference Code: [xDMS](http://zakalwe.fi/~shd/foss/xdms/) (Andre Rodrigues de la Rocha & Heikki Orsila)

### RLE Mode
* get B(a)
* if B(a) != 0x90:
  * output B(a), start again
* get B(b)
* if B(b) = 0x00:
  * output 0x90, start again
* get B(c)
* if B(b) = 0xFF:
  * get U16BE
  * output B(c) repeated U16BE times, start again
* else:
  * output B(c) repeated B(b) times, start again

### Quick Mode
_all output also written to 256-byte ring buffer, initial index: 251_  
_**note:** RLE Mode always applied after Quick Mode_
* get b1
* if b1 == 0:
 * get b8
 * output b8, append b8 to ring buffer, continue
* else:
 * get b2, b8
 * output (b2 + 2) bytes from the ring buffer, (b8 + 1) bytes back
_ring buffer moved forward 5 bytes at the end_

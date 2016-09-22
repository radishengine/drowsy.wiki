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
_all output also written to 256-byte ring buffer, initial offset: 251, moved forward 5 bytes at the end_  
_**note:** RLE Mode always applied after Quick Mode_
* get b1
* if b1 == 0:
 * get b8
 * output b8, continue
* else:
 * get b2, b8
 * output (b2 + 2) bytes from the ring buffer at negative offset (b8 + 1), continue

### Medium Mode
_all output also written to 16384-byte ring buffer, initial offset: 16318, moved forward 66 bytes at the end_  
_**note:** RLE Mode always applied after Medium Mode_
* get b1
* if b1 == 0:
 * get b8
 * output b8, continue
* else:
 * get b8
 * X = 3..66 depending on the value of b8
 * get b3..8 depending on value of b8
 * Y = 1..16384 depending on the value of b8 and b3..8
 * output X bytes from the ring buffer at negative offset Y, continue

### Deep Mode
_all output also written to 16384-byte ring buffer, initial offset: 16324, moved forward 60 bytes at the end_  
_**note:** RLE Mode always applied after Deep Mode_
* node = root
* repeat:
 * get b1
 * if b1 = 0:
   * node = left child of node
 * else:
   * node = right child of node
* ...until node is a leaf node
* if node value < 256:
 * output node value, continue
* else:
 * X = node value - 253
 * get b8
 * get b3..8 depending on the value of b8
 * Y = 1..16384 depending on the value of b8 and b3..8
 * output X bytes from the ring buffer at negative offset Y, continue

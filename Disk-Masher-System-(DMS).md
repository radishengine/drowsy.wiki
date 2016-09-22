Reference Code: [xDMS](http://zakalwe.fi/~shd/foss/xdms/) (Andre Rodrigues de la Rocha & Heikki Orsila)

### RLE
* get B1
* if B1 != 0x90:
  * output B1, start again
* get B2
* if B2 = 0x00:
  * output 0x90, start again
* else if B2 = 0xFF:
  * get B4, B5
  * output B3 repeated ((B4 << 8) | B5) times, start again
* else:
  * output B3 repeated B2 times, start again

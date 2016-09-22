Reference Code: [xDMS](http://zakalwe.fi/~shd/foss/xdms/) (Andre Rodrigues de la Rocha & Heikki Orsila)

### RLE
* get B1, if B1 != 0x90:
* * output B1, start again
* get B2, if B2 = 0x00:
* * output B1, start again
* if B2 = 0xFF:
* * get B4, B5
* * output B3 x ((B4 << 8) | B5), start again
* else:
* * output B3 x B2

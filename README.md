# Soldered BQ27441 MicroPython Library

| ![Fuel Gauge BQ27441 Breakout](https://cms.soldered.com/products/333065/media/333065_featured-photo_3281b7.jpg) |
| :--------------------------------------------------------------------------------------------------------------------------------: |
|                       [Fuel Gauge BQ27441 Breakout](https://www.solde.red/333065)                        |

This breakout is built around TI's BQ27441 fuel gauge IC for 1S lithium batteries (4.2V), measuring voltage, state of charge percentage, and remaining capacity in mAh over I2C (default address 0x55). It includes a Qwiic connector plus a JST input for pouch batteries and a quick-connect terminal for other battery sources, and runs at 3.3V or 5V logic. Part of the [Qwiic ecosystem](https://soldered.com/collections/qwiic-ecosystem).

## How to install

---

After [**installing the mpremote package**](https://docs.micropython.org/en/latest/reference/mpremote.html), install the library on your board using the following command:

```sh
  mpremote mip install github:SolderedElectronics/Soldered-BQ27441-MicroPython-Library
```
Or, if you're running a Windows OS:

```sh
  python -m mpremote mip install github:SolderedElectronics/Soldered-BQ27441-MicroPython-Library
```

### Repository Contents

- **bq27441.py** - MicroPython driver class
- **package.json** - mip install manifest
- **/Examples** - basic reading, extended battery configuration, and GPOUT interrupt (battery-low, state-of-charge) examples

### Hardware design

You can find hardware design for this board in the Fuel gauge BQ27441 breakout hardware repository.

### Documentation

Access library documentation [here](https://docs.soldered.com).

### About Soldered

![Soldered Logo](https://raw.githubusercontent.com/SolderedElectronics/Soldered-Generic-Arduino-Library/dev/extras/Soldered-logo-color.png)

At Soldered, we design and manufacture a wide selection of electronic products to help you turn your ideas into acts and bring you one step closer to your final project. Our products are intented for makers and crafted in-house by our experienced team in Osijek, Croatia. We believe that sharing is a crucial element for improvement and innovation, and we work hard to stay connected with all our makers regardless of their skill or experience level. Therefore, all our products are open-source. Finally, we always have your back. If you face any problem concerning either your shopping experience or your electronics project, our team will help you deal with it, offering efficient customer service and cost-free technical support anytime. Some of those might be useful for you:

- [Web Store](https://www.soldered.com/shop)
- [Tutorials & Projects](https://soldered.com/learn)
- [Documentation](https://docs.soldered.com)

### Open-source license

Soldered invests vast amounts of time into hardware & software for these products, which are all open-source. Please support future development by buying one of our products.

Check license details in the LICENSE file. Long story short, use these open-source files for any purpose you want to, as long as you apply the same open-source licence to it and disclose the original source. No warranty - all designs in this repository are distributed in the hope that they will be useful, but without any warranty. They are provided "AS IS", therefore without warranty of any kind, either expressed or implied. The entire quality and performance of what you do with the contents of this repository are your responsibility. In no event, Soldered (TAVU) will be liable for your damages, losses, including any general, special, incidental or consequential damage arising out of the use or inability to use the contents of this repository.

## Have fun!

And thank you from your fellow makers at Soldered Electronics.

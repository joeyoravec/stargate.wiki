[![Stargate](https://img.youtube.com/vi/VA48URKHkq8/0.jpg)](https://www.youtube.com/watch?v=VA48URKHkq8)

# Obtain the parts

- WS2812B LED Rope T6012 1m ([link](https://www.ebay.com/itm/353692399726))
- Arduino MKR Zero ([link](https://www.amazon.com/ARDUINO-MKR-Zero-with-HEADERS/dp/B077NBB23L))
- PCB and Components
  - 1x14 0.100" Header female: [S7047-ND](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PPPC141LFBN-RC/810186)
  - 2x6 0.100" Header male: [S2212EC-06-ND](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PREC006DFAN-RC/2775008)
  - Mini-Fit Jr 5566 4-pos header: [WM2845-ND](https://www.digikey.com/en/products/detail/molex/0039310040/2405400)
  - Mini-Fit Jr 5566 3-pos header: [WM18442-ND](https://www.digikey.com/en/products/detail/molex/0039301039/300075)
  - DIP-8 socket: [A120347-ND](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/1-2199298-2/5022039)
  - Opto Isolator: [6N137](https://www.digikey.com/en/products/detail/vishay-semiconductor-opto-division/6N137A/4071227)
  - Button: [TS02-66-50-BK-160-LCR-D](https://www.digikey.com/en/products/detail/cui-devices/TS02-66-50-BK-160-LCR-D/15634352)
- Machine Wiring Harness
  - Mini-Fit Jr 5557 4-pos receptacle: [WM3701-ND](https://www.digikey.com/en/products/detail/molex/0039012040/61376)
  - Mini-Fit Jr 5557 2-pos receptacle: [WM3700-ND](https://www.digikey.com/en/products/detail/molex/0039012020/61315)
  - Mini-Fit Jr 5559 2-pos plug: [WM3600-ND](https://www.digikey.com/en/products/detail/molex/0039012021/61210)
  - Mini-Fit Jr 5558 crimp pin: [WM2500-ND](https://www.digikey.com/en/products/detail/molex/0039000041/61445)
  - Mini-Fit Jr 5558 crimp socket: [WM2501-ND](https://www.digikey.com/en/products/detail/molex/0039000039/61448)
- LED Wiring Harness
  - Mini-Fit Jr 5557 3-pos receptacle: [WM18434-ND](https://www.digikey.com/en/products/detail/molex/0039014030/300067)
  - JST SM 3 Pin connector ([link](https://www.amazon.com/gp/product/B07GGPQXFC))
- Voltage Regulator
  - [Pololu D36V50F5](https://www.pololu.com/product/4091). The [Pololu D36V28F5](https://www.pololu.com/product/3782) would be fine and cheaper but it's out-of-stock.
  - 2x6 0.100" Header female: [S7074-ND](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PPTC062LFBN-RC/810212)

# Install Library Dependencies

Tools >> Manage Libraries. Install:

- Circular Buffer (1.3.3+)
- FastLED (3.5.0+)

# 3-D Print the Brackets

- https://www.printables.com/model/172047-stargate-led-ring

# PCB

- https://oshpark.com/shared_projects/F5W8gtBw
- https://workspace.circuitmaker.com/Projects/Details/Joey-Oravec-2/Stargate-Adapter

# Troubleshooting

If the Arduino MKR port doesn't show up for programming, double-tap the reset button. This forces the Arudino back into the bootloader.

# References

- [Stargate Pinball Reactive LED Ring Mod/Hack!](https://stacydevino.com/2017/04/stargate-pinball-reactive-led-ring-modhack/)

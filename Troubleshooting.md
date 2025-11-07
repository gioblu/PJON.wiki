Generally, if communication is absent, intermittent or slow, follow through this common list of possible quicks:
  1. If necessary use common ground for each device
  2. Check software pin configuration
  3. Check physical pin wiring connection
  4. Check device id configuration
  5. Check if other tasks are occupying all the available loop time
  6. Check if the packet length passed to `send` is correct
  7. Forgot to call `update()` or `receive()` ? 
  8. Are you calling `update()` and having defined  `#define PJON_MAX_PACKETS 0`?
  9. If using [SoftwareBitBang](https://github.com/gioblu/PJON/tree/master/strategies/SoftwareBitBang) be sure to add a 1-5MΩ pull-down resistor if not present 

If you haven't identified the problem or you are a more advanced user, porting a new device or strategy see the strategy related troubleshooting page.
# adt7420: Surface Temp 2 Click (ADT7422), over I2C

Reads the temperature once a second and prints it. Generate it from `../README.md` (the build
files and the start and end of `main.c`) plus the values below.

| Item | Value |
|---|---|
| Bus | **I2C** on the Click socket (`capi_i2c.h`, `bsp_i2c_cfg`), standard speed |
| Driver | `temperature/adt7420` (header `adt7420.h`) |
| Project and CMake target | `adt7420_click` |
| `module.yml` description | `CAPI application for the Surface Temp 2 Click (ADT7420) using the no-OS-click driver` |
| Banner | `*** adt7420: Surface Temp 2 Click over I2C ***` |

`project.conf` (comments optional):

```
CONFIG_UART=y
CONFIG_I2C=y
```

## Critical code in `src/main.c`

The Click's jumpers set the chip address to 0x48 to 0x4B, so try each one until the driver
initializes. Resolution is 16-bit (0.0078 C per step).

```c
static const uint16_t adt7420_click_i2c_addr[] = {
	ADT7420_ADDRESS(0, 0), ADT7420_ADDRESS(0, 1),
	ADT7420_ADDRESS(1, 0), ADT7420_ADDRESS(1, 1),
};

struct capi_i2c_controller_handle *i2c = NULL;
struct capi_i2c_device dev_i2c = { .speed = CAPI_I2C_SPEED_STANDARD };
struct adt7420_init_param param = {
	.interface_init.i2c_dev = &dev_i2c,
	.resolution_setting = 1,          /* 16-bit */
	.active_device = ID_ADT7420,
};
struct adt7420_dev *adt7420 = NULL;
```

Init, after the banner:

```c
ret = capi_i2c_init(&i2c, &bsp_i2c_cfg);
if (ret) { printf("Click I2C init failed (%d)\r\n", ret); goto halt; }
dev_i2c.controller = i2c;

for (i = 0; i < sizeof(adt7420_click_i2c_addr) / sizeof(adt7420_click_i2c_addr[0]); i++) {
	dev_i2c.address = adt7420_click_i2c_addr[i];
	ret = adt7420_init(&adt7420, param);
	if (!ret)
		break;
	printf("ADT7420 not found at 0x%02x (%d)\r\n", dev_i2c.address, ret);
	adt7420 = NULL;
}
if (!adt7420)
	goto halt;
printf("ADT7420 found at 0x%02x\r\n\r\n", dev_i2c.address);
```

Print loop:

```c
while (1) {
	printf("ADT7420: t = %7.3f C\r\n", adt7420_get_temperature(adt7420));
	capi_wait_ms(1000);
}
```

## Healthy output

```
ADT7420 found at 0x48
ADT7420: t = 24.531 C
```

The first line may be preceded by `not found` lines for addresses that did not answer. An I2C
error `-6` at every address means the Click is not seated or the socket jumper is not on 3-4.

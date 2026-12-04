# adxl367: Accel 22 Click (ADXL367), over SPI

Reads the acceleration once a second and prints x, y and z. Generate it from `../README.md`
(the build files and the start and end of `main.c`) plus the values below.

| Item | Value |
|---|---|
| Bus | **SPI only** on the Click socket (`capi_spi.h`, `bsp_spi_cfg`), 1 MHz, mode 0, chip select SS0. The chip never answers on I2C and the Click has no jumpers |
| Driver | `accel/adxl367` (header `adxl367.h`) |
| Project and CMake target | `adxl367_click` |
| `module.yml` description | `CAPI application for the Accel 22 Click (ADXL367) using the no-OS-click driver` |
| Banner | `*** adxl367: Accel 22 Click over SPI ***` |

`project.conf` (comments optional):

```
CONFIG_UART=y
CONFIG_SPI=y
```

## Critical code in `src/main.c`

The driver returns each axis as an integer part and a fractional part in units of 10^-9. Convert
it for printing:

```c
#define ADXL367_CLICK_SPI_CS	0x1       /* the controller's SS0 */

static float adxl367_val_to_float(const struct adxl367_fractional_val *val)
{
	return (float)val->integer + (float)val->fractional / 1000000000.0f;
}

struct capi_spi_controller_handle *spi = NULL;
struct capi_spi_device dev_spi = {
	.max_speed_hz = 1000000,
	.mode = CAPI_SPI_MODE_0,
	.native_cs = ADXL367_CLICK_SPI_CS,
};
struct adxl367_init_param param = {
	.spi_dev = &dev_spi,
	.id = ADXL367_ID,
	.comm_type = ADXL367_SPI_COMM,
};
struct adxl367_dev *adxl367 = NULL;
struct adxl367_fractional_val x, y, z;
```

Despite its name, `adxl367_get_g_xyz()` returns m/s^2 (a Click lying flat reads z of about 9.7).

Init, after the banner. The chip must be put in measure mode, or it reports nothing:

```c
ret = capi_spi_init(&spi, &bsp_spi_cfg);
if (ret) { printf("Click SPI init failed (%d)\r\n", ret); goto halt; }
dev_spi.controller = spi;

ret = adxl367_init(&adxl367, param);
if (!ret)
	ret = adxl367_set_range(adxl367, ADXL367_2G_RANGE);
if (!ret)
	ret = adxl367_set_power_mode(adxl367, ADXL367_OP_MEASURE);
if (ret) { printf("ADXL367 setup failed on the Click SPI (%d)\r\n", ret); goto halt; }
printf("ADXL367 found on the Click SPI\r\n\r\n");
```

Print loop:

```c
while (1) {
	ret = adxl367_get_g_xyz(adxl367, &x, &y, &z);
	if (ret)
		printf("ADXL367: read failed (%d)\r\n", ret);
	else
		printf("ADXL367: x = %6.3f m/s^2, y = %6.3f m/s^2, z = %6.3f m/s^2\r\n",
		       adxl367_val_to_float(&x), adxl367_val_to_float(&y),
		       adxl367_val_to_float(&z));
	capi_wait_ms(1000);
}
```

## Healthy output

With the Click lying flat:

```
ADXL367 found on the Click SPI
ADXL367: x =  0.100 m/s^2, y =  0.100 m/s^2, z =  9.660 m/s^2
```

Setup error `-19` on the DK-B1 usually means the Click is not seated (some pins outside the
socket holes). `-19` on the DK-E8 means capi-alif is older than `c2f3f20`.

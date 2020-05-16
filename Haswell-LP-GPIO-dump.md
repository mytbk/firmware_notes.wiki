- conf0 & 1 == 0: LP_GPIO_NATIVE
- (conf0 >> 2) & 1 == 0 (GPIO output)
  - (conf0 >> 30) & 1 == 0: LP_GPIO_OUT_LOW
  - ................. == 1: LP_GPIO_OUT_HIGH
- (conf1 >> 2) & 1 == 1: LP_GPIO_UNUSED
- (conf0 >> 3) & 1 == 1 (invert)
  - (GPIO_OWN[set] >> bit) & 1 == 0 (ACPI driver)
    - (GPI_ROUT[set] >> bit) & 1 == 0: LP_GPIO_ACPI_SCI
    - .......................... == 1: LP_GPIO_ACPI_SMI
  - otherwise LP_GPIO_INPUT_INVERT
- (GPIO_IRQ_IE[set] >> bit) & 1 == 1 (IRQ enable)
  - (conf0 >> 4) & 1 == 0: LP_GPIO_IRQ_EDGE
  - ................ == 1: LP_GPIO_IRQ_LEVEL

- if (GPIPIRQ2IOXAPIC >> i) & 1 == 1 && lp_gpio_to_pirq(gpio) == i, then gpio is LP_GPIO_PIRQ
- otherwise gpio is LP_GPIO_INPUT

comments: there's no blink and reset select register support

C code:
```C
#include <stdio.h>
#include <stdint.h>

static int lp_gpio_to_pirq(int gpio)
{
	switch (gpio) {
	case 8:  return 0;	/* PIRQI */
	case 9:  return 1;	/* PIRQJ */
	case 10: return 2;	/* PIRQK */
	case 13: return 3;	/* PIRQL */
	case 14: return 4;	/* PIRQM */
	case 45: return 5;	/* PIRQN */
	case 46: return 6;	/* PIRQO */
	case 47: return 7;	/* PIRQP */
	case 48: return 8;	/* PIRQQ */
	case 49: return 9;	/* PIRQR */
	case 50: return 10;	/* PIRQS */
	case 51: return 11;	/* PIRQT */
	case 52: return 12;	/* PIRQU */
	case 53: return 13;	/* PIRQV */
	case 54: return 14;	/* PIRQW */
	case 55: return 15;	/* PIRQX */
	default: return -1;
	};
}

int main()
{
	uint8_t gb[0x400];

	FILE *fp = fopen("gpio.log", "r");
	if (!fp) {
		fprintf(stderr, "error open gpio.log!\n");
		return 1;
	}
	char line[100];
	while (fgets(line, 100, fp)) {
		uint32_t addr, val;
		if (sscanf(line, "0x%x: 0x%x", &addr, &val) != 2)
			break;
		*(uint32_t*)(gb + addr) = val;
	}
	fclose(fp);

	for (int gpio = 0; gpio <= 94; gpio++) {
		uint32_t conf0 = *(uint32_t*)&gb[0x100 + gpio * 8];
		if ((conf0 & 1) == 0) {
			printf("LP_GPIO_NATIVE, /* %d: NATIVE */\n", gpio);
			continue;
		}
		if (((conf0 >> 2) & 1) == 0) {
			const char *lvl = ((conf0 >> 30) & 1)? "HIGH":"LOW";
			printf("LP_GPIO_OUT_%s, /* %d: OUTPUT %s */\n", lvl, gpio, lvl);
			continue;
		}
		uint32_t conf1 = *(uint32_t*)&gb[0x104 + gpio * 8];
		if (((conf1 >> 2) & 1) == 1) { /* sensing disable */
			printf("LP_GPIO_UNUSED, /* %d: UNUSED */\n", gpio);
			continue;
		}
		int set = gpio / 32;
		int bit = gpio % 32;
		if (((conf0 >> 3) & 1) == 1) { /* invert => input invert/SMI/SCI */
			int own = ((*(uint32_t*)&gb[set * 4]) >> bit) & 1;
			if (!own) {
				int route = ((*(uint32_t*)&gb[0x30 + set * 4]) >> bit) & 1;
				const char *acpi_int = route?"SMI":"SCI";
				printf("LP_GPIO_ACPI_%s, /* %d: ACPI %s */\n", acpi_int, gpio, acpi_int);
				continue;
			}
			printf("LP_GPIO_INVERT, /* %d: INVERT */\n", gpio);
			continue;
		}
		int irq_ie = ((*(uint32_t*)&gb[0x90 + set * 4]) >> bit) & 1;
		if (irq_ie) {
			const char *lvl = ((conf0 >> 4) & 1)?"LEVEL":"EDGE";
			printf("LP_GPIO_IRQ_%s, /* %d: IRQ %s */\n", lvl, gpio, lvl);
			continue;
		}
		int pirq = lp_gpio_to_pirq(gpio);
		if (pirq >= 0) {
			int irqen = ((*(uint16_t*)&gb[0x10]) >> pirq) & 1;
			if (irqen) {
				printf("LP_GPIO_PIRQ, /* %d: PIRQ */\n", gpio);
				continue;
			}
		}
		/* default is INPUT */
		printf("LP_GPIO_INPUT, /* %d: INPUT */\n", gpio);
	}
}
```
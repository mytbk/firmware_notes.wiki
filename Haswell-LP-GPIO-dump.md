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
# YTM32B1LE1x 各封装PINMUX表（按引脚编号排序）

**文档说明**：本文档为YTM32B1LE1x芯片各封装的PINMUX表，每个封装按引脚编号1~N排序，方便硬件设计和审查使用。

**原始文档**：YTM32B1LE1x_PINMUX_V1.0.md

---

## 1. TSSOP-20 封装

| PIN | NAME | Default Function | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 | Default State |
|-----|------|------------------|------|------|------|------|------|------|------|------|---------------|
| 1 | PTA_5 | RCU_RESET_b |  | PTA_5 |  | TCLK_IN1 |  |  |  | RCU_RESET_b | Pull Up Input |
| 2 | PTA_4 | SWD_IO |  | PTA_4 |  |  | ACMP0_OUT |  |  | SWD_IO | Pull Up Input |
| 3 | PTE_5 |  |  | PTE_5 | TCLK_IN2 |  | eTMR0_CH1 | CAN0_TX |  |  | Tri-State Input |
| 4 | PTE_4 |  |  | PTE_4 | CLKOUT |  | eTMR0_CH0 | CAN0_RX |  |  | Tri-State Input |
| 5 | VDD | VDD | VDD |  |  |  |  |  |  |  | VDD |
| 6 | VSS | VSS | VSS |  |  |  |  |  |  |  | VSS |
| 7 | PTB_7 | EXTAL | EXTAL | PTB_7 | I2C0_SCL |  | UART0_TX | SPI1_PCS3 |  | TMU_OUT2 | Tri-State Input |
| 8 | PTB_6 | XTAL | XTAL | PTB_6 | I2C0_SDA |  | UART0_RX | SPI1_PCS2 |  | TMU_OUT1 | Tri-State Input |
| 9 | PTB_4 |  |  | PTB_4 | MPWM0_CH4 | SPI0_SOUT |  |  | TMU_IN1 | SPI1_PCS2 | Tri-State Input |
| 10 | PTB_3 | ADC0_SE7 | ADC0_SE7 | PTB_3 | eTMR0_CH1 | SPI0_SIN | eTMR0_QD_PHA |  | TMU_IN2 |  | Tri-State Input |
| 11 | PTB_2 | ADC0_SE6 | ADC0_SE6 | PTB_2 | eTMR0_CH0 | SPI0_SCK | eTMR0_QD_PHB |  | TMU_IN3 |  | Tri-State Input |
| 12 | PTB_1 | ADC0_SE5 | ADC0_SE5 | PTB_1 | UART0_TX | SPI0_SOUT | TCLK_IN0 | CAN0_TX |  |  | Tri-State Input |
| 13 | PTB_0 | ADC0_SE4 | ADC0_SE4 | PTB_0 | UART0_RX | SPI0_PCS0 | LPTMR0_ALT3 | CAN0_RX |  |  | Tri-State Input |
| 14 | PTC_8 | DAC0_OUT | DAC0_OUT | PTC_8 | UART1_RX | eTMR0_FLT0 |  |  | UART0_CTS |  | Tri-State Input |
| 15 | PTD_3 | ADC0_SE2 | ADC0_SE2 | PTD_3 |  | SPI1_PCS0 | I2C0_SCL | MPWM0_CH0 | TMU_IN4 | CORE_NMI_b | Tri-State Input |
| 16 | PTA_3 | ADC0_SE8/ACMP0_IN7 | ADC0_SE8/ACMP0_IN7 | PTA_3 | MPWM0_CH0 | I2C0_SCL | SPI1_SCK |  | UART0_TX |  | Tri-State Input |
| 17 | PTA_2 |  |  | PTA_2 | MPWM0_CH1 | I2C0_SDA | SPI1_SIN |  | UART0_RX |  | Tri-State Input |
| 18 | PTA_1 | ADC0_SE1/ACMP0_IN1 | ADC0_SE1/ACMP0_IN1 | PTA_1 | eTMR0_CH1 |  | SPI1_SOUT | eTMR0_QD_PHA | UART0_RTS | TMU_OUT0 | Tri-State Input |
| 19 | PTA_0 | ADC0_SE0/ACMP0_IN0 | ADC0_SE0/ACMP0_IN0 | PTA_0 | eTMR0_CH0 |  | SPI1_PCS0 |  | UART0_CTS | TMU_OUT3 | Tri-State Input |
| 20 | PTC_4 | SWD_CLK | ACMP0_IN2 | PTC_4 | eTMR0_CH0 |  |  |  | eTMR0_QD_PHB | SWD_CLK | Pull Down Input |

---

## 2. 32QFN 封装

| PIN | NAME | Default Function | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 | Default State |
|-----|------|------------------|------|------|------|------|------|------|------|------|---------------|
| 1 | PTE_5 |  |  | PTE_5 | TCLK_IN2 |  | eTMR0_CH1 | CAN0_TX |  |  | Tri-State Input |
| 2 | PTE_4 |  |  | PTE_4 | CLKOUT |  | eTMR0_CH0 | CAN0_RX |  |  | Tri-State Input |
| 3 | VDD | VDD | VDD |  |  |  |  |  |  |  | VDD |
| 4 | VSS | VSS | VSS |  |  |  |  |  |  |  | VSS |
| 5 | PTB_7 | EXTAL | EXTAL | PTB_7 | I2C0_SCL |  | UART0_TX | SPI1_PCS3 |  | TMU_OUT2 | Tri-State Input |
| 6 | PTB_6 | XTAL | XTAL | PTB_6 | I2C0_SDA |  | UART0_RX | SPI1_PCS2 |  | TMU_OUT1 | Tri-State Input |
| 7 | PTD_16 |  |  | PTD_16 | MPWM0_CH1 |  | SPI0_SIN | ACMP0_ACTIVE |  |  | Tri-State Input |
| 8 | PTD_15 |  |  | PTD_15 | MPWM0_CH0 |  | SPI0_SCK |  |  |  | Tri-State Input |
| 9 | PTE_8 | ACMP0_IN3 | ACMP0_IN3 | PTE_8 | MPWM0_CH6 |  |  |  |  |  | Tri-State Input |
| 10 | PTB_5 |  |  | PTB_5 | MPWM0_CH5 | SPI0_PCS1 | SPI0_PCS0 | CLKOUT | TMU_IN0 | SPI1_PCS3 | Tri-State Input |
| 11 | PTB_4 |  |  | PTB_4 | MPWM0_CH4 | SPI0_SOUT |  |  | TMU_IN1 | SPI1_PCS2 | Tri-State Input |
| 12 | PTC_3 | ADC0_SE11/ACMP0_IN4 | ADC0_SE11/ACMP0_IN4 | PTC_3 | MPWM0_CH3 | CAN0_TX | UART0_TX |  |  |  | Tri-State Input |
| 13 | PTC_2 | ADC0_SE10/ACMP0_IN5 | ADC0_SE10/ACMP0_IN5 | PTC_2 | MPWM0_CH2 | CAN0_RX | UART0_RX |  |  |  | Tri-State Input |
| 14 | PTD_5 | ADC0_SE15 | ADC0_SE15 | PTD_5 |  | LPTMR0_ALT2 |  |  | TMU_IN7 |  | Tri-State Input |
| 15 | PTB_3 | ADC0_SE7 | ADC0_SE7 | PTB_3 | eTMR0_CH1 | SPI0_SIN | eTMR0_QD_PHA |  | TMU_IN2 |  | Tri-State Input |
| 16 | PTB_2 | ADC0_SE6 | ADC0_SE6 | PTB_2 | eTMR0_CH0 | SPI0_SCK | eTMR0_QD_PHB |  | TMU_IN3 |  | Tri-State Input |
| 17 | PTB_1 | ADC0_SE5 | ADC0_SE5 | PTB_1 | UART0_TX | SPI0_SOUT | TCLK_IN0 | CAN0_TX |  |  | Tri-State Input |
| 18 | PTB_0 | ADC0_SE4 | ADC0_SE4 | PTB_0 | UART0_RX | SPI0_PCS0 | LPTMR0_ALT3 | CAN0_RX |  |  | Tri-State Input |
| 19 | PTA_7 | ADC0_SE3 | ADC0_SE3 | PTA_7 |  |  |  |  | UART0_RTS |  | Tri-State Input |
| 20 | VSS | VSS | VSS |  |  |  |  |  |  |  | VSS |
| 21 | VDD | VDD | VDD |  |  |  |  |  |  |  | VDD |
| 22 | PTD_3 | ADC0_SE2 | ADC0_SE2 | PTD_3 |  | SPI1_PCS0 | I2C0_SCL | MPWM0_CH0 | TMU_IN4 | CORE_NMI_b | Tri-State Input |
| 23 | PTA_3 | ADC0_SE8/ACMP0_IN7 | ADC0_SE8/ACMP0_IN7 | PTA_3 | MPWM0_CH0 | I2C0_SCL | SPI1_SCK |  | UART0_TX |  | Tri-State Input |
| 24 | PTA_2 |  |  | PTA_2 | MPWM0_CH1 | I2C0_SDA | SPI1_SIN |  | UART0_RX |  | Tri-State Input |
| 25 | PTA_1 | ADC0_SE1/ACMP0_IN1 | ADC0_SE1/ACMP0_IN1 | PTA_1 | eTMR0_CH1 |  | SPI1_SOUT | eTMR0_QD_PHA | UART0_RTS | TMU_OUT0 | Tri-State Input |
| 26 | PTA_0 | ADC0_SE0/ACMP0_IN0 | ADC0_SE0/ACMP0_IN0 | PTA_0 | eTMR0_CH0 |  | SPI1_PCS0 |  | UART0_CTS | TMU_OUT3 | Tri-State Input |
| 27 | PTA_11 |  |  | PTA_11 | eTMR0_CH5 | SPI0_PCS3 | I2C0_SCL | ACMP0_ACTIVE |  |  | Tri-State Input |
| 28 | PTA_10 |  |  | PTA_10 | eTMR0_CH4 | SPI0_PCS2 | I2C0_SDA |  |  |  | Tri-State Input |
| 29 | PTC_5 |  |  | PTC_5 | MPWM0_CH0 |  | eTMR0_CH1 |  |  |  | Tri-State Input |
| 30 | PTC_4 | SWD_CLK | ACMP0_IN2 | PTC_4 | eTMR0_CH0 |  |  |  | eTMR0_QD_PHB | SWD_CLK | Pull Down Input |
| 31 | PTA_5 | RCU_RESET_b |  | PTA_5 |  | TCLK_IN1 |  |  |  | RCU_RESET_b | Pull Up Input |
| 32 | PTA_4 | SWD_IO |  | PTA_4 |  |  | ACMP0_OUT |  |  | SWD_IO | Pull Up Input |

---

## 3. 48LQFP 封装

| PIN | NAME | Default Function | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 | Default State |
|-----|------|------------------|------|------|------|------|------|------|------|------|---------------|
| 1 | PTD_1 |  |  | PTD_1 | MPWM0_CH3 | SPI1_SIN |  | I2C0_SCL |  | TMU_OUT2 | Tri-State Input |
| 2 | PTD_0 |  |  | PTD_0 | MPWM0_CH2 | SPI1_SCK |  | I2C0_SDA |  | TMU_OUT1 | Tri-State Input |
| 3 | PTE_5 |  |  | PTE_5 | TCLK_IN2 |  | eTMR0_CH1 | CAN0_TX |  |  | Tri-State Input |
| 4 | PTE_4 |  |  | PTE_4 | CLKOUT |  | eTMR0_CH0 | CAN0_RX |  |  | Tri-State Input |
| 5 | VDD | VDD | VDD |  |  |  |  |  |  |  | VDD |
| 6 | VDDA | VDDA | VDDA |  |  |  |  |  |  |  | VDDA |
| 7 | VSS | VSS | VSS |  |  |  |  |  |  |  | VSS |
| 8 | PTB_7 | EXTAL | EXTAL | PTB_7 | I2C0_SCL |  | UART0_TX | SPI1_PCS3 |  | TMU_OUT2 | Tri-State Input |
| 9 | PTB_6 | XTAL | XTAL | PTB_6 | I2C0_SDA |  | UART0_RX | SPI1_PCS2 |  | TMU_OUT1 | Tri-State Input |
| 10 | PTD_16 |  |  | PTD_16 | MPWM0_CH1 |  | SPI0_SIN | ACMP0_ACTIVE |  |  | Tri-State Input |
| 11 | PTD_15 |  |  | PTD_15 | MPWM0_CH0 |  | SPI0_SCK |  |  |  | Tri-State Input |
| 12 | PTE_9 |  |  | PTE_9 | MPWM0_CH7 | SPI1_SCK |  |  |  |  | Tri-State Input |
| 13 | PTE_8 | ACMP0_IN3 | ACMP0_IN3 | PTE_8 | MPWM0_CH6 |  |  |  |  |  | Tri-State Input |
| 14 | PTB_5 |  |  | PTB_5 | MPWM0_CH5 | SPI0_PCS1 | SPI0_PCS0 | CLKOUT | TMU_IN0 | SPI1_PCS3 | Tri-State Input |
| 15 | PTB_4 |  |  | PTB_4 | MPWM0_CH4 | SPI0_SOUT |  |  | TMU_IN1 | SPI1_PCS2 | Tri-State Input |
| 16 | PTC_3 | ADC0_SE11/ACMP0_IN4 | ADC0_SE11/ACMP0_IN4 | PTC_3 | MPWM0_CH3 | CAN0_TX | UART0_TX |  |  |  | Tri-State Input |
| 17 | PTC_2 | ADC0_SE10/ACMP0_IN5 | ADC0_SE10/ACMP0_IN5 | PTC_2 | MPWM0_CH2 | CAN0_RX | UART0_RX |  |  |  | Tri-State Input |
| 18 | PTD_5 | ADC0_SE15 | ADC0_SE15 | PTD_5 |  | LPTMR0_ALT2 |  |  | TMU_IN7 |  | Tri-State Input |
| 19 | PTC_1 | ADC0_SE9 | ADC0_SE9 | PTC_1 | MPWM0_CH1 | SPI0_SOUT | SPI0_SIN |  | eTMR0_CH7 |  | Tri-State Input |
| 20 | PTC_16 | ADC0_SE14 | ADC0_SE14 | PTC_16 | eTMR0_FLT2 |  | SPI0_SCK |  |  |  | Tri-State Input |
| 21 | PTC_15 | ADC0_SE13 | ADC0_SE13 | PTC_15 | eTMR0_CH3 | SPI0_SCK | SPI0_SOUT |  | TMU_IN8 |  | Tri-State Input |
| 22 | PTC_14 | ADC0_SE12 | ADC0_SE12 | PTC_14 | eTMR0_CH2 |  | SPI0_PCS0 |  | TMU_IN9 |  | Tri-State Input |
| 23 | PTB_3 | ADC0_SE7 | ADC0_SE7 | PTB_3 | eTMR0_CH1 | SPI0_SIN | eTMR0_QD_PHA |  | TMU_IN2 |  | Tri-State Input |
| 24 | PTB_2 | ADC0_SE6 | ADC0_SE6 | PTB_2 | eTMR0_CH0 | SPI0_SCK | eTMR0_QD_PHB |  | TMU_IN3 |  | Tri-State Input |
| 25 | PTB_1 | ADC0_SE5 | ADC0_SE5 | PTB_1 | UART0_TX | SPI0_SOUT | TCLK_IN0 | CAN0_TX |  |  | Tri-State Input |
| 26 | PTB_0 | ADC0_SE4 | ADC0_SE4 | PTB_0 | UART0_RX | SPI0_PCS0 | LPTMR0_ALT3 | CAN0_RX |  |  | Tri-State Input |
| 27 | PTC_9 |  |  | PTC_9 | UART1_TX | eTMR0_FLT1 |  |  | UART0_RTS |  | Tri-State Input |
| 28 | PTC_8 | DAC0_OUT | DAC0_OUT | PTC_8 | UART1_RX | eTMR0_FLT0 |  |  | UART0_CTS |  | Tri-State Input |
| 29 | PTA_7 | ADC0_SE3 | ADC0_SE3 | PTA_7 |  |  |  |  | UART0_RTS |  | Tri-State Input |
| 30 | VSS | VSS | VSS |  |  |  |  |  |  |  | VSS |
| 31 | VDD | VDD | VDD |  |  |  |  |  |  |  | VDD |
| 32 | PTB_13 |  |  | PTB_13 | MPWM0_CH1 |  |  |  | UART0_CTS |  | Tri-State Input |
| 33 | PTD_3 | ADC0_SE2 | ADC0_SE2 | PTD_3 |  | SPI1_PCS0 | I2C0_SCL | MPWM0_CH0 | TMU_IN4 | CORE_NMI_b | Tri-State Input |
| 34 | PTD_2 | ACMP0_IN6 | ACMP0_IN6 | PTD_2 |  | SPI1_SOUT | I2C0_SDA | MPWM0_CH1 | TMU_IN5 |  | Tri-State Input |
| 35 | PTA_3 | ADC0_SE8/ACMP0_IN7 | ADC0_SE8/ACMP0_IN7 | PTA_3 | MPWM0_CH0 | I2C0_SCL | SPI1_SCK |  | UART0_TX |  | Tri-State Input |
| 36 | PTA_2 |  |  | PTA_2 | MPWM0_CH1 | I2C0_SDA | SPI1_SIN |  | UART0_RX |  | Tri-State Input |
| 37 | PTA_1 | ADC0_SE1/ACMP0_IN1 | ADC0_SE1/ACMP0_IN1 | PTA_1 | eTMR0_CH1 |  | SPI1_SOUT | eTMR0_QD_PHA | UART0_RTS | TMU_OUT0 | Tri-State Input |
| 38 | PTA_0 | ADC0_SE0/ACMP0_IN0 | ADC0_SE0/ACMP0_IN0 | PTA_0 | eTMR0_CH0 |  | SPI1_PCS0 |  | UART0_CTS | TMU_OUT3 | Tri-State Input |
| 39 | PTC_7 |  |  | PTC_7 | UART1_TX |  | SPI1_PCS1 | CAN0_TX | eTMR0_QD_PHA |  | Tri-State Input |
| 40 | PTC_6 |  |  | PTC_6 | UART1_RX |  |  | CAN0_RX | eTMR0_QD_PHB |  | Tri-State Input |
| 41 | PTA_13 |  |  | PTA_13 | eTMR0_CH7 |  | SPI0_PCS3 | UART1_TX |  |  | Tri-State Input |
| 42 | PTA_12 |  |  | PTA_12 | eTMR0_CH6 |  | SPI0_PCS2 | UART1_RX |  |  | Tri-State Input |
| 43 | PTA_11 |  |  | PTA_11 | eTMR0_CH5 | SPI0_PCS3 | I2C0_SCL | ACMP0_ACTIVE |  |  | Tri-State Input |
| 44 | PTA_10 |  |  | PTA_10 | eTMR0_CH4 | SPI0_PCS2 | I2C0_SDA |  |  |  | Tri-State Input |
| 45 | PTC_5 |  |  | PTC_5 | MPWM0_CH0 |  | eTMR0_CH1 |  |  |  | Tri-State Input |
| 46 | PTC_4 | SWD_CLK | ACMP0_IN2 | PTC_4 | eTMR0_CH0 |  |  |  | eTMR0_QD_PHB | SWD_CLK | Pull Down Input |
| 47 | PTA_5 | RCU_RESET_b |  | PTA_5 |  | TCLK_IN1 |  |  |  | RCU_RESET_b | Pull Up Input |
| 48 | PTA_4 | SWD_IO |  | PTA_4 |  |  | ACMP0_OUT |  |  | SWD_IO | Pull Up Input |

---

## 4. 48QFN 封装

| PIN | NAME | Default Function | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 | Default State |
|-----|------|------------------|------|------|------|------|------|------|------|------|---------------|
| 1 | PTD_1 |  |  | PTD_1 | MPWM0_CH3 | SPI1_SIN |  | I2C0_SCL |  | TMU_OUT2 | Tri-State Input |
| 2 | PTD_0 |  |  | PTD_0 | MPWM0_CH2 | SPI1_SCK |  | I2C0_SDA |  | TMU_OUT1 | Tri-State Input |
| 3 | PTE_5 |  |  | PTE_5 | TCLK_IN2 |  | eTMR0_CH1 | CAN0_TX |  |  | Tri-State Input |
| 4 | PTE_4 |  |  | PTE_4 | CLKOUT |  | eTMR0_CH0 | CAN0_RX |  |  | Tri-State Input |
| 5 | VDD | VDD | VDD |  |  |  |  |  |  |  | VDD |
| 6 | VDDA | VDDA | VDDA |  |  |  |  |  |  |  | VDDA |
| 7 | VSS | VSS | VSS |  |  |  |  |  |  |  | VSS |
| 8 | PTB_7 | EXTAL | EXTAL | PTB_7 | I2C0_SCL |  | UART0_TX | SPI1_PCS3 |  | TMU_OUT2 | Tri-State Input |
| 9 | PTB_6 | XTAL | XTAL | PTB_6 | I2C0_SDA |  | UART0_RX | SPI1_PCS2 |  | TMU_OUT1 | Tri-State Input |
| 10 | PTD_16 |  |  | PTD_16 | MPWM0_CH1 |  | SPI0_SIN | ACMP0_ACTIVE |  |  | Tri-State Input |
| 11 | PTD_15 |  |  | PTD_15 | MPWM0_CH0 |  | SPI0_SCK |  |  |  | Tri-State Input |
| 12 | PTE_9 |  |  | PTE_9 | MPWM0_CH7 | SPI1_SCK |  |  |  |  | Tri-State Input |
| 13 | PTE_8 | ACMP0_IN3 | ACMP0_IN3 | PTE_8 | MPWM0_CH6 |  |  |  |  |  | Tri-State Input |
| 14 | PTB_5 |  |  | PTB_5 | MPWM0_CH5 | SPI0_PCS1 | SPI0_PCS0 | CLKOUT | TMU_IN0 | SPI1_PCS3 | Tri-State Input |
| 15 | PTB_4 |  |  | PTB_4 | MPWM0_CH4 | SPI0_SOUT |  |  | TMU_IN1 | SPI1_PCS2 | Tri-State Input |
| 16 | PTC_3 | ADC0_SE11/ACMP0_IN4 | ADC0_SE11/ACMP0_IN4 | PTC_3 | MPWM0_CH3 | CAN0_TX | UART0_TX |  |  |  | Tri-State Input |
| 17 | PTC_2 | ADC0_SE10/ACMP0_IN5 | ADC0_SE10/ACMP0_IN5 | PTC_2 | MPWM0_CH2 | CAN0_RX | UART0_RX |  |  |  | Tri-State Input |
| 18 | PTD_5 | ADC0_SE15 | ADC0_SE15 | PTD_5 |  | LPTMR0_ALT2 |  |  | TMU_IN7 |  | Tri-State Input |
| 19 | PTC_1 | ADC0_SE9 | ADC0_SE9 | PTC_1 | MPWM0_CH1 | SPI0_SOUT | SPI0_SIN |  | eTMR0_CH7 |  | Tri-State Input |
| 20 | PTC_16 | ADC0_SE14 | ADC0_SE14 | PTC_16 | eTMR0_FLT2 |  | SPI0_SCK |  |  |  | Tri-State Input |
| 21 | PTC_15 | ADC0_SE13 | ADC0_SE13 | PTC_15 | eTMR0_CH3 | SPI0_SCK | SPI0_SOUT |  | TMU_IN8 |  | Tri-State Input |
| 22 | PTC_14 | ADC0_SE12 | ADC0_SE12 | PTC_14 | eTMR0_CH2 |  | SPI0_PCS0 |  | TMU_IN9 |  | Tri-State Input |
| 23 | PTB_3 | ADC0_SE7 | ADC0_SE7 | PTB_3 | eTMR0_CH1 | SPI0_SIN | eTMR0_QD_PHA |  | TMU_IN2 |  | Tri-State Input |
| 24 | PTB_2 | ADC0_SE6 | ADC0_SE6 | PTB_2 | eTMR0_CH0 | SPI0_SCK | eTMR0_QD_PHB |  | TMU_IN3 |  | Tri-State Input |
| 25 | PTB_1 | ADC0_SE5 | ADC0_SE5 | PTB_1 | UART0_TX | SPI0_SOUT | TCLK_IN0 | CAN0_TX |  |  | Tri-State Input |
| 26 | PTB_0 | ADC0_SE4 | ADC0_SE4 | PTB_0 | UART0_RX | SPI0_PCS0 | LPTMR0_ALT3 | CAN0_RX |  |  | Tri-State Input |
| 27 | PTC_9 |  |  | PTC_9 | UART1_TX | eTMR0_FLT1 |  |  | UART0_RTS |  | Tri-State Input |
| 28 | PTC_8 | DAC0_OUT | DAC0_OUT | PTC_8 | UART1_RX | eTMR0_FLT0 |  |  | UART0_CTS |  | Tri-State Input |
| 29 | PTA_7 | ADC0_SE3 | ADC0_SE3 | PTA_7 |  |  |  |  | UART0_RTS |  | Tri-State Input |
| 30 | VSS | VSS | VSS |  |  |  |  |  |  |  | VSS |
| 31 | VDD | VDD | VDD |  |  |  |  |  |  |  | VDD |
| 32 | PTB_13 |  |  | PTB_13 | MPWM0_CH1 |  |  |  | UART0_CTS |  | Tri-State Input |
| 33 | PTD_3 | ADC0_SE2 | ADC0_SE2 | PTD_3 |  | SPI1_PCS0 | I2C0_SCL | MPWM0_CH0 | TMU_IN4 | CORE_NMI_b | Tri-State Input |
| 34 | PTD_2 | ACMP0_IN6 | ACMP0_IN6 | PTD_2 |  | SPI1_SOUT | I2C0_SDA | MPWM0_CH1 | TMU_IN5 |  | Tri-State Input |
| 35 | PTA_3 | ADC0_SE8/ACMP0_IN7 | ADC0_SE8/ACMP0_IN7 | PTA_3 | MPWM0_CH0 | I2C0_SCL | SPI1_SCK |  | UART0_TX |  | Tri-State Input |
| 36 | PTA_2 |  |  | PTA_2 | MPWM0_CH1 | I2C0_SDA | SPI1_SIN |  | UART0_RX |  | Tri-State Input |
| 37 | PTA_1 | ADC0_SE1/ACMP0_IN1 | ADC0_SE1/ACMP0_IN1 | PTA_1 | eTMR0_CH1 |  | SPI1_SOUT | eTMR0_QD_PHA | UART0_RTS | TMU_OUT0 | Tri-State Input |
| 38 | PTA_0 | ADC0_SE0/ACMP0_IN0 | ADC0_SE0/ACMP0_IN0 | PTA_0 | eTMR0_CH0 |  | SPI1_PCS0 |  | UART0_CTS | TMU_OUT3 | Tri-State Input |
| 39 | PTC_7 |  |  | PTC_7 | UART1_TX |  | SPI1_PCS1 | CAN0_TX | eTMR0_QD_PHA |  | Tri-State Input |
| 40 | PTC_6 |  |  | PTC_6 | UART1_RX |  |  | CAN0_RX | eTMR0_QD_PHB |  | Tri-State Input |
| 41 | PTA_13 |  |  | PTA_13 | eTMR0_CH7 |  | SPI0_PCS3 | UART1_TX |  |  | Tri-State Input |
| 42 | PTA_12 |  |  | PTA_12 | eTMR0_CH6 |  | SPI0_PCS2 | UART1_RX |  |  | Tri-State Input |
| 43 | PTA_11 |  |  | PTA_11 | eTMR0_CH5 | SPI0_PCS3 | I2C0_SCL | ACMP0_ACTIVE |  |  | Tri-State Input |
| 44 | PTA_10 |  |  | PTA_10 | eTMR0_CH4 | SPI0_PCS2 | I2C0_SDA |  |  |  | Tri-State Input |
| 45 | PTC_5 |  |  | PTC_5 | MPWM0_CH0 |  | eTMR0_CH1 |  |  |  | Tri-State Input |
| 46 | PTC_4 | SWD_CLK | ACMP0_IN2 | PTC_4 | eTMR0_CH0 |  |  |  | eTMR0_QD_PHB | SWD_CLK | Pull Down Input |
| 47 | PTA_5 | RCU_RESET_b |  | PTA_5 |  | TCLK_IN1 |  |  |  | RCU_RESET_b | Pull Up Input |
| 48 | PTA_4 | SWD_IO |  | PTA_4 |  |  | ACMP0_OUT |  |  | SWD_IO | Pull Up Input |

---

## 附录：封装引脚数对照

| 封装 | 引脚数 | VDD/VSS引脚对 | OSC引脚 | 调试接口引脚 |
|------|--------|---------------|---------|-------------|
| TSSOP-20 | 20 | PIN5/PIN6 | PIN7(EXTAL)/PIN8(XTAL) | PIN1(RST)/PIN2(SWD_IO)/PIN20(SWD_CLK) |
| 32QFN | 32 | PIN3/PIN4, PIN20/PIN21 | PIN5(EXTAL)/PIN6(XTAL) | PIN31(RST)/PIN32(SWD_IO)/PIN30(SWD_CLK) |
| 48LQFP | 48 | PIN5/PIN7, PIN30/PIN31 | PIN8(EXTAL)/PIN9(XTAL) | PIN47(RST)/PIN48(SWD_IO)/PIN46(SWD_CLK) |
| 48QFN | 48 | PIN5/PIN7, PIN30/PIN31 | PIN8(EXTAL)/PIN9(XTAL) | PIN47(RST)/PIN48(SWD_IO)/PIN46(SWD_CLK) |

---

## 版本信息

| Version | Author | Description |
|---------|--------|-------------|
| V1.0 | Auto-generated | 基于YTM32B1LE1x_PINMUX_V1.0生成，按引脚编号排序 |

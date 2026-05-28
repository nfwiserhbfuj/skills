# YTM32B1MC0x 各封装PINMUX表（按引脚编号排序）

**文档说明**：本文档为YTM32B1MC0x芯片各封装的PINMUX表，每个封装按引脚编号1~N排序，方便硬件设计和审查使用。

**原始文档**：YTM32B1MC0x_PINMUX_V1.0.md

**支持封装**：48LQFP、64LQFP

---

## 1. 48LQFP 封装

| PIN | NAME | Default Function | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 | Default State |
|:---:|:-----|:-----------------|:-----|:-----|:-----|:-----|:-----|:-----|:-----|:-----|:-------------|
| 1 | PTD_1 | PTD_1 | - | PTD_1 | eTMR0_CH3 | SPI1_SIN | MPWM0_CH1 | I2C1_SCL | - | TMU_OUT2 | GPIO |
| 2 | PTD_0 | PTD_0 | - | PTD_0 | eTMR0_CH2 | SPI1_SCK | MPWM0_CH0 | I2C1_SDA | - | TMU_OUT1 | GPIO |
| 3 | PTE_5 | PTE_5 | - | PTE_5 | TCLK_IN2 | SPI1_PCS1 | MPWM0_CH3 | CAN0_TX | I2C0_SCL | EWDG_IN | GPIO |
| 4 | PTE_4 | PTE_4 | - | PTE_4 | eTMR0_FLT0 | SPI1_PCS2 | MPWM0_CH2 | CAN0_RX | I2C0_SDA | EWDG_OUT_b | GPIO |
| 5 | VDD | VDD | VDD | - | - | - | - | - | - | - | Power |
| 6 | VDDA | VDDA | VDDA | - | - | - | - | - | - | - | Power |
| 7 | VSS | VSS | VSS | - | - | - | - | - | - | - | Power |
| 8 | PTB_7 | PTB_7 | EXTAL | PTB_7 | I2C0_SCL | - | - | UART2_TX | - | TMU_OUT2 | Crystal |
| 9 | PTB_6 | PTB_6 | XTAL | PTB_6 | I2C0_SDA | - | - | UART2_RX | - | TMU_OUT1 | Crystal |
| 10 | PTD_16 | PTD_16 | - | PTD_16 | eTMR0_CH1 | - | SPI0_SIN | ACMP0_ACTIVE | - | - | GPIO |
| 11 | PTD_15 | PTD_15 | - | PTD_15 | eTMR0_CH0 | - | SPI0_SCK | - | - | - | GPIO |
| 12 | PTE_9 | PTE_9 | - | PTE_9 | eTMR0_CH7 | SPI1_SCK | - | - | - | - | GPIO |
| 13 | PTE_8 | PTE_8 | ACMP0_IN3 | PTE_8 | eTMR0_CH6 | - | - | - | - | - | Analog |
| 14 | PTB_5 | PTB_5 | - | PTB_5 | eTMR0_CH5 | SPI0_PCS1 | SPI0_PCS0 | SCU_CLKOUT | TMU_IN0 | - | GPIO |
| 15 | PTB_4 | PTB_4 | - | PTB_4 | eTMR0_CH4 | SPI0_SOUT | - | - | TMU_IN1 | - | GPIO |
| 16 | PTC_3 | PTC_3 | ADC0_SE11/ACMP0_IN4 | PTC_3 | eTMR0_CH3 | CAN0_TX | UART0_TX | - | - | - | Analog |
| 17 | PTC_2 | PTC_2 | ADC0_SE10/ACMP0_IN5 | PTC_2 | eTMR0_CH2 | CAN0_RX | UART0_RX | - | - | - | Analog |
| 18 | PTD_5 | PTD_5 | - | PTD_5 | MPWM0_CH6 | LPTMR0_ALT2 | - | SCU_CLKOUT | TMU_IN7 | SPI0_PCS1 | GPIO |
| 19 | PTC_1 | PTC_1 | ADC0_SE9 | PTC_1 | eTMR0_CH1 | SPI2_SOUT | - | - | eTMR1_CH7 | - | Analog |
| 20 | PTC_16 | PTC_16 | ADC0_SE14 | PTC_16 | eTMR1_FLT2 | - | - | - | - | - | Analog |
| 21 | PTC_15 | PTC_15 | ADC0_SE13 | PTC_15 | eTMR1_CH3 | SPI2_SCK | - | - | TMU_IN8 | - | Analog |
| 22 | PTC_14 | PTC_14 | ADC0_SE12 | PTC_14 | eTMR1_CH2 | SPI2_PCS0 | - | - | TMU_IN9 | - | Analog |
| 23 | PTB_3 | PTB_3 | ADC0_SE7 | PTB_3 | eTMR1_CH1 | SPI0_SIN | eTMR1_QD_PHA | - | TMU_IN2 | - | Analog |
| 24 | PTB_2 | PTB_2 | ADC0_SE6 | PTB_2 | eTMR1_CH0 | SPI0_SCK | eTMR1_QD_PHB | - | TMU_IN3 | - | Analog |
| 25 | PTB_1 | PTB_1 | ADC0_SE5 | PTB_1 | UART0_TX | SPI0_SOUT | TCLK_IN0 | CAN0_TX | LPTMR0_ALT1 | - | Analog |
| 26 | PTB_0 | PTB_0 | ADC0_SE4 | PTB_0 | UART0_RX | SPI0_PCS0 | LPTMR0_ALT3 | CAN0_RX | - | - | Analog |
| 27 | PTC_9 | PTC_9 | - | PTC_9 | UART1_TX | eTMR1_FLT1 | eTMR0_FLT1 | UART0_RTS | - | - | GPIO |
| 28 | PTC_8 | PTC_8 | DAC0_OUT | PTC_8 | UART1_RX | eTMR1_FLT0 | - | UART0_CTS | - | - | Analog |
| 29 | PTA_7 | PTA_7 | ADC0_SE3 | PTA_7 | eTMR0_FLT2 | SPI1_PCS3 | - | UART1_RTS | - | - | Analog |
| 30 | VSS | VSS | VSS | - | - | - | - | - | - | - | Power |
| 31 | VDD | VDD | VDD | - | - | - | - | - | - | - | Power |
| 32 | PTB_13 | PTB_13 | ADC0_SE24 | PTB_13 | eTMR0_CH1 | - | - | UART1_CTS | - | - | Analog |
| 33 | PTD_3 | PTD_3 | ADC0_SE19 | PTD_3 | MPWM0_CH5 | SPI1_PCS0 | I2C1_SCL | UART1_TX | TMU_IN4 | CM33_NMI_b | Analog |
| 34 | PTD_2 | PTD_2 | ADC0_SE18 | PTD_2 | MPWM0_CH4 | SPI1_SOUT | I2C1_SDA | UART1_RX | TMU_IN5 | - | Analog |
| 35 | PTA_3 | PTA_3 | ADC0_SE17 | PTA_3 | MPWM0_CH1 | I2C0_SCL | EWDG_IN | SPI2_SCK | UART0_TX | - | Analog |
| 36 | PTA_2 | PTA_2 | ADC0_SE16 | PTA_2 | MPWM0_CH0 | I2C0_SDA | EWDG_OUT_b | SPI2_SIN | UART0_RX | - | Analog |
| 37 | PTA_1 | PTA_1 | ADC0_SE1/ACMP0_IN1 | PTA_1 | eTMR1_CH1 | SPI2_SOUT | - | eTMR1_QD_PHA | UART0_RTS | TMU_OUT0 | Analog |
| 38 | PTA_0 | PTA_0 | ADC0_SE0/ACMP0_IN0 | PTA_0 | MPWM0_CH7 | SPI2_PCS0 | - | eTMR1_QD_PHA | UART0_CTS | TMU_OUT3 | Analog |
| 39 | PTC_7 | PTC_7 | ADC0_SE21 | PTC_7 | UART1_TX | CAN1_TX | MPWM0_CH3 | SPI2_PCS2 | eTMR1_QD_PHA | - | Analog |
| 40 | PTC_6 | PTC_6 | ADC0_SE20 | PTC_6 | UART1_RX | CAN1_RX | MPWM0_CH2 | SPI2_PCS3 | eTMR1_QD_PHB | - | Analog |
| 41 | PTA_13 | PTA_13 | - | PTA_13 | eTMR1_CH7 | CAN1_TX | - | UART2_TX | - | - | GPIO |
| 42 | PTA_12 | PTA_12 | - | PTA_12 | eTMR1_CH6 | CAN1_RX | - | UART2_RX | - | - | GPIO |
| 43 | PTA_11 | PTA_11 | - | PTA_11 | eTMR1_CH5 | - | - | ACMP0_ACTIVE | I2C1_SCL | - | GPIO |
| 44 | PTA_10 | PTA_10 | - | PTA_10 | eTMR1_CH4 | - | - | - | I2C1_SDA | JTAG_TDO_SWD_SWO | GPIO |
| 45 | PTC_5 | PTC_5 | - | PTC_5 | MPWM0_CH4 | - | - | - | - | JTAG_TDI | GPIO |
| 46 | PTC_4 | PTC_4 | ACMP0_IN2 | PTC_4 | eTMR1_CH0 | - | - | EWDG_IN | eTMR1_QD_PHB | JTAG_TCK_SWD_CLK | Analog |
| 47 | PTA_5 | PTA_5 | - | PTA_5 | - | TCLK_IN1 | - | - | eTMR1_QD_PHB | RCU_RESET_b | GPIO |
| 48 | PTA_4 | PTA_4 | - | PTA_4 | - | - | ACMP0_OUT | EWDG_OUT_b | - | JTAG_TMS_SWD_IO | GPIO |

---

## 2. 64LQFP 封装

| PIN | NAME | Default Function | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 | Default State |
|:---:|:-----|:-----------------|:-----|:-----|:-----|:-----|:-----|:-----|:-----|:-----|:-------------|
| 1 | PTD_1 | PTD_1 | - | PTD_1 | eTMR0_CH3 | SPI1_SIN | MPWM0_CH1 | I2C1_SCL | - | TMU_OUT2 | GPIO |
| 2 | PTD_0 | PTD_0 | - | PTD_0 | eTMR0_CH2 | SPI1_SCK | MPWM0_CH0 | I2C1_SDA | - | TMU_OUT1 | GPIO |
| 3 | PTE_11 | PTE_11 | - | PTE_11 | SPI2_PCS0 | LPTMR0_ALT1 | MPWM0_CH5 | - | - | TMU_OUT5 | GPIO |
| 4 | PTE_10 | PTE_10 | - | PTE_10 | SCU_CLKOUT | SPI2_PCS1 | MPWM0_CH4 | - | - | TMU_OUT4 | GPIO |
| 5 | PTE_5 | PTE_5 | - | PTE_5 | TCLK_IN2 | SPI1_PCS1 | MPWM0_CH3 | CAN0_TX | I2C0_SCL | EWDG_IN | GPIO |
| 6 | PTE_4 | PTE_4 | - | PTE_4 | eTMR0_FLT0 | SPI1_PCS2 | MPWM0_CH2 | CAN0_RX | I2C0_SDA | EWDG_OUT_b | GPIO |
| 7 | VDD | VDD | VDD | - | - | - | - | - | - | - | Power |
| 8 | VDDA | VDDA | VDDA | - | - | - | - | - | - | - | Power |
| 9 | VREFH | VREFH | VREFH | - | - | - | - | - | - | - | Power |
| 10 | VSS | VSS | VSS | - | - | - | - | - | - | - | Power |
| 11 | PTB_7 | PTB_7 | EXTAL | PTB_7 | I2C0_SCL | - | - | UART2_TX | - | TMU_OUT2 | Crystal |
| 12 | PTB_6 | PTB_6 | XTAL | PTB_6 | I2C0_SDA | - | - | UART2_RX | - | TMU_OUT1 | Crystal |
| 13 | PTE_3 | PTE_3 | - | PTE_3 | eTMR0_FLT0 | SPI1_SIN | - | - | TMU_IN6 | ACMP0_OUT | GPIO |
| 14 | PTD_16 | PTD_16 | - | PTD_16 | eTMR0_CH1 | - | SPI0_SIN | ACMP0_ACTIVE | - | - | GPIO |
| 15 | PTD_15 | PTD_15 | - | PTD_15 | eTMR0_CH0 | - | SPI0_SCK | - | - | - | GPIO |
| 16 | PTE_9 | PTE_9 | - | PTE_9 | eTMR0_CH7 | SPI1_SCK | - | - | - | - | GPIO |
| 17 | PTE_8 | PTE_8 | ACMP0_IN3 | PTE_8 | eTMR0_CH6 | - | - | - | - | - | Analog |
| 18 | PTB_5 | PTB_5 | - | PTB_5 | eTMR0_CH5 | SPI0_PCS1 | SPI0_PCS0 | SCU_CLKOUT | TMU_IN0 | - | GPIO |
| 19 | PTB_4 | PTB_4 | - | PTB_4 | eTMR0_CH4 | SPI0_SOUT | - | - | TMU_IN1 | - | GPIO |
| 20 | PTC_3 | PTC_3 | ADC0_SE11/ACMP0_IN4 | PTC_3 | eTMR0_CH3 | CAN0_TX | UART0_TX | - | - | - | Analog |
| 21 | PTC_2 | PTC_2 | ADC0_SE10/ACMP0_IN5 | PTC_2 | eTMR0_CH2 | CAN0_RX | UART0_RX | - | - | - | Analog |
| 22 | PTD_7 | PTD_7 | ACMP0_IN6 | PTD_7 | UART2_TX | eTMR0_CH3 | - | - | - | - | Analog |
| 23 | PTD_6 | PTD_6 | ACMP0_IN7 | PTD_6 | UART2_RX | eTMR0_CH2 | - | - | - | SPI0_PCS3 | Analog |
| 24 | PTD_5 | PTD_5 | - | PTD_5 | MPWM0_CH6 | LPTMR0_ALT2 | - | SCU_CLKOUT | TMU_IN7 | SPI0_PCS1 | GPIO |
| 25 | PTC_1 | PTC_1 | ADC0_SE9 | PTC_1 | eTMR0_CH1 | SPI2_SOUT | - | - | eTMR1_CH7 | - | Analog |
| 26 | PTC_0 | PTC_0 | ADC0_SE8 | PTC_0 | eTMR0_CH0 | SPI2_SIN | - | - | eTMR1_CH6 | - | Analog |
| 27 | PTC_17 | PTC_17 | ADC0_SE15 | PTC_17 | eTMR1_FLT3 | - | - | - | - | - | Analog |
| 28 | PTC_16 | PTC_16 | ADC0_SE14 | PTC_16 | eTMR1_FLT2 | - | - | - | - | - | Analog |
| 29 | PTC_15 | PTC_15 | ADC0_SE13 | PTC_15 | eTMR1_CH3 | SPI2_SCK | - | - | TMU_IN8 | - | Analog |
| 30 | PTC_14 | PTC_14 | ADC0_SE12 | PTC_14 | eTMR1_CH2 | SPI2_PCS0 | - | - | TMU_IN9 | - | Analog |
| 31 | PTB_3 | PTB_3 | ADC0_SE7 | PTB_3 | eTMR1_CH1 | SPI0_SIN | eTMR1_QD_PHA | - | TMU_IN2 | - | Analog |
| 32 | PTB_2 | PTB_2 | ADC0_SE6 | PTB_2 | eTMR1_CH0 | SPI0_SCK | eTMR1_QD_PHB | - | TMU_IN3 | - | Analog |
| 33 | PTB_1 | PTB_1 | ADC0_SE5 | PTB_1 | UART0_TX | SPI0_SOUT | TCLK_IN0 | CAN0_TX | LPTMR0_ALT1 | - | Analog |
| 34 | PTB_0 | PTB_0 | ADC0_SE4 | PTB_0 | UART0_RX | SPI0_PCS0 | LPTMR0_ALT3 | CAN0_RX | - | - | Analog |
| 35 | PTC_9 | PTC_9 | - | PTC_9 | UART1_TX | eTMR1_FLT1 | eTMR0_FLT1 | UART0_RTS | - | - | GPIO |
| 36 | PTC_8 | PTC_8 | DAC0_OUT | PTC_8 | UART1_RX | eTMR1_FLT0 | - | UART0_CTS | - | - | Analog |
| 37 | PTA_7 | PTA_7 | ADC0_SE3 | PTA_7 | eTMR0_FLT2 | SPI1_PCS3 | - | UART1_RTS | - | - | Analog |
| 38 | PTA_6 | PTA_6 | ADC0_SE2 | PTA_6 | eTMR0_FLT1 | SPI1_PCS1 | - | UART1_CTS | - | - | Analog |
| 39 | PTE_7 | PTE_7 | - | PTE_7 | eTMR0_CH7 | SPI1_PCS2 | - | - | - | - | GPIO |
| 40 | VSS | VSS | VSS | - | - | - | - | - | - | - | Power |
| 41 | VDD | VDD | VDD | - | - | - | - | - | - | - | Power |
| 42 | PTB_13 | PTB_13 | ADC0_SE24 | PTB_13 | eTMR0_CH1 | - | - | UART1_CTS | - | - | Analog |
| 43 | PTB_12 | PTB_12 | ADC0_SE23 | PTB_12 | eTMR0_CH0 | - | - | - | - | - | Analog |
| 44 | PTD_4 | PTD_4 | ADC0_SE22 | PTD_4 | eTMR0_FLT3 | - | - | - | - | - | Analog |
| 45 | PTD_3 | PTD_3 | ADC0_SE19 | PTD_3 | MPWM0_CH5 | SPI1_PCS0 | I2C1_SCL | UART1_TX | TMU_IN4 | CM33_NMI_b | Analog |
| 46 | PTD_2 | PTD_2 | ADC0_SE18 | PTD_2 | MPWM0_CH4 | SPI1_SOUT | I2C1_SDA | UART1_RX | TMU_IN5 | - | Analog |
| 47 | PTA_3 | PTA_3 | ADC0_SE17 | PTA_3 | MPWM0_CH1 | I2C0_SCL | EWDG_IN | SPI2_SCK | UART0_TX | - | Analog |
| 48 | PTA_2 | PTA_2 | ADC0_SE16 | PTA_2 | MPWM0_CH0 | I2C0_SDA | EWDG_OUT_b | SPI2_SIN | UART0_RX | - | Analog |
| 49 | PTA_1 | PTA_1 | ADC0_SE1/ACMP0_IN1 | PTA_1 | eTMR1_CH1 | SPI2_SOUT | - | eTMR1_QD_PHA | UART0_RTS | TMU_OUT0 | Analog |
| 50 | PTA_0 | PTA_0 | ADC0_SE0/ACMP0_IN0 | PTA_0 | MPWM0_CH7 | SPI2_PCS0 | - | eTMR1_QD_PHA | UART0_CTS | TMU_OUT3 | Analog |
| 51 | PTC_7 | PTC_7 | ADC0_SE21 | PTC_7 | UART1_TX | CAN1_TX | MPWM0_CH3 | SPI2_PCS2 | eTMR1_QD_PHA | - | Analog |
| 52 | PTC_6 | PTC_6 | ADC0_SE20 | PTC_6 | UART1_RX | CAN1_RX | MPWM0_CH2 | SPI2_PCS3 | eTMR1_QD_PHB | - | Analog |
| 53 | PTE_6 | PTE_6 | ADC0_SE26 | PTE_6 | SPI0_PCS2 | - | MPWM0_CH7 | UART1_RTS | - | - | Analog |
| 54 | PTE_2 | PTE_2 | ADC0_SE25 | PTE_2 | SPI0_SOUT | LPTMR0_ALT3 | MPWM0_CH6 | UART1_CTS | - | - | Analog |
| 55 | PTA_13 | PTA_13 | - | PTA_13 | eTMR1_CH7 | CAN1_TX | - | UART2_TX | - | - | GPIO |
| 56 | PTA_12 | PTA_12 | - | PTA_12 | eTMR1_CH6 | CAN1_RX | - | UART2_RX | - | - | GPIO |
| 57 | PTA_11 | PTA_11 | - | PTA_11 | eTMR1_CH5 | - | - | ACMP0_ACTIVE | I2C1_SCL | - | GPIO |
| 58 | PTA_10 | PTA_10 | - | PTA_10 | eTMR1_CH4 | - | - | - | I2C1_SDA | JTAG_TDO_SWD_SWO | GPIO |
| 59 | PTE_1 | PTE_1 | - | PTE_1 | SPI0_SIN | - | I2C1_SCL | SPI1_PCS0 | eTMR1_FLT1 | - | GPIO |
| 60 | PTE_0 | PTE_0 | - | PTE_0 | SPI0_SCK | TCLK_IN1 | I2C1_SDA | SPI1_SOUT | eTMR1_FLT2 | - | GPIO |
| 61 | PTC_5 | PTC_5 | - | PTC_5 | MPWM0_CH4 | - | - | - | - | JTAG_TDI | GPIO |
| 62 | PTC_4 | PTC_4 | ACMP0_IN2 | PTC_4 | eTMR1_CH0 | - | - | EWDG_IN | eTMR1_QD_PHB | JTAG_TCK_SWD_CLK | Analog |
| 63 | PTA_5 | PTA_5 | - | PTA_5 | - | TCLK_IN1 | - | - | eTMR1_QD_PHB | RCU_RESET_b | GPIO |
| 64 | PTA_4 | PTA_4 | - | PTA_4 | - | - | ACMP0_OUT | EWDG_OUT_b | - | JTAG_TMS_SWD_IO | GPIO |

---

## 附录：封装引脚数对照

| 封装 | 引脚数 | VDD/VSS引脚对 | OSC引脚 | 调试接口引脚 |
|------|--------|---------------|---------|-------------|
| 48LQFP | 48 | PIN5/PIN7, PIN30/PIN31 | PIN8(EXTAL)/PIN9(XTAL) | PIN47(RST)/PIN48(SWD_IO)/PIN46(SWD_CLK) |
| 64LQFP | 64 | PIN7/PIN10, PIN40/PIN41 | PIN11(EXTAL)/PIN12(XTAL) | PIN63(RST)/PIN64(SWD_IO)/PIN62(SWD_CLK) |

---

## 版本信息

| Version | Author | Description |
|---------|--------|-------------|
| V1.0 | Auto-generated | 基于YTM32B1MC0x_PINMUX_V1.0生成，按引脚编号排序 |



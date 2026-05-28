# YTM32B1MD1x 各封装PINMUX表（按引脚编号排序）

**文档说明**：本文档为YTM32B1MD1x芯片各封装的PINMUX表，每个封装按引脚编号1~N排序，方便硬件设计和审查使用。

**原始文档**：YTM32B1MD1x_PINMUX_V1.0.md

**支持封装**：64LQFP、100LQFP

---

## 1. 64LQFP 封装

| PIN | NAME | Default Function | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 | Default State |
|:---:|:-----|:-----------------|:-----|:-----|:-----|:-----|:-----|:-----|:-----|:-----|:-------------|
| 1 | VDD11 | VDD11 | VDD11 | - | - | - | - | - | - | - | Power |
| 2 | VDD25 | VDD25 | VDD25 | - | - | - | - | - | - | - | Power |
| 3 | PTE_11 | PTE_11 | - | PTE_11 | SPI2_PCS0 | lpTMR0_ALT1 | eTMR2_CH5 | SENT_RX_IN1 | ETM_TRACE_D0 | TMU_OUT5 | GPIO |
| 4 | PTE_10 | PTE_10 | - | PTE_10 | SCU_CLKOUT | SPI2_PCS1 | eTMR2_CH4 | - | - | TMU_OUT4 | GPIO |
| 5 | PTE_5 | PTE_5 | - | PTE_5 | TCLK_IN2 | eTMR2_QD_PHA | eTMR2_CH3 | CAN0_TX | - | EWDG_IN | GPIO |
| 6 | PTE_4 | PTE_4 | - | PTE_4 | ETM_TRACE_D1 | eTMR2_QD_PHB | eTMR2_CH2 | CAN0_RX | - | EWDG_OUT_b | GPIO |
| 7 | VDD | VDD | VDD | - | - | - | - | - | - | - | Power |
| 8 | VDDA | VDDA | VDDA | - | - | - | - | - | - | - | Power |
| 9 | VREFH | VREFH | VREFH | - | - | - | - | - | - | - | Power |
| 10 | VSS | VSS | VSS | - | - | - | - | - | - | - | Power |
| 11 | PTB_7 | PTB_7 | EXTAL | PTB_7 | I2C0_SCL | - | SPI3_SCK | - | - | TMU_OUT2 | Crystal |
| 12 | PTB_6 | PTB_6 | XTAL | PTB_6 | I2C0_SDA | - | SPI3_SIN | - | - | TMU_OUT1 | Crystal |
| 13 | PTE_3 | PTE_3 | - | PTE_3 | eTMR0_FLT0 | SPI1_SIN | eTMR2_FLT0 | SPI3_SOUT | TMU_IN6 | ACMP0_OUT | GPIO |
| 14 | PTD_16 | PTD_16 | - | PTD_16 | eTMR0_CH1 | - | SPI0_SIN | ACMP0_ACTIVE | ETM_TRACE_D2 | ETM_TRACE_CLKOUT | GPIO |
| 15 | PTD_15 | PTD_15 | - | PTD_15 | eTMR0_CH0 | - | SPI0_SCK | - | ETM_TRACE_D3 | - | GPIO |
| 16 | PTE_9 | PTE_9 | - | PTE_9 | eTMR0_CH7 | SPI1_SCK | - | - | - | - | GPIO |
| 17 | PTE_8 | PTE_8 | ACMP0_IN3 | PTE_8 | eTMR0_CH6 | - | - | SPI3_PCS1 | - | - | Analog |
| 18 | PTB_5 | PTB_5 | - | PTB_5 | eTMR0_CH5 | SPI0_PCS1 | SPI0_PCS0 | SCU_CLKOUT | TMU_IN0 | - | GPIO |
| 19 | PTB_4 | PTB_4 | - | PTB_4 | eTMR0_CH4 | SPI0_SOUT | - | - | TMU_IN1 | - | GPIO |
| 20 | PTC_3 | PTC_3 | ADC0_SE11/ACMP0_IN4 | PTC_3 | eTMR0_CH3 | CAN0_TX | LINFlexD0_TX | - | - | - | Analog |
| 21 | PTC_2 | PTC_2 | ADC0_SE10/ACMP0_IN5 | PTC_2 | eTMR0_CH2 | CAN0_RX | LINFlexD0_RX | - | ETM_TRACE_CLKOUT | - | Analog |
| 22 | PTD_7 | PTD_7 | ACMP0_IN6 | PTD_7 | LINFlexD2_TX | eTMR0_CH3 | eTMR2_FLT3 | - | ETM_TRACE_D0 | - | Analog |
| 23 | PTD_6 | PTD_6 | ACMP0_IN7 | PTD_6 | LINFlexD2_RX | eTMR0_CH2 | eTMR2_FLT2 | - | - | - | Analog |
| 24 | PTD_5 | PTD_5 | - | PTD_5 | eTMR2_CH3 | lpTMR0_ALT2 | eTMR2_FLT1 | - | TMU_IN7 | - | GPIO |
| 25 | PTC_1 | PTC_1 | ADC0_SE9 | PTC_1 | eTMR0_CH1 | SPI2_SOUT | - | - | eTMR1_CH7 | - | Analog |
| 26 | PTC_0 | PTC_0 | ADC0_SE8 | PTC_0 | eTMR0_CH0 | SPI2_SIN | - | - | eTMR1_CH6 | - | Analog |
| 27 | PTC_17 | PTC_17 | ADC0_SE15 | PTC_17 | eTMR1_FLT3 | CAN2_TX | - | eTMR2_CH1 | - | - | Analog |
| 28 | PTC_16 | PTC_16 | ADC0_SE14 | PTC_16 | eTMR1_FLT2 | CAN2_RX | - | eTMR2_CH0 | - | - | Analog |
| 29 | PTC_15 | PTC_15 | ADC0_SE13 | PTC_15 | eTMR1_CH3 | SPI2_SCK | - | - | TMU_IN8 | - | Analog |
| 30 | PTC_14 | PTC_14 | ADC0_SE12 | PTC_14 | eTMR1_CH2 | SPI2_PCS0 | - | - | TMU_IN9 | - | Analog |
| 31 | PTB_3 | PTB_3 | ADC0_SE7 | PTB_3 | eTMR1_CH1 | SPI0_SIN | eTMR1_QD_PHA | - | TMU_IN2 | - | Analog |
| 32 | PTB_2 | PTB_2 | ADC0_SE6 | PTB_2 | eTMR1_CH0 | SPI0_SCK | eTMR1_QD_PHB | - | TMU_IN3 | - | Analog |
| 33 | PTB_1 | PTB_1 | ADC0_SE5 | PTB_1 | LINFlexD0_TX | SPI0_SOUT | TCLK_IN0 | CAN0_TX | - | - | Analog |
| 34 | PTB_0 | PTB_0 | ADC0_SE4 | PTB_0 | LINFlexD0_RX | SPI0_PCS0 | lpTMR0_ALT3 | CAN0_RX | - | - | Analog |
| 35 | PTC_9 | PTC_9 | - | PTC_9 | LINFlexD1_TX | eTMR1_FLT1 | - | - | - | - | GPIO |
| 36 | PTC_8 | PTC_8 | - | PTC_8 | LINFlexD1_RX | eTMR1_FLT0 | - | - | - | - | GPIO |
| 37 | PTA_7 | PTA_7 | ADC0_SE3 | PTA_7 | eTMR0_FLT2 | - | RTC_CLKIN | SENT_RX_IN0 | - | - | Analog |
| 38 | PTA_6 | PTA_6 | ADC0_SE2 | PTA_6 | eTMR0_FLT1 | SPI1_PCS1 | - | SENT_RX_IN1 | - | - | Analog |
| 39 | PTE_7 | PTE_7 | - | PTE_7 | eTMR0_CH7 | eTMR3_FLT0 | - | - | - | - | GPIO |
| 40 | VSS | VSS | VSS | - | - | - | - | - | - | - | Power |
| 41 | VDD | VDD | VDD | - | - | - | - | - | - | - | Power |
| 42 | PTB_13 | PTB_13 | ADC0_SE24 | PTB_13 | eTMR0_CH1 | eTMR3_FLT1 | CAN2_TX | SPI3_PCS2 | - | - | Analog |
| 43 | PTB_12 | PTB_12 | ADC0_SE23 | PTB_12 | eTMR0_CH0 | eTMR3_FLT2 | CAN2_RX | SPI3_PCS3 | - | - | Analog |
| 44 | PTD_4 | PTD_4 | ADC0_SE22 | PTD_4 | eTMR0_FLT3 | eTMR3_FLT3 | - | - | - | - | Analog |
| 45 | PTD_3 | PTD_3 | ADC0_SE19 | PTD_3 | eTMR3_CH5 | SPI1_PCS0 | I2C1_SCL | - | TMU_IN4 | NMI_b | Analog |
| 46 | PTD_2 | PTD_2 | ADC0_SE18 | PTD_2 | eTMR3_CH4 | SPI1_SOUT | I2C1_SDA | - | TMU_IN5 | - | Analog |
| 47 | PTA_3 | PTA_3 | ADC0_SE17 | PTA_3 | eTMR3_CH1 | I2C0_SCL | EWDG_IN | SENT_RX_IN0 | LINFlexD0_TX | - | Analog |
| 48 | PTA_2 | PTA_2 | ADC0_SE16 | PTA_2 | eTMR3_CH0 | I2C0_SDA | EWDG_OUT_b | SENT_RX_IN1 | LINFlexD0_RX | - | Analog |
| 49 | PTA_1 | PTA_1 | ADC0_SE1/ACMP0_IN1 | PTA_1 | eTMR1_CH1 | - | - | eTMR1_QD_PHA | - | TMU_OUT0 | Analog |
| 50 | PTA_0 | PTA_0 | ADC0_SE0/ACMP0_IN0 | PTA_0 | eTMR2_CH1 | - | - | eTMR2_QD_PHA | - | TMU_OUT3 | Analog |
| 51 | PTC_7 | PTC_7 | ADC0_SE21 | PTC_7 | LINFlexD1_TX | CAN1_TX | eTMR3_CH3 | - | eTMR1_QD_PHA | - | Analog |
| 52 | PTC_6 | PTC_6 | ADC0_SE20 | PTC_6 | LINFlexD1_RX | CAN1_RX | eTMR3_CH2 | - | eTMR1_QD_PHB | - | Analog |
| 53 | PTE_6 | PTE_6 | ADC0_SE27 | PTE_6 | SPI0_PCS2 | - | eTMR3_CH7 | SENT_RX_IN1 | ETM_TRACE_D2 | ETM_TRACE_CLKOUT | Analog |
| 54 | PTE_2 | PTE_2 | ADC0_SE26 | PTE_2 | SPI0_SOUT | lpTMR0_ALT3 | eTMR3_CH6 | - | ETM_TRACE_D3 | - | Analog |
| 55 | PTA_13 | PTA_13 | - | PTA_13 | eTMR1_CH7 | CAN1_TX | SPI3_PCS0 | - | eTMR2_QD_PHA | - | GPIO |
| 56 | PTA_12 | PTA_12 | - | PTA_12 | eTMR1_CH6 | CAN1_RX | SPI3_SCK | - | eTMR2_QD_PHB | - | GPIO |
| 57 | PTA_11 | PTA_11 | - | PTA_11 | eTMR1_CH5 | - | SPI3_SIN | ACMP0_ACTIVE | - | - | GPIO |
| 58 | PTA_10 | PTA_10 | - | PTA_10 | eTMR1_CH4 | - | SPI3_SOUT | - | - | JTAG_TDO/SWD_SWO | GPIO |
| 59 | PTE_1 | PTE_1 | - | PTE_1 | SPI0_SIN | - | SENT_RX_IN0 | SPI1_PCS0 | eTMR1_FLT1 | - | GPIO |
| 60 | PTE_0 | PTE_0 | - | PTE_0 | SPI0_SCK | TCLK_IN1 | - | SPI1_SOUT | eTMR1_FLT2 | - | GPIO |
| 61 | PTC_5 | PTC_5 | - | PTC_5 | eTMR2_CH0 | RTC_CLKOUT | SPI3_PCS1 | - | eTMR2_QD_PHB | JTAG_TDI | GPIO |
| 62 | PTC_4 | PTC_4 | ACMP0_IN2 | PTC_4 | eTMR1_CH0 | RTC_CLKOUT | - | EWDG_IN | eTMR1_QD_PHB | JTAG_TCK/SWD_CLK | Analog |
| 63 | PTA_5 | PTA_5 | - | PTA_5 | - | TCLK_IN1 | - | - | - | RESET_b | GPIO |
| 64 | PTA_4 | PTA_4 | - | PTA_4 | - | - | ACMP0_OUT | EWDG_OUT_b | - | JTAG_TMS/SWD_IO | GPIO |

---

## 2. 100LQFP 封装

| PIN | NAME | Default Function | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 | Default State |
|:---:|:-----|:-----------------|:-----|:-----|:-----|:-----|:-----|:-----|:-----|:-----|:-------------|
| 1 | PTE_16 | PTE_16 | - | PTE_16 | - | SPI2_SIN | eTMR2_CH7 | - | - | TMU_OUT7 | GPIO |
| 2 | PTE_15 | PTE_15 | - | PTE_15 | - | SPI2_SCK | eTMR2_CH6 | - | - | TMU_OUT6 | GPIO |
| 3 | VDD11 | VDD11 | VDD11 | - | - | - | - | - | - | - | Power |
| 4 | VDD25 | VDD25 | VDD25 | - | - | - | - | - | - | - | Power |
| 5 | PTE_11 | PTE_11 | - | PTE_11 | SPI2_PCS0 | lpTMR0_ALT1 | eTMR2_CH5 | SENT_RX_IN1 | ETM_TRACE_D0 | TMU_OUT5 | GPIO |
| 6 | PTE_10 | PTE_10 | - | PTE_10 | SCU_CLKOUT | SPI2_PCS1 | eTMR2_CH4 | - | - | TMU_OUT4 | GPIO |
| 7 | PTE_13 | PTE_13 | - | PTE_13 | - | SPI2_PCS2 | eTMR2_FLT0 | - | - | - | GPIO |
| 8 | PTE_5 | PTE_5 | - | PTE_5 | TCLK_IN2 | eTMR2_QD_PHA | eTMR2_CH3 | CAN0_TX | - | EWDG_IN | GPIO |
| 9 | PTE_4 | PTE_4 | - | PTE_4 | ETM_TRACE_D1 | eTMR2_QD_PHB | eTMR2_CH2 | CAN0_RX | - | EWDG_OUT_b | GPIO |
| 10 | VDD | VDD | VDD | - | - | - | - | - | - | - | Power |
| 11 | VDDA | VDDA | VDDA | - | - | - | - | - | - | - | Power |
| 12 | VREFH | VREFH | VREFH | - | - | - | - | - | - | - | Power |
| 13 | VREFL | VREFL | VREFL | - | - | - | - | - | - | - | Power |
| 14 | VSS | VSS | VSS | - | - | - | - | - | - | - | Power |
| 15 | PTB_7 | PTB_7 | EXTAL | PTB_7 | I2C0_SCL | - | SPI3_SCK | - | - | TMU_OUT2 | Crystal |
| 16 | PTB_6 | PTB_6 | XTAL | PTB_6 | I2C0_SDA | - | SPI3_SIN | - | - | TMU_OUT1 | Crystal |
| 17 | PTE_14 | PTE_14 | - | PTE_14 | eTMR0_FLT1 | - | eTMR2_FLT1 | - | - | - | GPIO |
| 18 | PTE_3 | PTE_3 | - | PTE_3 | eTMR0_FLT0 | SPI1_SIN | eTMR2_FLT0 | SPI3_SOUT | TMU_IN6 | ACMP0_OUT | GPIO |
| 19 | PTE_12 | PTE_12 | - | PTE_12 | eTMR0_FLT3 | LINFlexD2_TX | - | SPI3_PCS0 | - | - | GPIO |
| 20 | PTD_17 | PTD_17 | - | PTD_17 | eTMR0_FLT2 | LINFlexD2_RX | - | - | - | - | GPIO |
| 21 | PTD_16 | PTD_16 | - | PTD_16 | eTMR0_CH1 | - | SPI0_SIN | ACMP0_ACTIVE | ETM_TRACE_D2 | ETM_TRACE_CLKOUT | GPIO |
| 22 | PTD_15 | PTD_15 | - | PTD_15 | eTMR0_CH0 | - | SPI0_SCK | - | ETM_TRACE_D3 | - | GPIO |
| 23 | PTE_9 | PTE_9 | - | PTE_9 | eTMR0_CH7 | SPI1_SCK | - | - | - | - | GPIO |
| 24 | PTD_14 | PTD_14 | - | PTD_14 | eTMR2_CH5 | LINFlexD1_TX | - | - | - | SCU_CLKOUT | GPIO |
| 25 | PTD_13 | PTD_13 | - | PTD_13 | eTMR2_CH4 | LINFlexD1_RX | - | - | - | RTC_CLKOUT | GPIO |
| 26 | PTE_8 | PTE_8 | ACMP0_IN3 | PTE_8 | eTMR0_CH6 | - | - | SPI3_PCS1 | - | - | Analog |
| 27 | PTB_5 | PTB_5 | - | PTB_5 | eTMR0_CH5 | SPI0_PCS1 | SPI0_PCS0 | SCU_CLKOUT | TMU_IN0 | - | GPIO |
| 28 | PTB_4 | PTB_4 | - | PTB_4 | eTMR0_CH4 | SPI0_SOUT | - | - | TMU_IN1 | - | GPIO |
| 29 | PTC_3 | PTC_3 | ADC0_SE11/ACMP0_IN4 | PTC_3 | eTMR0_CH3 | CAN0_TX | LINFlexD0_TX | - | - | - | Analog |
| 30 | PTC_2 | PTC_2 | ADC0_SE10/ACMP0_IN5 | PTC_2 | eTMR0_CH2 | CAN0_RX | LINFlexD0_RX | - | ETM_TRACE_CLKOUT | - | Analog |
| 31 | PTD_7 | PTD_7 | ACMP0_IN6 | PTD_7 | LINFlexD2_TX | eTMR0_CH3 | eTMR2_FLT3 | - | ETM_TRACE_D0 | - | Analog |
| 32 | PTD_6 | PTD_6 | ACMP0_IN7 | PTD_6 | LINFlexD2_RX | eTMR0_CH2 | eTMR2_FLT2 | - | - | - | Analog |
| 33 | PTD_5 | PTD_5 | - | PTD_5 | eTMR2_CH3 | lpTMR0_ALT2 | eTMR2_FLT1 | - | TMU_IN7 | - | GPIO |
| 34 | PTD_12 | PTD_12 | - | PTD_12 | eTMR2_CH2 | - | ETM_TRACE_D1 | - | SPI3_PCS2 | - | GPIO |
| 35 | PTD_11 | PTD_11 | - | PTD_11 | eTMR2_CH1 | eTMR2_QD_PHA | ETM_TRACE_D2 | - | SPI3_PCS3 | - | GPIO |
| 36 | PTD_10 | PTD_10 | - | PTD_10 | eTMR2_CH0 | eTMR2_QD_PHB | ETM_TRACE_D3 | - | SCU_CLKOUT | - | GPIO |
| 37 | VSS | VSS | VSS | - | - | - | - | - | - | - | Power |
| 38 | VDD | VDD | VDD | - | - | - | - | - | - | - | Power |
| 39 | PTC_1 | PTC_1 | ADC0_SE9 | PTC_1 | eTMR0_CH1 | SPI2_SOUT | - | - | eTMR1_CH7 | - | Analog |
| 40 | PTC_0 | PTC_0 | ADC0_SE8 | PTC_0 | eTMR0_CH0 | SPI2_SIN | - | - | eTMR1_CH6 | - | Analog |
| 41 | PTD_9 | PTD_9 | - | PTD_9 | - | - | eTMR2_FLT3 | - | eTMR1_CH5 | - | GPIO |
| 42 | PTD_8 | PTD_8 | - | PTD_8 | - | - | eTMR2_FLT2 | - | eTMR1_CH4 | - | GPIO |
| 43 | PTC_17 | PTC_17 | ADC0_SE15 | PTC_17 | eTMR1_FLT3 | CAN2_TX | - | eTMR2_CH1 | - | - | Analog |
| 44 | PTC_16 | PTC_16 | ADC0_SE14 | PTC_16 | eTMR1_FLT2 | CAN2_RX | - | eTMR2_CH0 | - | - | Analog |
| 45 | PTC_15 | PTC_15 | ADC0_SE13 | PTC_15 | eTMR1_CH3 | SPI2_SCK | - | - | TMU_IN8 | - | Analog |
| 46 | PTC_14 | PTC_14 | ADC0_SE12 | PTC_14 | eTMR1_CH2 | SPI2_PCS0 | - | - | TMU_IN9 | - | Analog |
| 47 | PTB_3 | PTB_3 | ADC0_SE7 | PTB_3 | eTMR1_CH1 | SPI0_SIN | eTMR1_QD_PHA | - | TMU_IN2 | - | Analog |
| 48 | PTB_2 | PTB_2 | ADC0_SE6 | PTB_2 | eTMR1_CH0 | SPI0_SCK | eTMR1_QD_PHB | - | TMU_IN3 | - | Analog |
| 49 | PTC_13 | PTC_13 | - | PTC_13 | eTMR3_CH7 | eTMR2_CH7 | - | - | - | - | GPIO |
| 50 | PTC_12 | PTC_12 | - | PTC_12 | eTMR3_CH6 | eTMR2_CH6 | - | - | - | - | GPIO |
| 51 | PTC_11 | PTC_11 | - | PTC_11 | eTMR3_CH5 | - | - | - | TMU_IN10 | - | GPIO |
| 52 | PTC_10 | PTC_10 | - | PTC_10 | eTMR3_CH4 | - | - | - | TMU_IN11 | - | GPIO |
| 53 | PTB_1 | PTB_1 | ADC0_SE5 | PTB_1 | LINFlexD0_TX | SPI0_SOUT | TCLK_IN0 | CAN0_TX | - | - | Analog |
| 54 | PTB_0 | PTB_0 | ADC0_SE4 | PTB_0 | LINFlexD0_RX | SPI0_PCS0 | lpTMR0_ALT3 | CAN0_RX | - | - | Analog |
| 55 | PTC_9 | PTC_9 | - | PTC_9 | LINFlexD1_TX | eTMR1_FLT1 | - | - | - | - | GPIO |
| 56 | PTC_8 | PTC_8 | - | PTC_8 | LINFlexD1_RX | eTMR1_FLT0 | - | - | - | - | GPIO |
| 57 | PTA_7 | PTA_7 | ADC0_SE3 | PTA_7 | eTMR0_FLT2 | - | RTC_CLKIN | SENT_RX_IN0 | - | - | Analog |
| 58 | PTA_6 | PTA_6 | ADC0_SE2 | PTA_6 | eTMR0_FLT1 | SPI1_PCS1 | - | SENT_RX_IN1 | - | - | Analog |
| 59 | PTE_7 | PTE_7 | - | PTE_7 | eTMR0_CH7 | eTMR3_FLT0 | - | - | - | - | GPIO |
| 60 | VSS | VSS | VSS | - | - | - | - | - | - | - | Power |
| 61 | VDD | VDD | VDD | - | - | - | - | - | - | - | Power |
| 62 | PTA_17 | PTA_17 | - | PTA_17 | eTMR0_CH6 | eTMR3_FLT0 | EWDG_OUT_b | - | - | - | GPIO |
| 63 | PTB_17 | PTB_17 | - | PTB_17 | eTMR0_CH5 | SPI1_PCS3 | - | - | - | - | GPIO |
| 64 | PTB_16 | PTB_16 | ADC0_SE31 | PTB_16 | eTMR0_CH4 | SPI1_SOUT | - | - | - | - | Analog |
| 65 | PTB_15 | PTB_15 | ADC0_SE30 | PTB_15 | eTMR0_CH3 | SPI1_SIN | - | - | - | - | Analog |
| 66 | PTB_14 | PTB_14 | ADC0_SE25 | PTB_14 | eTMR0_CH2 | SPI1_SCK | - | - | - | - | Analog |
| 67 | PTB_13 | PTB_13 | ADC0_SE24 | PTB_13 | eTMR0_CH1 | eTMR3_FLT1 | CAN2_TX | SPI3_PCS2 | - | - | Analog |
| 68 | PTB_12 | PTB_12 | ADC0_SE23 | PTB_12 | eTMR0_CH0 | eTMR3_FLT2 | CAN2_RX | SPI3_PCS3 | - | - | Analog |
| 69 | PTD_4 | PTD_4 | ADC0_SE22 | PTD_4 | eTMR0_FLT3 | eTMR3_FLT3 | - | - | - | - | Analog |
| 70 | PTD_3 | PTD_3 | ADC0_SE19 | PTD_3 | eTMR3_CH5 | SPI1_PCS0 | I2C1_SCL | - | TMU_IN4 | NMI_b | Analog |
| 71 | PTD_2 | PTD_2 | ADC0_SE18 | PTD_2 | eTMR3_CH4 | SPI1_SOUT | I2C1_SDA | - | TMU_IN5 | - | Analog |
| 72 | PTA_3 | PTA_3 | ADC0_SE17 | PTA_3 | eTMR3_CH1 | I2C0_SCL | EWDG_IN | SENT_RX_IN0 | LINFlexD0_TX | - | Analog |
| 73 | PTA_2 | PTA_2 | ADC0_SE16 | PTA_2 | eTMR3_CH0 | I2C0_SDA | EWDG_OUT_b | SENT_RX_IN1 | LINFlexD0_RX | - | Analog |
| 74 | PTB_11 | PTB_11 | - | PTB_11 | eTMR3_CH3 | - | - | - | - | - | GPIO |
| 75 | PTB_10 | PTB_10 | - | PTB_10 | eTMR3_CH2 | - | - | - | - | - | GPIO |
| 76 | PTB_9 | PTB_9 | - | PTB_9 | eTMR3_CH1 | - | - | - | - | - | GPIO |
| 77 | PTB_8 | PTB_8 | - | PTB_8 | eTMR3_CH0 | - | - | - | - | - | GPIO |
| 78 | PTA_1 | PTA_1 | ADC0_SE1/ACMP0_IN1 | PTA_1 | eTMR1_CH1 | - | - | eTMR1_QD_PHA | - | TMU_OUT0 | Analog |
| 79 | PTA_0 | PTA_0 | ADC0_SE0/ACMP0_IN0 | PTA_0 | eTMR2_CH1 | - | - | eTMR2_QD_PHA | - | TMU_OUT3 | Analog |
| 80 | PTC_7 | PTC_7 | ADC0_SE21 | PTC_7 | LINFlexD1_TX | CAN1_TX | eTMR3_CH3 | - | eTMR1_QD_PHA | - | Analog |
| 81 | PTC_6 | PTC_6 | ADC0_SE20 | PTC_6 | LINFlexD1_RX | CAN1_RX | eTMR3_CH2 | - | eTMR1_QD_PHB | - | Analog |
| 82 | PTA_16 | PTA_16 | ADC0_SE29 | PTA_16 | eTMR1_CH3 | SPI1_PCS2 | - | - | - | - | Analog |
| 83 | PTA_15 | PTA_15 | ADC0_SE28 | PTA_15 | eTMR1_CH2 | SPI0_PCS3 | SPI2_PCS3 | - | - | - | Analog |
| 84 | PTE_6 | PTE_6 | ADC0_SE27 | PTE_6 | SPI0_PCS2 | - | eTMR3_CH7 | SENT_RX_IN1 | ETM_TRACE_D2 | ETM_TRACE_CLKOUT | Analog |
| 85 | PTE_2 | PTE_2 | ADC0_SE26 | PTE_2 | SPI0_SOUT | lpTMR0_ALT3 | eTMR3_CH6 | - | ETM_TRACE_D3 | - | Analog |
| 86 | VSS | VSS | VSS | - | - | - | - | - | - | - | Power |
| 87 | VDD | VDD | VDD | - | - | - | - | - | - | - | Power |
| 88 | PTA_14 | PTA_14 | - | PTA_14 | eTMR0_FLT0 | eTMR3_FLT1 | EWDG_IN | - | eTMR1_FLT0 | - | GPIO |
| 89 | PTA_13 | PTA_13 | - | PTA_13 | eTMR1_CH7 | CAN1_TX | SPI3_PCS0 | - | eTMR2_QD_PHA | - | GPIO |
| 90 | PTA_12 | PTA_12 | - | PTA_12 | eTMR1_CH6 | CAN1_RX | SPI3_SCK | - | eTMR2_QD_PHB | - | GPIO |
| 91 | PTA_11 | PTA_11 | - | PTA_11 | eTMR1_CH5 | - | SPI3_SIN | ACMP0_ACTIVE | - | - | GPIO |
| 92 | PTA_10 | PTA_10 | - | PTA_10 | eTMR1_CH4 | - | SPI3_SOUT | - | - | JTAG_TDO/SWD_SWO | GPIO |
| 93 | PTE_1 | PTE_1 | - | PTE_1 | SPI0_SIN | - | SENT_RX_IN0 | SPI1_PCS0 | eTMR1_FLT1 | - | GPIO |
| 94 | PTE_0 | PTE_0 | - | PTE_0 | SPI0_SCK | TCLK_IN1 | - | SPI1_SOUT | eTMR1_FLT2 | - | GPIO |
| 95 | PTC_5 | PTC_5 | - | PTC_5 | eTMR2_CH0 | RTC_CLKOUT | SPI3_PCS1 | - | eTMR2_QD_PHB | JTAG_TDI | GPIO |
| 96 | PTC_4 | PTC_4 | ACMP0_IN2 | PTC_4 | eTMR1_CH0 | RTC_CLKOUT | - | EWDG_IN | eTMR1_QD_PHB | JTAG_TCK/SWD_CLK | Analog |
| 97 | PTA_5 | PTA_5 | - | PTA_5 | - | TCLK_IN1 | - | - | - | RESET_b | GPIO |
| 98 | PTA_4 | PTA_4 | - | PTA_4 | - | - | ACMP0_OUT | EWDG_OUT_b | - | JTAG_TMS/SWD_IO | GPIO |
| 99 | PTA_9 | PTA_9 | - | PTA_9 | LINFlexD2_TX | SPI2_PCS0 | - | eTMR3_FLT2 | eTMR1_FLT3 | - | GPIO |
| 100 | PTA_8 | PTA_8 | - | PTA_8 | LINFlexD2_RX | SPI2_SOUT | - | eTMR3_FLT3 | - | - | GPIO |

---

## 附录：封装引脚数对照

| 封装 | 引脚数 | VDD/VSS引脚对 | OSC引脚 | 调试接口引脚 |
|------|--------|---------------|---------|-------------|
| 64LQFP | 64 | PIN7/PIN10, PIN40/PIN41 | PIN11(EXTAL)/PIN12(XTAL) | PIN63(RST)/PIN64(SWD_IO)/PIN62(SWD_CLK) |
| 100LQFP | 100 | PIN10/PIN14, PIN38/PIN37, PIN61/PIN60, PIN87/PIN86 | PIN15(EXTAL)/PIN16(XTAL) | PIN95(RST)/PIN98(SWD_IO)/PIN96(SWD_CLK) |

---

## 版本信息

| Version | Author | Description |
|---------|--------|-------------|
| V1.0 | Auto-generated | 基于YTM32B1MD1x_PINMUX_V1.0生成，按引脚编号排序 |

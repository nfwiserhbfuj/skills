# YTM32B1ME0x 各封装PINMUX表（按引脚编号排序）

**文档说明**：本文档为YTM32B1ME0x芯片各封装的PINMUX表，每个封装按引脚编号1~N排序，方便硬件设计和审查使用。

**原始文档**：YTM32B1ME0x_PINMUX_V1.0.md

**支持封装**：144LQFP、100LQFP、64LQFP

## 1. 144LQFP 封装

| PIN | NAME | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 | Default State |
|-----|------|------|------|------|------|------|------|------|------|---------------|
| 1 | PTE_16 | - | PTE_16 | - | SPI2_SIN | eTMR2_CH7 | eTMR4_FLT0 | - | TMU_OUT7 | - |
| 2 | PTE_15 | - | PTE_15 | - | SPI2_SCK | eTMR2_CH6 | eTMR4_FLT1 | - | TMU_OUT6 | - |
| 3 | VDD11 | VDD11 | - | - | - | - | - | - | - | - |
| 4 | VDD25 | VDD25 | - | - | - | - | - | - | - | - |
| 5 | PTE_11 | - | PTE_11 | SPI2_PCS0 | LPTMR0_ALT1 | eTMR2_CH5 | LINFlexD3_TX | ETM_TRACE_D0 | TMU_OUT5 | WKU[0] |
| 6 | PTE_10 | - | PTE_10 | SCU_CLKOUT | SPI2_PCS1 | eTMR2_CH4 | LINFlexD3_RX | - | TMU_OUT4 | WKU[1] |
| 7 | PTE_13 | - | PTE_13 | eTMR4_CH5 | SPI2_PCS2 | eTMR2_FLT0 | - | - | - | - |
| 8 | PTE_5 | - | PTE_5 | TCLK_IN2 | eTMR2_QD_PHA | eTMR2_CH3 | CAN0_TX | - | EWDG_IN | WKU[2] |
| 9 | PTE_4 | - | PTE_4 | ETM_TRACE_D1 | eTMR2_QD_PHB | eTMR2_CH2 | CAN0_RX | - | EWDG_OUT_b | WKU[3] |
| 10 | PTA_25 | - | PTA_25 | eTMR5_CH0 | - | - | - | - | - | - |
| 11 | VDD | VDD | - | - | - | - | - | - | - | - |
| 12 | VSS | VSS | - | - | - | - | - | - | - | - |
| 13 | VDDA | VDDA | - | - | - | - | - | - | - | - |
| 14 | VREFH | VREFH | - | - | - | - | - | - | - | - |
| 15 | VREFL | VREFL | - | - | - | - | - | - | - | - |
| 16 | VSS | VSS | - | - | - | - | - | - | - | - |
| 17 | PTB_7 | EXTAL | PTB_7 | I2C0_SCL | - | SPI3_SCK | eTMR4_FLT3 | - | TMU_OUT2 | - |
| 18 | PTB_6 | XTAL | PTB_6 | I2C0_SDA | - | SPI3_SIN | eTMR4_FLT2 | - | TMU_OUT1 | - |
| 19 | PTA_26 | - | PTA_26 | eTMR5_CH1 | SPI1_PCS0 | SPI0_PCS0 | - | - | - | - |
| 20 | PTE_14 | - | PTE_14 | eTMR0_FLT1 | - | eTMR2_FLT1 | - | - | - | - |
| 21 | PTE_3 | - | PTE_3 | eTMR0_FLT0 | SPI1_SIN | eTMR2_FLT0 | SPI3_SOUT | TMU_IN6 | ACMP0_OUT | WKU[4] |
| 22 | PTA_27 | - | PTA_27 | eTMR5_CH2 | SPI1_SOUT | LINFlexD0_TX | CAN0_TX | - | - | - |
| 23 | PTE_12 | - | PTE_12 | eTMR0_FLT3 | LINFlexD2_TX | eTMR5_FLT0 | SPI3_PCS0 | - | - | - |
| 24 | PTA_28 | - | PTA_28 | eTMR5_CH3 | SPI1_SCK | LINFlexD0_RX | CAN0_RX | - | - | - |
| 25 | PTD_17 | - | PTD_17 | eTMR0_FLT2 | LINFlexD2_RX | eTMR5_FLT1 | - | - | - | - |
| 26 | PTA_29 | - | PTA_29 | eTMR5_CH4 | - | LINFlexD2_TX | SPI1_SIN | - | - | - |
| 27 | PTA_30 | - | PTA_30 | eTMR5_CH5 | LINFlexD2_RX | SPI0_SOUT | - | - | - | - |
| 28 | PTD_16 | EXTAL32 | PTD_16 | eTMR0_CH1 | CAN4_TX | SPI0_SIN | ACMP0_ACTIVE | ETM_TRACE_D2 | ETM_TRACE_CLKOUT | - |
| 29 | PTD_15 | XTAL32 | PTD_15 | eTMR0_CH0 | CAN4_RX | SPI0_SCK | - | ETM_TRACE_D3 | - | - |
| 30 | PTE_9 | - | PTE_9 | eTMR0_CH7 | SPI1_SCK | I2C2_SDA | - | - | - | WKU[7] |
| 31 | VSS | VSS | - | - | - | - | - | - | - | - |
| 32 | VDD | VDD | - | - | - | - | - | - | - | - |
| 33 | PTA_31 | - | PTA_31 | eTMR5_CH6 | - | SPI0_PCS1 | - | - | - | - |
| 34 | PTD_14 | - | PTD_14 | eTMR2_CH5 | LINFlexD1_TX | - | SPI5_PCS3 | - | SCU_CLKOUT | - |
| 35 | PTD_13 | - | PTD_13 | eTMR2_CH4 | LINFlexD1_RX | - | SPI5_PCS2 | - | RTC_CLKOUT | - |
| 36 | PTB_18 | ADC0_SE16 | PTB_18 | eTMR5_CH7 | - | SPI1_PCS1 | - | - | - | - |
| 37 | PTB_20 | ADC0_SE17 | PTB_20 | LINFlexD3_TX | - | - | I2C1_SDA | - | - | - |
| 38 | PTB_21 | ADC0_SE18 | PTB_21 | LINFlexD3_RX | - | - | I2C1_SCL | - | - | - |
| 39 | PTE_8 | ACMP0_IN3 | PTE_8 | eTMR0_CH6 | - | I2C2_SCL | SPI3_PCS1 | - | - | WKU[8] |
| 40 | PTB_5 | - | PTB_5 | eTMR0_CH5 | SPI0_PCS1 | SPI0_PCS0 | SCU_CLKOUT | TMU_IN0 | - | - |
| 41 | PTB_4 | - | PTB_4 | eTMR0_CH4 | SPI0_SOUT | - | - | TMU_IN1 | - | - |
| 42 | PTC_3 | ADC0_SE11/ACMP0_IN4 | PTC_3 | eTMR0_CH3 | CAN0_TX | LINFlexD0_TX | SPI4_PCS0 | - | - | WKU[9] |
| 43 | PTC_2 | ADC0_SE10/ACMP0_IN5 | PTC_2 | eTMR0_CH2 | CAN0_RX | LINFlexD0_RX | SPI4_SCK | ETM_TRACE_CLKOUT | - | WKU[10] |
| 44 | PTD_7 | ACMP0_IN6 | PTD_7 | LINFlexD2_TX | eTMR0_CH3 | eTMR2_FLT3 | SPI4_SIN | ETM_TRACE_D0 | - | - |
| 45 | PTD_6 | ACMP0_IN7 | PTD_6 | LINFlexD2_RX | eTMR0_CH2 | eTMR2_FLT2 | SPI4_SOUT | - | - | - |
| 46 | PTD_5 | - | PTD_5 | eTMR2_CH3 | LPTMR0_ALT2 | eTMR2_FLT1 | SPI4_PCS1 | TMU_IN7 | - | WKU[11] |
| 47 | PTD_12 | - | PTD_12 | eTMR2_CH2 | - | ETM_TRACE_D1 | SPI5_SIN | - | - | - |
| 48 | PTD_11 | - | PTD_11 | eTMR2_CH1 | eTMR2_QD_PHA | ETM_TRACE_D2 | SPI5_SOUT | - | - | - |
| 49 | PTD_10 | - | PTD_10 | eTMR2_CH0 | eTMR2_QD_PHB | ETM_TRACE_D3 | SPI5_SCK | SCU_CLKOUT | - | - |
| 50 | VSS | VSS | - | - | - | - | - | - | - | - |
| 51 | VDD | VDD | - | - | - | - | - | - | - | - |
| 52 | PTC_1 | ADC0_SE9 | PTC_1 | eTMR0_CH1 | SPI2_SOUT | CAN3_TX | - | eTMR1_CH7 | - | WKU[12] |
| 53 | PTC_0 | ADC0_SE8 | PTC_0 | eTMR0_CH0 | SPI2_SIN | CAN3_RX | - | eTMR1_CH6 | - | WKU[13] |
| 54 | PTD_9 | - | PTD_9 | LINFlexD4_TX | - | eTMR2_FLT3 | - | eTMR1_CH5 | - | - |
| 55 | PTD_8 | - | PTD_8 | LINFlexD4_RX | - | eTMR2_FLT2 | - | eTMR1_CH4 | - | - |
| 56 | PTC_17 | ADC0_SE15 | PTC_17 | eTMR1_FLT3 | CAN2_TX | SPI4_PCS0 | eTMR2_CH1 | - | - | - |
| 57 | PTC_16 | ADC0_SE14 | PTC_16 | eTMR1_FLT2 | CAN2_RX | SPI4_SCK | eTMR2_CH0 | - | - | - |
| 58 | PTB_22 | ADC0_SE19 | PTB_22 | - | - | - | LINFlexD1_TX | - | - | - |
| 59 | PTC_15 | ADC0_SE13 | PTC_15 | eTMR1_CH3 | SPI2_SCK | SPI4_SIN | LINFlexD4_TX | TMU_IN8 | - | WKU[14] |
| 60 | PTB_23 | ADC0_SE20 | PTB_23 | - | LINFlexD1_RX | - | - | - | - | - |
| 61 | PTC_14 | ADC0_SE12 | PTC_14 | eTMR1_CH2 | SPI2_PCS0 | SPI4_SOUT | LINFlexD4_RX | TMU_IN9 | - | WKU[15] |
| 62 | PTB_25 | ADC0_SE21 | PTB_25 | - | - | SPI4_PCS1 | SPI2_PCS0 | - | - | - |
| 63 | PTB_3 | ADC0_SE7 | PTB_3 | eTMR1_CH1 | SPI0_SIN | eTMR1_QD_PHA | - | TMU_IN2 | - | - |
| 64 | PTB_27 | ADC0_SE22 | PTB_27 | eTMR5_FLT2 | - | - | SPI2_SOUT | - | - | - |
| 65 | PTB_28 | ADC0_SE23 | PTB_28 | eTMR5_FLT3 | - | - | SPI2_SIN | - | - | - |
| 66 | VSS | VSS | - | - | - | - | - | - | - | - |
| 67 | VDD | VDD | - | - | - | - | - | - | - | - |
| 68 | PTB_2 | ADC0_SE6 | PTB_2 | eTMR1_CH0 | SPI0_SCK | eTMR1_QD_PHB | - | TMU_IN3 | - | - |
| 69 | PTB_29 | - | PTB_29 | - | - | - | SPI2_SCK | - | - | - |
| 70 | PTC_13 | - | PTC_13 | eTMR3_CH7 | eTMR2_CH7 | - | - | - | - | - |
| 71 | PTC_12 | - | PTC_12 | eTMR3_CH6 | eTMR2_CH6 | - | - | - | - | - |
| 72 | PTC_19 | - | PTC_19 | - | - | - | SPI2_PCS1 | - | - | - |
| 73 | PTC_23 | - | PTC_23 | SPI0_SCK | - | - | - | - | - | - |
| 74 | PTC_11 | - | PTC_11 | eTMR3_CH5 | eTMR4_CH2 | CAN5_TX | - | TMU_IN10 | - | - |
| 75 | PTC_10 | - | PTC_10 | eTMR3_CH4 | - | CAN5_RX | - | TMU_IN11 | - | - |
| 76 | PTC_27 | - | PTC_27 | eTMR4_CH4 | - | - | - | - | - | - |
| 77 | PTB_1 | ADC0_SE5 | PTB_1 | LINFlexD0_TX | SPI0_SOUT | TCLK_IN0 | CAN0_TX | eTMR4_CH5 | - | WKU[16] |
| 78 | PTB_0 | ADC0_SE4 | PTB_0 | LINFlexD0_RX | SPI0_PCS0 | LPTMR0_ALT3 | CAN0_RX | eTMR4_CH6 | - | WKU[17] |
| 79 | PTC_28 | - | PTC_28 | eTMR4_CH7 | - | - | - | - | - | - |
| 80 | PTC_9 | - | PTC_9 | LINFlexD1_TX | eTMR1_FLT1 | eTMR5_CH0 | CAN4_TX | SPI5_PCS1 | - | - |
| 81 | PTC_8 | - | PTC_8 | LINFlexD1_RX | eTMR1_FLT0 | eTMR5_CH1 | CAN4_RX | SPI5_PCS0 | - | - |
| 82 | PTC_29 | - | PTC_29 | eTMR5_CH2 | - | - | - | - | - | - |
| 83 | PTA_7 | ADC0_SE3 | PTA_7 | eTMR0_FLT2 | eTMR5_CH3 | RTC_CLKIN | I2C2_SCL | SPI5_SCK | - | WKU[18] |
| 84 | PTC_30 | - | PTC_30 | eTMR5_CH4 | - | - | - | - | - | - |
| 85 | PTA_6 | ADC0_SE2 | PTA_6 | eTMR0_FLT1 | SPI1_PCS1 | eTMR5_CH5 | I2C2_SDA | SPI5_SIN | - | WKU[19] |
| 86 | PTC_31 | - | PTC_31 | eTMR5_CH6 | - | - | - | - | - | - |
| 87 | PTE_7 | - | PTE_7 | eTMR0_CH7 | eTMR3_FLT0 | - | - | SPI5_SOUT | - | - |
| 88 | PTD_18 | ADC1_SE16 | PTD_18 | eTMR5_CH7 | - | CAN5_TX | - | - | - | - |
| 89 | PTD_19 | ADC1_SE17 | PTD_19 | - | - | CAN5_RX | - | - | - | - |
| 90 | VSS | VSS | - | - | - | - | - | - | - | - |
| 91 | VDD | VDD | - | - | - | - | - | - | - | - |
| 92 | PTA_17 | - | PTA_17 | eTMR0_CH6 | eTMR3_FLT0 | EWDG_OUT_b | eTMR5_FLT0 | - | - | - |
| 93 | PTB_17 | - | PTB_17 | eTMR0_CH5 | SPI1_PCS3 | eTMR5_FLT1 | - | - | - | - |
| 94 | PTB_16 | ADC1_SE15 | PTB_16 | eTMR0_CH4 | SPI1_SOUT | - | - | - | - | - |
| 95 | PTB_15 | ADC1_SE14 | PTB_15 | eTMR0_CH3 | SPI1_SIN | - | - | - | - | - |
| 96 | PTB_14 | ADC1_SE9 | PTB_14 | eTMR0_CH2 | SPI1_SCK | - | - | - | - | - |
| 97 | PTB_13 | ADC1_SE8 | PTB_13 | eTMR0_CH1 | eTMR3_FLT1 | CAN2_TX | - | - | - | WKU[20] |
| 98 | PTB_12 | ADC1_SE7 | PTB_12 | eTMR0_CH0 | eTMR3_FLT2 | CAN2_RX | - | - | - | WKU[21] |
| 99 | PTD_22 | ADC1_SE18 | PTD_22 | eTMR4_FLT2 | - | - | - | - | - | - |
| 100 | PTD_4 | ADC1_SE6 | PTD_4 | eTMR0_FLT3 | eTMR3_FLT3 | - | - | SPI5_PCS2 | - | - |
| 101 | PTD_3 | ADC1_SE3 | PTD_3 | eTMR3_CH5 | SPI1_PCS0 | I2C1_SCL | CAN5_TX | TMU_IN4 | NMI_b | WKU[22] |
| 102 | PTD_2 | ADC1_SE2 | PTD_2 | eTMR3_CH4 | SPI1_SOUT | I2C1_SDA | CAN5_RX | TMU_IN5 | - | WKU[23] |
| 103 | PTD_23 | ADC1_SE19 | PTD_23 | eTMR4_FLT3 | - | - | - | - | - | - |
| 104 | PTA_3 | ADC1_SE1 | PTA_3 | eTMR3_CH1 | I2C0_SCL | EWDG_IN | - | LINFlexD0_TX | - | WKU[24] |
| 105 | PTA_2 | ADC1_SE0 | PTA_2 | eTMR3_CH0 | I2C0_SDA | EWDG_OUT_b | - | LINFlexD0_RX | - | WKU[25] |
| 106 | PTD_24 | ADC1_SE20 | PTD_24 | - | - | - | - | - | - | - |
| 107 | PTB_11 | - | PTB_11 | eTMR3_CH3 | LINFlexD5_TX | - | - | - | - | - |
| 108 | PTB_10 | - | PTB_10 | eTMR3_CH2 | LINFlexD5_RX | - | - | - | - | - |
| 109 | PTB_9 | - | PTB_9 | eTMR3_CH1 | - | - | - | - | - | - |
| 110 | PTD_27 | ADC1_SE21 | PTD_27 | eTMR5_FLT2 | - | - | - | - | - | - |
| 111 | PTB_8 | - | PTB_8 | eTMR3_CH0 | - | - | - | - | - | - |
| 112 | PTD_28 | ADC1_SE22 | PTD_28 | eTMR5_FLT3 | - | - | - | - | - | - |
| 113 | PTA_1 | ADC0_SE1/ACMP0_IN1 | PTA_1 | eTMR1_CH1 | LINFlexD5_TX | - | eTMR1_QD_PHA | - | TMU_OUT0 | - |
| 114 | PTD_29 | ADC1_SE23 | PTD_29 | - | - | - | - | - | - | - |
| 115 | PTA_0 | ADC0_SE0/ACMP0_IN0 | PTA_0 | eTMR2_CH1 | LINFlexD5_RX | - | eTMR2_QD_PHA | - | TMU_OUT3 | - |
| 116 | PTD_30 | - | PTD_30 | - | - | - | - | - | - | - |
| 117 | PTC_7 | ADC1_SE5 | PTC_7 | LINFlexD1_TX | CAN1_TX | eTMR3_CH3 | - | eTMR1_QD_PHA | - | WKU[26] |
| 118 | PTC_6 | ADC1_SE4 | PTC_6 | LINFlexD1_RX | CAN1_RX | eTMR3_CH2 | - | eTMR1_QD_PHB | - | WKU[27] |
| 119 | PTA_16 | ADC1_SE13 | PTA_16 | eTMR1_CH3 | SPI1_PCS2 | - | - | - | - | - |
| 120 | PTA_15 | ADC1_SE12 | PTA_15 | eTMR1_CH2 | SPI0_PCS3 | SPI2_PCS3 | - | - | - | - |
| 121 | PTE_6 | ADC1_SE11 | PTE_6 | SPI0_PCS2 | - | eTMR3_CH7 | - | ETM_TRACE_D2 | ETM_TRACE_CLKOUT | WKU[28] |
| 122 | PTE_2 | ADC1_SE10 | PTE_2 | SPI0_SOUT | LPTMR0_ALT3 | eTMR3_CH6 | - | ETM_TRACE_D3 | - | WKU[29] |
| 123 | VSS | VSS | - | - | - | - | - | - | - | - |
| 124 | VDD | VDD | - | - | - | - | - | - | - | - |
| 125 | PTE_19 | - | PTE_19 | - | - | - | - | - | - | - |
| 126 | PTE_20 | - | PTE_20 | eTMR4_CH0 | - | - | - | - | - | - |
| 127 | PTA_14 | - | PTA_14 | eTMR0_FLT0 | eTMR3_FLT1 | EWDG_IN | - | eTMR1_FLT0 | - | - |
| 128 | PTE_21 | - | PTE_21 | eTMR4_CH1 | - | - | - | - | - | - |
| 129 | PTE_22 | - | PTE_22 | eTMR4_CH2 | - | - | - | - | - | - |
| 130 | PTA_13 | - | PTA_13 | eTMR1_CH7 | CAN1_TX | SPI3_PCS0 | - | eTMR2_QD_PHA | - | WKU[30] |
| 131 | PTE_23 | - | PTE_23 | eTMR4_CH3 | - | - | - | - | - | - |
| 132 | PTE_24 | - | PTE_24 | eTMR4_CH4 | CAN2_TX | - | - | - | - | - |
| 133 | PTE_25 | - | PTE_25 | eTMR4_CH5 | CAN2_RX | - | - | - | - | - |
| 134 | PTA_12 | - | PTA_12 | eTMR1_CH6 | CAN1_RX | SPI3_SCK | - | eTMR2_QD_PHB | - | WKU[31] |
| 135 | PTA_11 | - | PTA_11 | eTMR1_CH5 | - | SPI3_SIN | ACMP0_ACTIVE | - | - | - |
| 136 | PTA_10 | - | PTA_10 | eTMR1_CH4 | - | SPI3_SOUT | - | - | JTAG_TDO_SWD_SWO | - |
| 137 | PTE_1 | - | PTE_1 | SPI0_SIN | - | - | SPI1_PCS0 | eTMR1_FLT1 | - | WKU[5] |
| 138 | PTE_0 | - | PTE_0 | SPI0_SCK | TCLK_IN1 | - | SPI1_SOUT | eTMR1_FLT2 | - | WKU[6] |
| 139 | PTC_5 | - | PTC_5 | eTMR2_CH0 | RTC_CLKOUT | SPI3_PCS1 | - | eTMR2_QD_PHB | JTAG_TDI | - |
| 140 | PTC_4 | ACMP0_IN2 | PTC_4 | eTMR1_CH0 | RTC_CLKOUT | - | EWDG_IN | eTMR1_QD_PHB | JTAG_TCK_SWD_CLK | - |
| 141 | PTA_5 | - | PTA_5 | CAN3_TX | TCLK_IN1 | - | - | - | RESET_b | - |
| 142 | PTA_4 | - | PTA_4 | CAN3_RX | - | ACMP0_OUT | EWDG_OUT_b | - | JTAG_TMS_SWD_IO | - |
| 143 | PTA_9 | - | PTA_9 | LINFlexD2_TX | SPI2_PCS0 | - | eTMR3_FLT2 | eTMR1_FLT3 | eTMR4_FLT0 | - |
| 144 | PTA_8 | - | PTA_8 | LINFlexD2_RX | SPI2_SOUT | - | eTMR3_FLT3 | eTMR4_FLT1 | - | - |

## 2. 100LQFP 封装

| PIN | NAME | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 | Default State |
|-----|------|------|------|------|------|------|------|------|------|---------------|
| 1 | PTE_16 | - | PTE_16 | - | SPI2_SIN | eTMR2_CH7 | eTMR4_FLT0 | - | TMU_OUT7 | - |
| 2 | PTE_15 | - | PTE_15 | - | SPI2_SCK | eTMR2_CH6 | eTMR4_FLT1 | - | TMU_OUT6 | - |
| 3 | VDD11 | VDD11 | - | - | - | - | - | - | - | - |
| 4 | VDD25 | VDD25 | - | - | - | - | - | - | - | - |
| 5 | PTE_11 | - | PTE_11 | SPI2_PCS0 | LPTMR0_ALT1 | eTMR2_CH5 | LINFlexD3_TX | ETM_TRACE_D0 | TMU_OUT5 | WKU[0] |
| 6 | PTE_10 | - | PTE_10 | SCU_CLKOUT | SPI2_PCS1 | eTMR2_CH4 | LINFlexD3_RX | - | TMU_OUT4 | WKU[1] |
| 7 | PTE_13 | - | PTE_13 | eTMR4_CH5 | SPI2_PCS2 | eTMR2_FLT0 | - | - | - | - |
| 8 | PTE_5 | - | PTE_5 | TCLK_IN2 | eTMR2_QD_PHA | eTMR2_CH3 | CAN0_TX | - | EWDG_IN | WKU[2] |
| 9 | PTE_4 | - | PTE_4 | ETM_TRACE_D1 | eTMR2_QD_PHB | eTMR2_CH2 | CAN0_RX | - | EWDG_OUT_b | WKU[3] |
| 10 | VDD | VDD | - | - | - | - | - | - | - | - |
| 11 | VDDA | VDDA | - | - | - | - | - | - | - | - |
| 12 | VREFH | VREFH | - | - | - | - | - | - | - | - |
| 13 | VREFL | VREFL | - | - | - | - | - | - | - | - |
| 14 | VSS | VSS | - | - | - | - | - | - | - | - |
| 15 | PTB_7 | EXTAL | PTB_7 | I2C0_SCL | - | SPI3_SCK | eTMR4_FLT3 | - | TMU_OUT2 | - |
| 16 | PTB_6 | XTAL | PTB_6 | I2C0_SDA | - | SPI3_SIN | eTMR4_FLT2 | - | TMU_OUT1 | - |
| 17 | PTE_14 | - | PTE_14 | eTMR0_FLT1 | - | eTMR2_FLT1 | - | - | - | - |
| 18 | PTE_3 | - | PTE_3 | eTMR0_FLT0 | SPI1_SIN | eTMR2_FLT0 | SPI3_SOUT | TMU_IN6 | ACMP0_OUT | WKU[4] |
| 19 | PTE_12 | - | PTE_12 | eTMR0_FLT3 | LINFlexD2_TX | eTMR5_FLT0 | SPI3_PCS0 | - | - | - |
| 20 | PTD_17 | - | PTD_17 | eTMR0_FLT2 | LINFlexD2_RX | eTMR5_FLT1 | - | - | - | - |
| 21 | PTD_16 | EXTAL32 | PTD_16 | eTMR0_CH1 | CAN4_TX | SPI0_SIN | ACMP0_ACTIVE | ETM_TRACE_D2 | ETM_TRACE_CLKOUT | - |
| 22 | PTD_15 | XTAL32 | PTD_15 | eTMR0_CH0 | CAN4_RX | SPI0_SCK | - | ETM_TRACE_D3 | - | - |
| 23 | PTE_9 | - | PTE_9 | eTMR0_CH7 | SPI1_SCK | I2C2_SDA | - | - | - | WKU[7] |
| 24 | PTD_14 | - | PTD_14 | eTMR2_CH5 | LINFlexD1_TX | - | SPI5_PCS3 | - | SCU_CLKOUT | - |
| 25 | PTD_13 | - | PTD_13 | eTMR2_CH4 | LINFlexD1_RX | - | SPI5_PCS2 | - | RTC_CLKOUT | - |
| 26 | PTE_8 | ACMP0_IN3 | PTE_8 | eTMR0_CH6 | - | I2C2_SCL | SPI3_PCS1 | - | - | WKU[8] |
| 27 | PTB_5 | - | PTB_5 | eTMR0_CH5 | SPI0_PCS1 | SPI0_PCS0 | SCU_CLKOUT | TMU_IN0 | - | - |
| 28 | PTB_4 | - | PTB_4 | eTMR0_CH4 | SPI0_SOUT | - | - | TMU_IN1 | - | - |
| 29 | PTC_3 | ADC0_SE11/ACMP0_IN4 | PTC_3 | eTMR0_CH3 | CAN0_TX | LINFlexD0_TX | SPI4_PCS0 | - | - | WKU[9] |
| 30 | PTC_2 | ADC0_SE10/ACMP0_IN5 | PTC_2 | eTMR0_CH2 | CAN0_RX | LINFlexD0_RX | SPI4_SCK | ETM_TRACE_CLKOUT | - | WKU[10] |
| 31 | PTD_7 | ACMP0_IN6 | PTD_7 | LINFlexD2_TX | eTMR0_CH3 | eTMR2_FLT3 | SPI4_SIN | ETM_TRACE_D0 | - | - |
| 32 | PTD_6 | ACMP0_IN7 | PTD_6 | LINFlexD2_RX | eTMR0_CH2 | eTMR2_FLT2 | SPI4_SOUT | - | - | - |
| 33 | PTD_5 | - | PTD_5 | eTMR2_CH3 | LPTMR0_ALT2 | eTMR2_FLT1 | SPI4_PCS1 | TMU_IN7 | - | WKU[11] |
| 34 | PTD_12 | - | PTD_12 | eTMR2_CH2 | - | ETM_TRACE_D1 | SPI5_SIN | - | - | - |
| 35 | PTD_11 | - | PTD_11 | eTMR2_CH1 | eTMR2_QD_PHA | ETM_TRACE_D2 | SPI5_SOUT | - | - | - |
| 36 | PTD_10 | - | PTD_10 | eTMR2_CH0 | eTMR2_QD_PHB | ETM_TRACE_D3 | SPI5_SCK | SCU_CLKOUT | - | - |
| 37 | VSS | VSS | - | - | - | - | - | - | - | - |
| 38 | VDD | VDD | - | - | - | - | - | - | - | - |
| 39 | PTC_1 | ADC0_SE9 | PTC_1 | eTMR0_CH1 | SPI2_SOUT | CAN3_TX | - | eTMR1_CH7 | - | WKU[12] |
| 40 | PTC_0 | ADC0_SE8 | PTC_0 | eTMR0_CH0 | SPI2_SIN | CAN3_RX | - | eTMR1_CH6 | - | WKU[13] |
| 41 | PTD_9 | - | PTD_9 | LINFlexD4_TX | - | eTMR2_FLT3 | - | eTMR1_CH5 | - | - |
| 42 | PTD_8 | - | PTD_8 | LINFlexD4_RX | - | eTMR2_FLT2 | - | eTMR1_CH4 | - | - |
| 43 | PTC_17 | ADC0_SE15 | PTC_17 | eTMR1_FLT3 | CAN2_TX | SPI4_PCS0 | eTMR2_CH1 | - | - | - |
| 44 | PTC_16 | ADC0_SE14 | PTC_16 | eTMR1_FLT2 | CAN2_RX | SPI4_SCK | eTMR2_CH0 | - | - | - |
| 45 | PTC_15 | ADC0_SE13 | PTC_15 | eTMR1_CH3 | SPI2_SCK | SPI4_SIN | LINFlexD4_TX | TMU_IN8 | - | WKU[14] |
| 46 | PTC_14 | ADC0_SE12 | PTC_14 | eTMR1_CH2 | SPI2_PCS0 | SPI4_SOUT | LINFlexD4_RX | TMU_IN9 | - | WKU[15] |
| 47 | PTB_3 | ADC0_SE7 | PTB_3 | eTMR1_CH1 | SPI0_SIN | eTMR1_QD_PHA | - | TMU_IN2 | - | - |
| 48 | PTB_2 | ADC0_SE6 | PTB_2 | eTMR1_CH0 | SPI0_SCK | eTMR1_QD_PHB | - | TMU_IN3 | - | - |
| 49 | PTC_13 | - | PTC_13 | eTMR3_CH7 | eTMR2_CH7 | - | - | - | - | - |
| 50 | PTC_12 | - | PTC_12 | eTMR3_CH6 | eTMR2_CH6 | - | - | - | - | - |
| 51 | PTC_11 | - | PTC_11 | eTMR3_CH5 | eTMR4_CH2 | CAN5_TX | - | TMU_IN10 | - | - |
| 52 | PTC_10 | - | PTC_10 | eTMR3_CH4 | - | CAN5_RX | - | TMU_IN11 | - | - |
| 53 | PTB_1 | ADC0_SE5 | PTB_1 | LINFlexD0_TX | SPI0_SOUT | TCLK_IN0 | CAN0_TX | eTMR4_CH5 | - | WKU[16] |
| 54 | PTB_0 | ADC0_SE4 | PTB_0 | LINFlexD0_RX | SPI0_PCS0 | LPTMR0_ALT3 | CAN0_RX | eTMR4_CH6 | - | WKU[17] |
| 55 | PTC_9 | - | PTC_9 | LINFlexD1_TX | eTMR1_FLT1 | eTMR5_CH0 | CAN4_TX | SPI5_PCS1 | - | - |
| 56 | PTC_8 | - | PTC_8 | LINFlexD1_RX | eTMR1_FLT0 | eTMR5_CH1 | CAN4_RX | SPI5_PCS0 | - | - |
| 57 | PTA_7 | ADC0_SE3 | PTA_7 | eTMR0_FLT2 | eTMR5_CH3 | RTC_CLKIN | I2C2_SCL | SPI5_SCK | - | WKU[18] |
| 58 | PTA_6 | ADC0_SE2 | PTA_6 | eTMR0_FLT1 | SPI1_PCS1 | eTMR5_CH5 | I2C2_SDA | SPI5_SIN | - | WKU[19] |
| 59 | PTE_7 | - | PTE_7 | eTMR0_CH7 | eTMR3_FLT0 | - | - | SPI5_SOUT | - | - |
| 60 | VSS | VSS | - | - | - | - | - | - | - | - |
| 61 | VDD | VDD | - | - | - | - | - | - | - | - |
| 62 | PTA_17 | - | PTA_17 | eTMR0_CH6 | eTMR3_FLT0 | EWDG_OUT_b | eTMR5_FLT0 | - | - | - |
| 63 | PTB_17 | - | PTB_17 | eTMR0_CH5 | SPI1_PCS3 | eTMR5_FLT1 | - | - | - | - |
| 64 | PTB_16 | ADC1_SE15 | PTB_16 | eTMR0_CH4 | SPI1_SOUT | - | - | - | - | - |
| 65 | PTB_15 | ADC1_SE14 | PTB_15 | eTMR0_CH3 | SPI1_SIN | - | - | - | - | - |
| 66 | PTB_14 | ADC1_SE9 | PTB_14 | eTMR0_CH2 | SPI1_SCK | - | - | - | - | - |
| 67 | PTB_13 | ADC1_SE8 | PTB_13 | eTMR0_CH1 | eTMR3_FLT1 | CAN2_TX | - | - | - | WKU[20] |
| 68 | PTB_12 | ADC1_SE7 | PTB_12 | eTMR0_CH0 | eTMR3_FLT2 | CAN2_RX | - | - | - | WKU[21] |
| 69 | PTD_4 | ADC1_SE6 | PTD_4 | eTMR0_FLT3 | eTMR3_FLT3 | - | - | SPI5_PCS2 | - | - |
| 70 | PTD_3 | ADC1_SE3 | PTD_3 | eTMR3_CH5 | SPI1_PCS0 | I2C1_SCL | CAN5_TX | TMU_IN4 | NMI_b | WKU[22] |
| 71 | PTD_2 | ADC1_SE2 | PTD_2 | eTMR3_CH4 | SPI1_SOUT | I2C1_SDA | CAN5_RX | TMU_IN5 | - | WKU[23] |
| 72 | PTA_3 | ADC1_SE1 | PTA_3 | eTMR3_CH1 | I2C0_SCL | EWDG_IN | - | LINFlexD0_TX | - | WKU[24] |
| 73 | PTA_2 | ADC1_SE0 | PTA_2 | eTMR3_CH0 | I2C0_SDA | EWDG_OUT_b | - | LINFlexD0_RX | - | WKU[25] |
| 74 | PTB_11 | - | PTB_11 | eTMR3_CH3 | LINFlexD5_TX | - | - | - | - | - |
| 75 | PTB_10 | - | PTB_10 | eTMR3_CH2 | LINFlexD5_RX | - | - | - | - | - |
| 76 | PTB_9 | - | PTB_9 | eTMR3_CH1 | - | - | - | - | - | - |
| 77 | PTB_8 | - | PTB_8 | eTMR3_CH0 | - | - | - | - | - | - |
| 78 | PTA_1 | ADC0_SE1/ACMP0_IN1 | PTA_1 | eTMR1_CH1 | LINFlexD5_TX | - | eTMR1_QD_PHA | - | TMU_OUT0 | - |
| 79 | PTA_0 | ADC0_SE0/ACMP0_IN0 | PTA_0 | eTMR2_CH1 | LINFlexD5_RX | - | eTMR2_QD_PHA | - | TMU_OUT3 | - |
| 80 | PTC_7 | ADC1_SE5 | PTC_7 | LINFlexD1_TX | CAN1_TX | eTMR3_CH3 | - | eTMR1_QD_PHA | - | WKU[26] |
| 81 | PTC_6 | ADC1_SE4 | PTC_6 | LINFlexD1_RX | CAN1_RX | eTMR3_CH2 | - | eTMR1_QD_PHB | - | WKU[27] |
| 82 | PTA_16 | ADC1_SE13 | PTA_16 | eTMR1_CH3 | SPI1_PCS2 | - | - | - | - | - |
| 83 | PTA_15 | ADC1_SE12 | PTA_15 | eTMR1_CH2 | SPI0_PCS3 | SPI2_PCS3 | - | - | - | - |
| 84 | PTE_6 | ADC1_SE11 | PTE_6 | SPI0_PCS2 | - | eTMR3_CH7 | - | ETM_TRACE_D2 | ETM_TRACE_CLKOUT | WKU[28] |
| 85 | PTE_2 | ADC1_SE10 | PTE_2 | SPI0_SOUT | LPTMR0_ALT3 | eTMR3_CH6 | - | ETM_TRACE_D3 | - | WKU[29] |
| 86 | VSS | VSS | - | - | - | - | - | - | - | - |
| 87 | VDD | VDD | - | - | - | - | - | - | - | - |
| 88 | PTA_14 | - | PTA_14 | eTMR0_FLT0 | eTMR3_FLT1 | EWDG_IN | - | eTMR1_FLT0 | - | - |
| 89 | PTA_13 | - | PTA_13 | eTMR1_CH7 | CAN1_TX | SPI3_PCS0 | - | eTMR2_QD_PHA | - | WKU[30] |
| 90 | PTA_12 | - | PTA_12 | eTMR1_CH6 | CAN1_RX | SPI3_SCK | - | eTMR2_QD_PHB | - | WKU[31] |
| 91 | PTA_11 | - | PTA_11 | eTMR1_CH5 | - | SPI3_SIN | ACMP0_ACTIVE | - | - | - |
| 92 | PTA_10 | - | PTA_10 | eTMR1_CH4 | - | SPI3_SOUT | - | - | JTAG_TDO_SWD_SWO | - |
| 93 | PTE_1 | - | PTE_1 | SPI0_SIN | - | - | SPI1_PCS0 | eTMR1_FLT1 | - | WKU[5] |
| 94 | PTE_0 | - | PTE_0 | SPI0_SCK | TCLK_IN1 | - | SPI1_SOUT | eTMR1_FLT2 | - | WKU[6] |
| 95 | PTC_5 | - | PTC_5 | eTMR2_CH0 | RTC_CLKOUT | SPI3_PCS1 | - | eTMR2_QD_PHB | JTAG_TDI | - |
| 96 | PTC_4 | ACMP0_IN2 | PTC_4 | eTMR1_CH0 | RTC_CLKOUT | - | EWDG_IN | eTMR1_QD_PHB | JTAG_TCK_SWD_CLK | - |
| 97 | PTA_5 | - | PTA_5 | CAN3_TX | TCLK_IN1 | - | - | - | RESET_b | - |
| 98 | PTA_4 | - | PTA_4 | CAN3_RX | - | ACMP0_OUT | EWDG_OUT_b | - | JTAG_TMS_SWD_IO | - |
| 99 | PTA_9 | - | PTA_9 | LINFlexD2_TX | SPI2_PCS0 | - | eTMR3_FLT2 | eTMR1_FLT3 | eTMR4_FLT0 | - |
| 100 | PTA_8 | - | PTA_8 | LINFlexD2_RX | SPI2_SOUT | - | eTMR3_FLT3 | eTMR4_FLT1 | - | - |

## 3. 64LQFP 封装

| PIN | NAME | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 | Default State |
|-----|------|------|------|------|------|------|------|------|------|---------------|
| 1 | VDD11 | VDD11 | - | - | - | - | - | - | - | - |
| 2 | VDD25 | VDD25 | - | - | - | - | - | - | - | - |
| 3 | PTE_11 | - | PTE_11 | SPI2_PCS0 | LPTMR0_ALT1 | eTMR2_CH5 | LINFlexD3_TX | ETM_TRACE_D0 | TMU_OUT5 | WKU[0] |
| 4 | PTE_10 | - | PTE_10 | SCU_CLKOUT | SPI2_PCS1 | eTMR2_CH4 | LINFlexD3_RX | - | TMU_OUT4 | WKU[1] |
| 5 | PTE_5 | - | PTE_5 | TCLK_IN2 | eTMR2_QD_PHA | eTMR2_CH3 | CAN0_TX | - | EWDG_IN | WKU[2] |
| 6 | PTE_4 | - | PTE_4 | ETM_TRACE_D1 | eTMR2_QD_PHB | eTMR2_CH2 | CAN0_RX | - | EWDG_OUT_b | WKU[3] |
| 7 | VDD | VDD | - | - | - | - | - | - | - | - |
| 8 | VDDA | VDDA | - | - | - | - | - | - | - | - |
| 9 | VREFH | VREFH | - | - | - | - | - | - | - | - |
| 10 | VSS | VSS | - | - | - | - | - | - | - | - |
| 11 | PTB_7 | EXTAL | PTB_7 | I2C0_SCL | - | SPI3_SCK | eTMR4_FLT3 | - | TMU_OUT2 | - |
| 12 | PTB_6 | XTAL | PTB_6 | I2C0_SDA | - | SPI3_SIN | eTMR4_FLT2 | - | TMU_OUT1 | - |
| 13 | PTE_3 | - | PTE_3 | eTMR0_FLT0 | SPI1_SIN | eTMR2_FLT0 | SPI3_SOUT | TMU_IN6 | ACMP0_OUT | WKU[4] |
| 14 | PTD_16 | EXTAL32 | PTD_16 | eTMR0_CH1 | CAN4_TX | SPI0_SIN | ACMP0_ACTIVE | ETM_TRACE_D2 | ETM_TRACE_CLKOUT | - |
| 15 | PTD_15 | XTAL32 | PTD_15 | eTMR0_CH0 | CAN4_RX | SPI0_SCK | - | ETM_TRACE_D3 | - | - |
| 16 | PTE_9 | - | PTE_9 | eTMR0_CH7 | SPI1_SCK | I2C2_SDA | - | - | - | WKU[7] |
| 17 | PTE_8 | ACMP0_IN3 | PTE_8 | eTMR0_CH6 | - | I2C2_SCL | SPI3_PCS1 | - | - | WKU[8] |
| 18 | PTB_5 | - | PTB_5 | eTMR0_CH5 | SPI0_PCS1 | SPI0_PCS0 | SCU_CLKOUT | TMU_IN0 | - | - |
| 19 | PTB_4 | - | PTB_4 | eTMR0_CH4 | SPI0_SOUT | - | - | TMU_IN1 | - | - |
| 20 | PTC_3 | ADC0_SE11/ACMP0_IN4 | PTC_3 | eTMR0_CH3 | CAN0_TX | LINFlexD0_TX | SPI4_PCS0 | - | - | WKU[9] |
| 21 | PTC_2 | ADC0_SE10/ACMP0_IN5 | PTC_2 | eTMR0_CH2 | CAN0_RX | LINFlexD0_RX | SPI4_SCK | ETM_TRACE_CLKOUT | - | WKU[10] |
| 22 | PTD_7 | ACMP0_IN6 | PTD_7 | LINFlexD2_TX | eTMR0_CH3 | eTMR2_FLT3 | SPI4_SIN | ETM_TRACE_D0 | - | - |
| 23 | PTD_6 | ACMP0_IN7 | PTD_6 | LINFlexD2_RX | eTMR0_CH2 | eTMR2_FLT2 | SPI4_SOUT | - | - | - |
| 24 | PTD_5 | - | PTD_5 | eTMR2_CH3 | LPTMR0_ALT2 | eTMR2_FLT1 | SPI4_PCS1 | TMU_IN7 | - | WKU[11] |
| 25 | PTC_1 | ADC0_SE9 | PTC_1 | eTMR0_CH1 | SPI2_SOUT | CAN3_TX | - | eTMR1_CH7 | - | WKU[12] |
| 26 | PTC_0 | ADC0_SE8 | PTC_0 | eTMR0_CH0 | SPI2_SIN | CAN3_RX | - | eTMR1_CH6 | - | WKU[13] |
| 27 | PTC_17 | ADC0_SE15 | PTC_17 | eTMR1_FLT3 | CAN2_TX | SPI4_PCS0 | eTMR2_CH1 | - | - | - |
| 28 | PTC_16 | ADC0_SE14 | PTC_16 | eTMR1_FLT2 | CAN2_RX | SPI4_SCK | eTMR2_CH0 | - | - | - |
| 29 | PTC_15 | ADC0_SE13 | PTC_15 | eTMR1_CH3 | SPI2_SCK | SPI4_SIN | LINFlexD4_TX | TMU_IN8 | - | WKU[14] |
| 30 | PTC_14 | ADC0_SE12 | PTC_14 | eTMR1_CH2 | SPI2_PCS0 | SPI4_SOUT | LINFlexD4_RX | TMU_IN9 | - | WKU[15] |
| 31 | PTB_3 | ADC0_SE7 | PTB_3 | eTMR1_CH1 | SPI0_SIN | eTMR1_QD_PHA | - | TMU_IN2 | - | - |
| 32 | PTB_2 | ADC0_SE6 | PTB_2 | eTMR1_CH0 | SPI0_SCK | eTMR1_QD_PHB | - | TMU_IN3 | - | - |
| 33 | PTB_1 | ADC0_SE5 | PTB_1 | LINFlexD0_TX | SPI0_SOUT | TCLK_IN0 | CAN0_TX | eTMR4_CH5 | - | WKU[16] |
| 34 | PTB_0 | ADC0_SE4 | PTB_0 | LINFlexD0_RX | SPI0_PCS0 | LPTMR0_ALT3 | CAN0_RX | eTMR4_CH6 | - | WKU[17] |
| 35 | PTC_9 | - | PTC_9 | LINFlexD1_TX | eTMR1_FLT1 | eTMR5_CH0 | CAN4_TX | SPI5_PCS1 | - | - |
| 36 | PTC_8 | - | PTC_8 | LINFlexD1_RX | eTMR1_FLT0 | eTMR5_CH1 | CAN4_RX | SPI5_PCS0 | - | - |
| 37 | PTA_7 | ADC0_SE3 | PTA_7 | eTMR0_FLT2 | eTMR5_CH3 | RTC_CLKIN | I2C2_SCL | SPI5_SCK | - | WKU[18] |
| 38 | PTA_6 | ADC0_SE2 | PTA_6 | eTMR0_FLT1 | SPI1_PCS1 | eTMR5_CH5 | I2C2_SDA | SPI5_SIN | - | WKU[19] |
| 39 | PTE_7 | - | PTE_7 | eTMR0_CH7 | eTMR3_FLT0 | - | - | SPI5_SOUT | - | - |
| 40 | VSS | VSS | - | - | - | - | - | - | - | - |
| 41 | VDD | VDD | - | - | - | - | - | - | - | - |
| 42 | PTB_13 | ADC1_SE8 | PTB_13 | eTMR0_CH1 | eTMR3_FLT1 | CAN2_TX | - | - | - | WKU[20] |
| 43 | PTB_12 | ADC1_SE7 | PTB_12 | eTMR0_CH0 | eTMR3_FLT2 | CAN2_RX | - | - | - | WKU[21] |
| 44 | PTD_4 | ADC1_SE6 | PTD_4 | eTMR0_FLT3 | eTMR3_FLT3 | - | - | SPI5_PCS2 | - | - |
| 45 | PTD_3 | ADC1_SE3 | PTD_3 | eTMR3_CH5 | SPI1_PCS0 | I2C1_SCL | CAN5_TX | TMU_IN4 | NMI_b | WKU[22] |
| 46 | PTD_2 | ADC1_SE2 | PTD_2 | eTMR3_CH4 | SPI1_SOUT | I2C1_SDA | CAN5_RX | TMU_IN5 | - | WKU[23] |
| 47 | PTA_3 | ADC1_SE1 | PTA_3 | eTMR3_CH1 | I2C0_SCL | EWDG_IN | - | LINFlexD0_TX | - | WKU[24] |
| 48 | PTA_2 | ADC1_SE0 | PTA_2 | eTMR3_CH0 | I2C0_SDA | EWDG_OUT_b | - | LINFlexD0_RX | - | WKU[25] |
| 49 | PTA_1 | ADC0_SE1/ACMP0_IN1 | PTA_1 | eTMR1_CH1 | LINFlexD5_TX | - | eTMR1_QD_PHA | - | TMU_OUT0 | - |
| 50 | PTA_0 | ADC0_SE0/ACMP0_IN0 | PTA_0 | eTMR2_CH1 | LINFlexD5_RX | - | eTMR2_QD_PHA | - | TMU_OUT3 | - |
| 51 | PTC_7 | ADC1_SE5 | PTC_7 | LINFlexD1_TX | CAN1_TX | eTMR3_CH3 | - | eTMR1_QD_PHA | - | WKU[26] |
| 52 | PTC_6 | ADC1_SE4 | PTC_6 | LINFlexD1_RX | CAN1_RX | eTMR3_CH2 | - | eTMR1_QD_PHB | - | WKU[27] |
| 53 | PTE_6 | ADC1_SE11 | PTE_6 | SPI0_PCS2 | - | eTMR3_CH7 | - | ETM_TRACE_D2 | ETM_TRACE_CLKOUT | WKU[28] |
| 54 | PTE_2 | ADC1_SE10 | PTE_2 | SPI0_SOUT | LPTMR0_ALT3 | eTMR3_CH6 | - | ETM_TRACE_D3 | - | WKU[29] |
| 55 | PTA_13 | - | PTA_13 | eTMR1_CH7 | CAN1_TX | SPI3_PCS0 | - | eTMR2_QD_PHA | - | WKU[30] |
| 56 | PTA_12 | - | PTA_12 | eTMR1_CH6 | CAN1_RX | SPI3_SCK | - | eTMR2_QD_PHB | - | WKU[31] |
| 57 | PTA_11 | - | PTA_11 | eTMR1_CH5 | - | SPI3_SIN | ACMP0_ACTIVE | - | - | - |
| 58 | PTA_10 | - | PTA_10 | eTMR1_CH4 | - | SPI3_SOUT | - | - | JTAG_TDO_SWD_SWO | - |
| 59 | PTE_1 | - | PTE_1 | SPI0_SIN | - | - | SPI1_PCS0 | eTMR1_FLT1 | - | WKU[5] |
| 60 | PTE_0 | - | PTE_0 | SPI0_SCK | TCLK_IN1 | - | SPI1_SOUT | eTMR1_FLT2 | - | WKU[6] |
| 61 | PTC_5 | - | PTC_5 | eTMR2_CH0 | RTC_CLKOUT | SPI3_PCS1 | - | eTMR2_QD_PHB | JTAG_TDI | - |
| 62 | PTC_4 | ACMP0_IN2 | PTC_4 | eTMR1_CH0 | RTC_CLKOUT | - | EWDG_IN | eTMR1_QD_PHB | JTAG_TCK_SWD_CLK | - |
| 63 | PTA_5 | - | PTA_5 | CAN3_TX | TCLK_IN1 | - | - | - | RESET_b | - |
| 64 | PTA_4 | - | PTA_4 | CAN3_RX | - | ACMP0_OUT | EWDG_OUT_b | - | JTAG_TMS_SWD_IO | - |

## 附录：封装引脚数对照

| 封装 | 引脚数 | VDD/VSS引脚对 | OSC引脚 | 调试接口引脚 |
|------|--------|---------------|---------|-------------|
| 144LQFP | 144 | 7 | 2 | 4 |
| 100LQFP | 100 | 5 | 2 | 4 |
| 64LQFP | 64 | 3 | 2 | 4 |

## 版本信息

| Version | Author | Description |
|---------|--------|-------------|
| V1.0 | Auto-generated | 基于YTM32B1ME0x_PINMUX_V1.0生成，按引脚编号排序 |

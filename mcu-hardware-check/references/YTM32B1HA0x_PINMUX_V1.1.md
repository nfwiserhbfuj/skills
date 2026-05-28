# YTM32B1HA0x 各封装PINMUX表（按引脚编号排序）

**文档说明**：本文档为YTM32B1HA0x芯片各封装的PINMUX表，每个封装按引脚编号1~N排序，方便硬件设计和审查使用。

**原始文档**：YTM32B1HA0x_PINMUX_V1.1.md

**支持封装**：176LQFP、144LQFP、100LQFP

## 1. 176LQFP 封装

| PIN | NAME | Default Function | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 | Default State |
|-----|------|------------------|------|------|------|------|------|------|------|------|---------------|
| 1 | PTA_18 | | | PTA_18 | eTMR4_CH0 | LINFlexD1_TX | SPI1_SOUT | eTMR5_CH0 | | | | SPI6_SOUT | | | | | MPWM2_CH0 | | Tri-State Input |
| 2 | PTA_19 | | | PTA_19 | eTMR4_CH1 | LINFlexD1_RX | SPI1_SCK | | | | | SPI6_SCK | | | | | MPWM2_CH1 | | Tri-State Input |
| 3 | PTA_20 | | | PTA_20 | eTMR4_CH2 | | SPI1_SIN | | | | | SPI6_SIN | | | | | MPWM2_CH2 | | Tri-State Input |
| 4 | PTE_16 | ADC0_S28 | ADC0_S28 | PTE_16 | LINFlexD3_TX | SPI2_SIN | eTMR2_CH7 | eTMR4_FLT0 | | TMU_OUT7 | FMU_ERR_OUT1 | SPI6_PCS0 | | | | | MPWM2_CH3 | FMU_ERR_IN1 | Tri-State Input |
| 5 | PTE_15 | ADC0_S27 | ADC0_S27 | PTE_15 | LINFlexD3_RX | SPI2_SCK | eTMR2_CH6 | eTMR4_FLT1 | | TMU_OUT6 | FMU_ERR_OUT0 | SPI6_PCS1 | ACMP1_ACTIVE | | | | MPWM2_CH4 | FMU_ERR_IN0 | Tri-State Input |
| 6 | PTA_21 | | | PTA_21 | eTMR4_CH3 | | SPI1_PCS0 | | | | SPI2_PCS2 | SPI6_PCS2 | | | | | MPWM2_CH5 | | Tri-State Input |
| 7 | VDD11 | VDD11 | VDD11 | | | | | | | | | | | | | | | | | VDD11 |
| 8 | VDD25 | VDD25 | VDD25 | | | | | | | | | | | | | | | | | VDD25 |
| 9 | PTA_22 | | | PTA_22 | eTMR4_CH4 | | SPI1_PCS1 | | | | | SPI6_PCS3 | | | | | MPWM2_CH7 | | Tri-State Input |
| 10 | PTE_11 | ADC0_S30 | ADC0_S30 | PTE_11 | SPI2_PCS0 | LPTMR0_ALT1 | eTMR2_CH5 | LINFlexD3_TX | ETM_TRACE_D0 | TMU_OUT5 | LINFlexD4_TX | | | | | SENT1_RX_IN0 | MPWM2_CH8 | | Tri-State Input |
| 11 | PTE_10 | ADC0_S29 | ADC0_S29 | PTE_10 | SCU_CLKOUT | SPI2_PCS1 | eTMR2_CH4 | LINFlexD3_RX | CLKOUT_STANDBY | TMU_OUT4 | LINFlexD4_RX | | SPI3_SIN | | | SENT1_RX_IN1 | MPWM2_CH9 | | Tri-State Input |
| 12 | PTE_13 | | | PTE_13 | eTMR4_CH5 | SPI2_PCS2 | eTMR2_FLT0 | SPI2_PCS0 | | | FMU_ERR_IN3 | | | | eTMR3_CH5 | SENT1_RX_IN2 | MPWM2_CH10 | | Tri-State Input |
| 13 | PTA_23 | | | PTA_23 | eTMR4_CH6 | | | | | | | | | | | | MPWM2_CH11 | | Tri-State Input |
| 14 | PTE_5 | | | PTE_5 | TCLK_IN2 | eTMR2_QD_PHA | eTMR2_CH3 | CAN0_TX | eTMR3_CH5 | | FMU_ERR_IN2 | | | | | SENT1_RX_IN3 | MPWM2_CH12 | | Tri-State Input |
| 15 | PTE_4 | | | PTE_4 | ETM_TRACE_D1 | eTMR2_QD_PHB | eTMR2_CH2 | CAN0_RX | eTMR3_CH4 | | SPI0_PCS0 | eTMR3_CH7 | | SPI1_PCS1 | | | MPWM2_CH13 | | Tri-State Input |
| 16 | PTA_24 | | | PTA_24 | eTMR4_CH7 | | | | | | | | | eTMR4_CH0 | | | | MPWM2_CH14 | | Tri-State Input |
| 17 | PTA_25 | | | PTA_25 | eTMR5_CH0 | | | | | | | | | | | | MPWM2_CH15 | | Tri-State Input |
| 18 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 19 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 20 | VDDA | VDDA | VDDA | | | | | | | | | | | | | | | | | VDDA |
| 21 | VREFH | VREFH | VREFH | | | | | | | | | | | | | | | | | VREFH |
| 22 | VREFL | VREFL | VREFL | | | | | | | | | | | | | | | | | VREFL |
| 23 | VSSA | VSSA | VSSA | | | | | | | | | | | | | | | | | VSSA |
| 24 | PTB_7 | EXTAL | EXTAL | PTB_7 | I2C0_SCL | | SPI3_SCK | eTMR4_FLT3 | | TMU_OUT2 | | | | | | | | | | Tri-State Input |
| 25 | PTB_6 | XTAL | XTAL | PTB_6 | I2C0_SDA | | SPI3_SIN | eTMR4_FLT2 | | TMU_OUT1 | | | | | | | | | | Tri-State Input |
| 26 | PTA_26 | | | PTA_26 | eTMR5_CH1 | SPI1_PCS0 | SPI0_PCS0 | | | ENET_PPS0 | | | eTMR4_CH1 | | | | | | Tri-State Input |
| 27 | PTE_14 | | | PTE_14 | eTMR0_FLT1 | | eTMR2_FLT1 | SCU_CLKOUT | | ENET_PPS1 | CAN4_RX | | eTMR2_CH3 | LINFlexD5_TX | | | | | Tri-State Input |
| 28 | PTE_3 | | | PTE_3 | eTMR0_FLT0 | SPI1_SIN | eTMR2_FLT0 | SPI3_SOUT | TMU_IN6 | ACMP0_OUT | CAN4_TX | eTMR2_CH3 | | ENET_PPS0 | LINFlexD5_RX | | | | Tri-State Input |
| 29 | PTA_27 | | | PTA_27 | eTMR5_CH2 | SPI1_SOUT | LINFlexD0_TX | CAN0_TX | | | | ENET_PPS1 | | eTMR4_CH2 | | | | | Tri-State Input |
| 30 | PTE_12 | DAC1_OUT | DAC1_OUT | PTE_12 | eTMR0_FLT3 | LINFlexD2_TX | eTMR5_FLT0 | SPI3_PCS0 | | | eTMR3_CH5 | ENET_PPS3 | | CAN5_TX | | | | | Tri-State Input |
| 31 | PTA_28 | ACMP1_IN5 | ACMP1_IN5 | PTA_28 | eTMR5_CH3 | SPI1_SCK | LINFlexD0_RX | CAN0_RX | | | | | eTMR4_CH3 | | | | | | Tri-State Input |
| 32 | PTD_17 | | | PTD_17 | eTMR0_FLT2 | LINFlexD2_RX | eTMR5_FLT1 | SPI3_PCS0 | | ENET_PPS2 | SPI5_PCS0 | | CAN5_RX | eTMR2_CH2 | ENET_MII_RMII_MDC | | | | Tri-State Input |
| 33 | PTA_29 | | | PTA_29 | eTMR5_CH4 | | LINFlexD2_TX | SPI1_SIN | | | | ENET_PPS2 | eTMR4_CH4 | | | | | | Tri-State Input |
| 34 | PTA_30 | | | PTA_30 | eTMR5_CH5 | LINFlexD2_RX | SPI0_SOUT | | | | | | eTMR4_CH5 | SPI1_SOUT | | | | | Tri-State Input |
| 35 | PTD_16 | EXTAL32 | EXTAL32 | PTD_16 | eTMR0_CH1 | CAN4_TX | SPI0_SIN | ACMP0_ACTIVE | ETM_TRACE_D2 | ETM_TRACE_CLKOUT | | eTMR4_CH7 | | LINFlexD8_TX | | ENET_MII_RMII_MDIO | | | Tri-State Input |
| 36 | PTD_15 | XTAL32 | XTAL32 | PTD_15 | eTMR0_CH0 | CAN4_RX | SPI0_SCK | SPI3_PCS1 | ETM_TRACE_D3 | LINFlexD8_RX | SAI1_SYNC | ENET_PPS2 | | CAN3_RX | eTMR4_CH6 | | | | Tri-State Input |
| 37 | PTE_9 | | | PTE_9 | eTMR0_CH7 | SPI1_SCK | I2C2_SDA | ENET_PPS3 | ENET_MII_RMII_TX_EN | | SPI5_SOUT | | CAN3_TX | eTMR4_CH5 | | | | | Tri-State Input |
| 38 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 39 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 40 | PTA_31 | | | PTA_31 | eTMR5_CH6 | | SPI0_PCS1 | | | TMU_OUT8 | | | eTMR4_CH6 | | | | MPWM0_CH4 | | Tri-State Input |
| 41 | PTD_14 | | | PTD_14 | eTMR2_CH5 | LINFlexD1_TX | I2C0_SCL | ENET_PPS0 | SAI1_MCLK | CLKOUT_RUN | SPI5_SCK | SPI5_PCS3 | SCU_CLKOUT | ACMP0_ACTIVE | | | MPWM2_CH6 | | Tri-State Input |
| 42 | PTD_13 | | | PTD_13 | eTMR2_CH4 | LINFlexD1_RX | I2C0_SDA | ENET_PPS1 | SAI1_DATA0 | RTC_CLKOUT | SPI5_SIN | SPI5_PCS2 | | | | | MPWM0_CH5 | | Tri-State Input |
| 43 | PTB_18 | ADC0_S16 | ADC0_S16 | PTB_18 | eTMR5_CH7 | | SPI1_PCS1 | | | TMU_OUT9 | LINFlexD2_TX | | eTMR4_CH7 | | | | MPWM0_CH6 | | Tri-State Input |
| 44 | PTB_19 | | | PTB_19 | eTMR4_CH7 | | | | eTMR5_CH7 | TMU_OUT10 | LINFlexD2_RX | | | | | QSPI_DQSA | | | Tri-State Input |
| 45 | PTB_20 | ADC0_S17 | ADC0_S17 | PTB_20 | LINFlexD3_TX | | | I2C1_SDA | | | | | | eTMR5_CH0 | | QSPI_IOFA[4] | | | Tri-State Input |
| 46 | PTB_21 | ADC0_S18 | ADC0_S18 | PTB_21 | LINFlexD3_RX | | | I2C1_SCL | | | | | | eTMR5_CH1 | | QSPI_IOFA[5] | | | Tri-State Input |
| 47 | PTE_8 | ACMP0_IN3 | ACMP0_IN3 | PTE_8 | eTMR0_CH6 | SPI5_PCS1 | I2C2_SCL | ENET_MII_RMII_MDC | SAI1_BCLK | | SPI3_PCS1 | | | | SENT0_RX_IN0 | QSPI_IOFA[6] | | | Tri-State Input |
| 48 | PTB_5 | | | PTB_5 | eTMR0_CH5 | SPI0_PCS1 | SPI0_PCS0 | CLKOUT_RUN | TMU_IN0 | ENET_MII_RMII_MDC | ENET_MII_RMII_TXD[0] | eTMR4_CH3 | I2C2_SCL | | SENT0_RX_IN1 | QSPI_IOFA[7] | | | Tri-State Input |
| 49 | PTB_4 | ACMP1_IN4 | ACMP1_IN4 | PTB_4 | eTMR0_CH4 | SPI0_SOUT | | | TMU_IN1 | ENET_MII_RMII_MDIO | ENET_MII_RMII_TXD[1] | eTMR4_CH2 | SCU_CLKOUT | | SENT0_RX_IN2 | | | QSPI_IOFB[0] | Tri-State Input |
| 50 | PTC_3 | ADC0_S11/ACMP0_IN4 | ADC0_S11/ACMP0_IN4 | PTC_3 | eTMR0_CH3 | CAN0_TX | LINFlexD0_TX | SPI4_PCS0 | QSPI_PCSFA | | | | | | SENT0_RX_IN3 | | | QSPI_IOFB[3] | Tri-State Input |
| 51 | PTC_2 | ADC0_S10/ACMP0_IN5 | ADC0_S10/ACMP0_IN5 | PTC_2 | eTMR0_CH2 | CAN0_RX | LINFlexD0_RX | SPI4_SCK | ETM_TRACE_CLKOUT | QSPI_IOFA[3] | ENET_MII_RMII_TXD[1] | SPI0_PCS2 | SPI3_PCS2 | ENET_MII_RMII_TXD[0] | | | | | Tri-State Input |
| 52 | PTD_7 | ACMP0_IN6 | ACMP0_IN6 | PTD_7 | LINFlexD2_TX | eTMR0_CH3 | eTMR2_FLT3 | SPI4_SIN | ETM_TRACE_D0 | QSPI_IOFA[1] | ENET_MII_RMII_TXD[0] | | SPI3_PCS3 | SPI0_PCS3 | ENET_MII_RMII_TXD[1] | | | | Tri-State Input |
| 53 | PTD_6 | ACMP_IN7 | ACMP_IN7 | PTD_6 | LINFlexD2_RX | eTMR0_CH2 | eTMR2_FLT2 | SPI4_SOUT | | SPI0_PCS0 | ENET_MII_TXD3 | ENET_MII_RMII_TX_CLK | | eTMR4_CH4 | ENET_MII_TXD2 | | | QSPI_IOFB[1] | Tri-State Input |
| 54 | PTD_5 | | | PTD_5 | eTMR2_CH3 | LPTMR0_ALT2 | eTMR2_FLT1 | SPI4_PCS1 | TMU_IN7 | SPI0_PCS1 | ENET_MII_TXD2 | ENET_MII_RX_CLK | | eTMR0_CH2 | ENET_MII_TXD3 | | | QSPI_IOFB[2] | Tri-State Input |
| 55 | PTD_12 | | | PTD_12 | eTMR2_CH2 | | ETM_TRACE_D1 | ENET_MII_RMII_TX_EN | SPI0_SOUT | QSPI_IOFA[2] | | ENET_MII_RMII_TX_CLK | | | SPI5_SIN | | | | Tri-State Input |
| 56 | PTD_11 | | | PTD_11 | eTMR2_CH1 | eTMR2_QD_PHA | ETM_TRACE_D2 | | SPI0_SCK | QSPI_IOFA[0] | ENET_MII_TXD2 | ENET_MII_RMII_TX_CLK | | ENET_MII_RMII_TX_EN | | SPI5_SOUT | | | Tri-State Input |
| 57 | PTD_10 | | | PTD_10 | eTMR2_CH0 | eTMR2_QD_PHB | ETM_TRACE_D3 | SPI0_SIN | CLKOUT_RUN | QSPI_SCKFA | ENET_MII_TXD3 | ENET_MII_RX_CLK | | eTMR4_CH2 | | SPI5_SCK | SCU_CLKOUT | | Tri-State Input |
| 58 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 59 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 60 | PTC_1 | ADC0_S9 | ADC0_S9 | PTC_1 | eTMR0_CH1 | SPI2_SOUT | CAN3_TX | | eTMR1_CH7 | | CAN3_RX | ENET_MII_RMII_RXD[0] | ENET_MII_RX_CLK | | | ENET_MII_RMII_RXD[1] | | QSPI_SCKFB | Tri-State Input |
| 61 | PTC_0 | ADC0_S8 | ADC0_S8 | PTC_0 | eTMR0_CH0 | SPI2_SIN | CAN3_RX | | eTMR1_CH6 | ENET_MII_RMII_TX_CLK | CAN3_TX | ENET_MII_RMII_RXD[1] | | | | ENET_MII_RMII_RXD[0] | | QSPI_DQSB | Tri-State Input |
| 62 | PTD_9 | | | PTD_9 | LINFlexD4_TX | | eTMR2_FLT3 | | eTMR1_CH5 | | | ENET_MII_RXD2 | I2C1_SCL | LINFlexD6_TX | FMU_ERR_IN2 | ENET_MII_RMII_RXD[0] | | QSPI_IOFB[4] | Tri-State Input |
| 63 | PTD_8 | | | PTD_8 | LINFlexD4_RX | | eTMR2_FLT2 | | eTMR1_CH4 | | SPI3_SOUT | ENET_MII_RXD3 | I2C1_SDA | LINFlexD6_RX | FMU_ERR_IN3 | ENET_MII_RMII_RXD[1] | | QSPI_IOFB[5] | Tri-State Input |
| 64 | PTC_17 | ADC0_S15 | ADC0_S15 | PTC_17 | eTMR1_FLT3 | CAN2_TX | SPI4_PCS0 | eTMR2_CH1 | | | SPI3_SCK | | | | | ENET_MII_RMII_RX_DV | | QSPI_IOFB[6] | Tri-State Input |
| 65 | PTC_16 | ADC0_S14 | ADC0_S14 | PTC_16 | eTMR1_FLT2 | CAN2_RX | SPI4_SCK | eTMR2_CH0 | | I2C1_SDA | SPI3_SIN | eTMR4_CH1 | | | LINFlexD2_RX | ENET_MII_RMII_RX_ER | | QSPI_IOFB[7] | Tri-State Input |
| 66 | PTB_22 | ADC0_S19 | ADC0_S19 | PTB_22 | eTMR5_CH2 | SPI3_PCS1 | | LINFlexD1_TX | | | CAN2_RX | ENET_MII_CRS | CAN1_TX | | | | | QSPI_IOFB[3] | Tri-State Input |
| 67 | PTC_15 | ADC0_S13 | ADC0_S13 | PTC_15 | eTMR1_CH3 | SPI2_SCK | SPI4_SIN | LINFlexD4_TX | TMU_IN8 | I2C1_SCL | CAN2_TX | ENET_MII_CRS | CAN1_RX | LINFlexD2_TX | | ENET_MII_RMII_RX_DV | ENET_MII_RXD2 | QSPI_PCSFB | Tri-State Input |
| 68 | PTB_23 | ADC0_S20 | ADC0_S20 | PTB_23 | | LINFlexD1_RX | | | | CAN1_RX | | ENET_MII_COL | eTMR5_CH3 | | | | | | Tri-State Input |
| 69 | PTB_24 | | | PTB_24 | eTMR5_CH4 | | | | | CAN1_TX | | | | | | | | | | Tri-State Input |
| 70 | PTC_14 | ADC0_S12 | ADC0_S12 | PTC_14 | eTMR1_CH2 | SPI2_PCS0 | SPI4_SOUT | LINFlexD4_RX | TMU_IN9 | eTMR3_CH4 | | ENET_MII_COL | CAN2_RX | | | ENET_MII_RMII_RX_ER | ENET_MII_RXD3 | | Tri-State Input |
| 71 | PTB_25 | ADC0_S21 | ADC0_S21 | PTB_25 | | | SPI4_PCS1 | SPI2_PCS0 | | | | eTMR5_CH5 | CAN2_TX | | | | | | Tri-State Input |
| 72 | PTB_26 | | | PTB_26 | eTMR5_CH6 | | | | | | | | | | | | | | | Tri-State Input |
| 73 | PTB_3 | ADC0_S7 | ADC0_S7 | PTB_3 | eTMR1_CH1 | SPI0_SIN | eTMR1_QD_PHA | CAN4_TX | TMU_IN2 | | | | | SPI2_SOUT | SAI0_MCLK | | | | Tri-State Input |
| 74 | PTB_27 | ADC0_S22 | ADC0_S22 | PTB_27 | eTMR5_FLT2 | | | SPI2_SOUT | | | LINFlexD5_TX | eTMR5_CH7 | | | | | MPWM0_CH0 | | Tri-State Input |
| 75 | PTB_28 | ADC0_S23 | ADC0_S23 | PTB_28 | eTMR5_FLT3 | | | SPI2_SIN | | ENET_PPS3 | | LINFlexD5_RX | | | | | MPWM0_CH1 | | Tri-State Input |
| 76 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 77 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 78 | PTB_2 | ADC0_S6 | ADC0_S6 | PTB_2 | eTMR1_CH0 | SPI0_SCK | eTMR1_QD_PHB | | TMU_IN3 | SAI0_DATA0 | | CAN4_RX | LINFlexD9_RX | | SPI2_SIN | | MPWM0_CH2 | | Tri-State Input |
| 79 | PTB_29 | | | PTB_29 | | | | SPI2_SCK | | SAI0_DATA1 | LINFlexD6_TX | | LINFlexD9_TX | | | | MPWM0_CH3 | | Tri-State Input |
| 80 | PTB_30 | | | PTB_30 | | | | | | | | | | | | | | MPWM0_CH4 | | Tri-State Input |
| 81 | PTC_13 | | | PTC_13 | eTMR3_CH7 | eTMR2_CH7 | | | | SAI0_SYNC | | | | eTMR3_CH3 | | | | | | Tri-State Input |
| 82 | PTB_31 | | | PTB_31 | | | | | | | CAN7_TX | | | | | MPWM0_CH5 | | | | Tri-State Input |
| 83 | PTC_18 | | | PTC_18 | | | | | | SAI0_DATA2 | LINFlexD6_RX | CAN7_RX | | | | | MPWM0_CH6 | | | Tri-State Input |
| 84 | PTC_12 | | | PTC_12 | eTMR3_CH6 | eTMR2_CH6 | SPI2_PCS1 | | | SAI0_BCLK | | CAN6_TX | | eTMR3_CH2 | | | | | | Tri-State Input |
| 85 | PTC_19 | | | PTC_19 | | | | SPI2_PCS1 | | SAI0_DATA3 | LINFlexD7_TX | CAN6_RX | | | | | MPWM0_CH7 | | | Tri-State Input |
| 86 | PTC_20 | | | PTC_20 | | | | | | | LINFlexD7_RX | | | | | | MPWM0_CH8 | | Tri-State Input |
| 87 | PTC_21 | | | PTC_21 | | | | | | | | | | | | | MPWM0_CH9 | | | Tri-State Input |
| 88 | PTC_22 | | | PTC_22 | | | | | | | eTMR1_CH0 | | | | | | MPWM0_CH10 | | | Tri-State Input |
| 89 | PTC_23 | | | PTC_23 | SPI0_SCK | | | | | | | | | | | | MPWM0_CH11 | | | Tri-State Input |
| 90 | PTC_24 | | | PTC_24 | eTMR4_CH0 | eTMR3_CH0 | | | | | CAN6_TX | | | | | | MPWM0_CH12 | | | Tri-State Input |
| 91 | PTC_25 | | | PTC_25 | eTMR4_CH1 | eTMR3_CH1 | | SPI4_PCS1 | | | CAN6_RX | | | | | | MPWM0_CH13 | | | Tri-State Input |
| 92 | PTC_11 | | | PTC_11 | eTMR3_CH5 | eTMR4_CH2 | CAN5_TX | | TMU_IN10 | | | CAN5_RX | | eTMR3_CH1 | SPI4_SOUT | | | | | Tri-State Input |
| 93 | PTC_26 | | | PTC_26 | eTMR4_CH3 | eTMR3_CH3 | | | | SPI4_SIN | | CAN5_RX | | | | | MPWM0_CH14 | | | Tri-State Input |
| 94 | PTC_10 | ADC1_S27 | ADC1_S27 | PTC_10 | eTMR3_CH4 | | CAN5_RX | SPI4_PCS0 | TMU_IN11 | eTMR3_CH0 | eTMR0_CH6 | | CAN5_TX | | SPI2_PCS1 | | | | | Tri-State Input |
| 95 | PTC_27 | | | PTC_27 | eTMR4_CH4 | | | | | SPI4_SCK | CAN5_TX | | | eTMR3_CH4 | | | MPWM0_CH15 | | | Tri-State Input |
| 96 | PTB_1 | ADC0_S5 | ADC0_S5 | PTB_1 | LINFlexD0_TX | SPI0_SOUT | TCLK_IN0 | CAN0_TX | eTMR4_CH5 | | | | eTMR3_CH5 | | eTMR0_CH7 | | MPWM0_CH0 | | Tri-State Input |
| 97 | PTB_0 | ADC0_S4 | ADC0_S4 | PTB_0 | LINFlexD0_RX | SPI0_PCS0 | LPTMR0_ALT3 | CAN0_RX | eTMR4_CH6 | | | | eTMR3_CH6 | | eTMR0_CH3 | | MPWM0_CH1 | | Tri-State Input |
| 98 | PTC_28 | | | PTC_28 | eTMR4_CH7 | | | I2C1_SCL | | | CAN3_TX | | | eTMR3_CH7 | | | | | | Tri-State Input |
| 99 | PTC_9 | ACMP1_IN6 | ACMP1_IN6 | PTC_9 | LINFlexD1_TX | eTMR1_FLT1 | eTMR5_CH0 | CAN4_TX | SPI0_SIN | I2C0_SDA | | CAN1_RX | eTMR4_CH0 | | | SPI5_PCS1 | MPWM0_CH2 | | Tri-State Input |
| 100 | PTC_8 | DAC0_OUT | DAC0_OUT | PTC_8 | LINFlexD1_RX | eTMR1_FLT0 | eTMR5_CH1 | CAN4_RX | SPI0_SCK | I2C0_SCL | | CAN1_TX | eTMR4_CH1 | | | SPI5_PCS0 | MPWM0_CH3 | | Tri-State Input |
| 101 | PTC_29 | | | PTC_29 | eTMR5_CH2 | | | I2C1_SDA | | | CAN3_RX | eTMR4_CH2 | | | | | | | | Tri-State Input |
| 102 | PTA_7 | ADC0_S3 | ADC0_S3 | PTA_7 | eTMR0_FLT2 | eTMR5_CH3 | RTC_CLKIN | I2C2_SCL | | | LINFlexD3_TX | SPI0_PCS1 | eTMR4_CH3 | CAN0_TX | | | SPI5_SCK | | | Tri-State Input |
| 103 | PTC_30 | | | PTC_30 | eTMR5_CH4 | | | | | | CAN4_TX | eTMR4_CH4 | | | | | | | | Tri-State Input |
| 104 | PTA_6 | ADC0_S2 | ADC0_S2 | PTA_6 | eTMR0_FLT1 | SPI1_PCS1 | eTMR5_CH5 | I2C2_SDA | SPI3_PCS1 | | LINFlexD3_RX | CAN0_RX | eTMR4_CH5 | | | SPI5_SIN | | | | Tri-State Input |
| 105 | PTC_31 | | | PTC_31 | eTMR5_CH6 | | I2C1_SDA | | | | CAN4_RX | | eTMR4_CH6 | | | | | | | Tri-State Input |
| 106 | PTE_7 | | | PTE_7 | eTMR0_CH7 | eTMR3_FLT0 | | | SPI3_SCK | | | LINFlexD4_RX | | SPI5_SOUT | | | | | Tri-State Input |
| 107 | PTD_18 | ADC1_S16 | ADC1_S16 | PTD_18 | eTMR5_CH7 | CAN5_TX | I2C1_SCL | I2C1_SDA | | | CAN7_TX | | | | | | | | | Tri-State Input |
| 108 | PTD_19 | ADC1_S17 | ADC1_S17 | PTD_19 | | CAN5_RX | | I2C1_SCL | | | CAN7_RX | | | | | | | | | Tri-State Input |
| 109 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 110 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 111 | PTA_17 | | | PTA_17 | eTMR0_CH6 | eTMR3_FLT0 | | eTMR5_FLT0 | SPI3_SOUT | | LINFlexD4_TX | | | | | | MPWM2_CH0 | | | Tri-State Input |
| 112 | PTB_17 | ADC1_S26 | ADC1_S26 | PTB_17 | eTMR0_CH5 | SPI1_PCS3 | eTMR5_FLT1 | | SPI3_PCS0 | | LINFlexD4_RX | | eTMR3_CH7 | | | | MPWM2_CH1 | | | Tri-State Input |
| 113 | PTD_20 | ADC1_S31 | ADC1_S31 | PTD_20 | eTMR5_CH1 | | | SPI1_PCS2 | SPI3_SIN | | | | | | | | | | | Tri-State Input |
| 114 | PTB_16 | ADC1_S15 | ADC1_S15 | PTB_16 | eTMR0_CH4 | SPI1_SOUT | LINFlexD4_TX | | | | | SENT1_RX_IN0 | | | | | | | | Tri-State Input |
| 115 | PTB_15 | ADC1_S14 | ADC1_S14 | PTB_15 | eTMR0_CH3 | SPI1_SIN | | | LINFlexD7_TX | | | SENT1_RX_IN1 | | | | | MPWM2_CH2 | | | Tri-State Input |
| 116 | PTB_14 | ADC1_S9 | ADC1_S9 | PTB_14 | eTMR0_CH2 | SPI1_SCK | | | LINFlexD7_RX | | | SENT1_RX_IN2 | | | | | MPWM2_CH3 | | | Tri-State Input |
| 117 | PTD_21 | | | PTD_21 | eTMR5_CH2 | | | | | | | | | | | | | | | Tri-State Input |
| 118 | PTB_13 | ADC1_S8 | ADC1_S8 | PTB_13 | eTMR0_CH1 | eTMR3_FLT1 | CAN2_TX | | | LINFlexD8_TX | SPI3_PCS2 | SENT1_RX_IN3 | | | | | | | | Tri-State Input |
| 119 | PTB_12 | ADC1_S7 | ADC1_S7 | PTB_12 | eTMR0_CH0 | eTMR3_FLT2 | CAN2_RX | | | LINFlexD8_RX | SPI3_PCS3 | | | | | | | | | Tri-State Input |
| 120 | PTD_22 | ADC1_S18 | ADC1_S18 | PTD_22 | eTMR4_FLT2 | | | | | | | eTMR5_CH3 | | | | | | | | Tri-State Input |
| 121 | PTD_4 | ADC1_S6 | ADC1_S6 | PTD_4 | eTMR0_FLT3 | eTMR3_FLT3 | | | | SPI5_PCS0 | | eTMR5_CH7 | SPI1_PCS1 | | SPI5_PCS2 | | | | | Tri-State Input |
| 122 | PTD_3 | ADC1_S3 | ADC1_S3 | PTD_3 | eTMR3_CH5 | SPI1_PCS0 | I2C1_SCL | CAN5_TX | TMU_IN4 | CORE_NMI_b | | eTMR5_CH6 | LINFlexD3_RX | | | | | | | Tri-State Input |
| 123 | PTD_2 | ADC1_S2 | ADC1_S2 | PTD_2 | eTMR3_CH4 | SPI1_SOUT | I2C1_SDA | CAN5_RX | TMU_IN5 | SPI5_SOUT | | eTMR5_CH5 | LINFlexD3_TX | | | | | | | Tri-State Input |
| 124 | PTD_23 | ADC1_S19 | ADC1_S19 | PTD_23 | eTMR4_FLT3 | | | | | | | eTMR5_CH4 | | | | | | | | Tri-State Input |
| 125 | PTA_3 | ADC1_S1 | ADC1_S1 | PTA_3 | eTMR3_CH1 | I2C0_SCL | | | LINFlexD0_TX | SPI5_SCK | FMU_ERR_OUT1 | eTMR5_CH4 | SPI1_SCK | | | | | FMU_ERR_IN1 | | Tri-State Input |
| 126 | PTA_2 | ADC1_S0/ACMP1_IN2 | ADC1_S0/ACMP1_IN2 | PTA_2 | eTMR3_CH0 | I2C0_SDA | | | LINFlexD0_RX | SPI5_SIN | FMU_ERR_OUT0 | eTMR5_CH3 | | | SPI1_SIN | | | FMU_ERR_IN0 | | Tri-State Input |
| 127 | PTD_24 | ADC1_S20 | ADC1_S20 | PTD_24 | | | | | | | | | eTMR5_CH5 | | | | | | | | Tri-State Input |
| 128 | PTB_11 | ADC1_S30 | ADC1_S30 | PTB_11 | eTMR3_CH3 | LINFlexD5_TX | | | | | SPI4_SIN | eTMR5_CH2 | | | | | | | | Tri-State Input |
| 129 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 130 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 131 | PTB_10 | ADC1_S29 | ADC1_S29 | PTB_10 | eTMR3_CH2 | LINFlexD5_RX | SAI1_MCLK | LINFlexD9_TX | | | SPI4_SCK | eTMR5_CH1 | | | | | | | | Tri-State Input |
| 132 | PTD_25 | | | PTD_25 | eTMR5_CH6 | | | | | | | | | | | | | | | Tri-State Input |
| 133 | PTB_9 | ADC0_S25 | ADC0_S25 | PTB_9 | eTMR5_CH0 | eTMR3_CH1 | SAI1_DATA0 | LINFlexD9_RX | | | SPI4_SOUT | | | | | | | | | Tri-State Input |
| 134 | PTD_26 | | | PTD_26 | eTMR5_CH7 | | | | SPI5_SCK | | | | | | | | | | | | Tri-State Input |
| 135 | PTD_27 | ADC1_S21 | ADC1_S21 | PTD_27 | eTMR5_FLT2 | | | | SPI5_SOUT | | | | | | | | | | | | Tri-State Input |
| 136 | PTB_8 | ADC0_S24 | ADC0_S24 | PTB_8 | eTMR3_CH0 | | SAI1_BCLK | | SPI0_PCS5 | | SPI4_PCS0 | eTMR4_CH7 | | | | | | | | | Tri-State Input |
| 137 | PTD_28 | ADC1_S22 | ADC1_S22 | PTD_28 | eTMR5_FLT3 | | | | SPI5_SIN | | | | | | | | | | | | Tri-State Input |
| 138 | PTA_1 | ADC0_S1/ACMP_IN1 | ADC0_S1/ACMP_IN1 | PTA_1 | eTMR1_CH1 | LINFlexD5_TX | | eTMR1_QD_PHA | SPI0_PCS6 | TMU_OUT0 | SPI4_PCS1 | | | | | | | | | | Tri-State Input |
| 139 | PTD_29 | ADC1_S23 | ADC1_S23 | PTD_29 | | | | | SPI5_PCS2 | | | | | | | | | | | | Tri-State Input |
| 140 | PTA_0 | ADC0_S0/ACMP_IN0 | ADC0_S0/ACMP_IN0 | PTA_0 | eTMR2_CH1 | LINFlexD5_RX | | eTMR2_QD_PHA | SPI0_PCS7 | TMU_OUT3 | SPI4_PCS2 | | eTMR3_CH0 | | | | | FMU_ERR_IN2 | | Tri-State Input |
| 141 | PTD_30 | | | PTD_30 | | | | | SPI5_PCS3 | | | | | | | | | | | | Tri-State Input |
| 142 | PTD_31 | | | PTD_31 | | | | | | | | | | | | | | | | | | Tri-State Input |
| 143 | PTC_7 | ADC1_S5 | ADC1_S5 | PTC_7 | LINFlexD1_TX | CAN1_TX | eTMR3_CH3 | eTMR3_CH7 | eTMR1_QD_PHA | | I2C1_SCL | | SPI0_PCS0 | | CAN2_TX | | | FMU_ERR_IN3 | | Tri-State Input |
| 144 | PTC_6 | ADC1_S4 | ADC1_S4 | PTC_6 | LINFlexD1_RX | CAN1_RX | eTMR3_CH2 | eTMR3_CH6 | eTMR1_QD_PHB | | I2C1_SDA | | SPI0_PCS1 | | CAN2_RX | SPI1_PCS1 | MPWM1_CH9 | | | Tri-State Input |
| 145 | PTE_17 | | | PTE_17 | | | | | | | | | | | | | | | | | Tri-State Input |
| 146 | PTA_16 | ADC1_S13 | ADC1_S13 | PTA_16 | eTMR1_CH3 | SPI1_PCS2 | SPI0_PCS4 | LINFlexD6_TX | | | SPI4_PCS3 | | | | | | MPWM1_CH0 | | | Tri-State Input |
| 147 | PTE_18 | | | PTE_18 | | | | | | | | | | | | | | | | | Tri-State Input |
| 148 | PTA_15 | ADC1_S12 | ADC1_S12 | PTA_15 | eTMR1_CH2 | SPI0_PCS3 | SPI2_PCS3 | LINFlexD6_RX | SPI5_PCS0 | SAI0_SYNC | | | | | | | MPWM1_CH1 | | | Tri-State Input |
| 149 | PTE_6 | ADC1_S11 | ADC1_S11 | PTE_6 | SPI0_PCS2 | | eTMR3_CH7 | | SAI0_DATA1 | | eTMR4_CH6 | | ETM_TRACE_D2 | ETM_TRACE_CLKOUT | | | MPWM1_CH2 | | | Tri-State Input |
| 150 | PTE_2 | ADC1_S10 | ADC1_S10 | PTE_2 | SPI0_SOUT | LPTMR0_ALT3 | eTMR3_CH6 | | SAI0_DATA2 | | eTMR0_CH3 | eTMR4_CH0 | | ETM_TRACE_D3 | | | MPWM1_CH3 | | | Tri-State Input |
| 151 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 152 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 153 | PTE_19 | | | PTE_19 | eTMR2_CH6 | | | I2C4_SDA | | | | | | | | | | | | | Tri-State Input |
| 154 | PTE_20 | | | PTE_20 | eTMR4_CH0 | | | I2C4_SCL | | | eTMR3_CH0 | | | | | | | | | Tri-State Input |
| 155 | PTA_14 | ADC1_S28 | ADC1_S28 | PTA_14 | eTMR0_FLT0 | eTMR3_FLT1 | | | eTMR1_FLT0 | SAI0_DATA3 | | eTMR3_CH4 | SPI1_PCS3 | SPI5_PCS1 | | | MPWM1_CH0 | | | Tri-State Input |
| 156 | PTE_21 | | | PTE_21 | eTMR4_CH1 | | | | SPI4_SIN | | | eTMR3_CH1 | | | | | MPWM1_CH1 | | | Tri-State Input |
| 157 | PTE_22 | | | PTE_22 | eTMR4_CH2 | | | | SPI4_SCK | | | eTMR3_CH2 | | | | | MPWM1_CH2 | | | Tri-State Input |
| 158 | PTA_13 | ADC1_S25 | ADC1_S25 | PTA_13 | eTMR1_CH7 | CAN1_TX | SPI3_PCS0 | | eTMR2_QD_PHA | SAI0_DATA0 | SPI1_PCS4 | eTMR3_CH3 | | | | | MPWM1_CH3 | | | Tri-State Input |
| 159 | PTE_23 | | | PTE_23 | eTMR4_CH3 | CAN1_RX | | | SPI4_PCS0 | | | eTMR3_CH3 | | | | | MPWM1_CH4 | | | Tri-State Input |
| 160 | PTE_24 | | | PTE_24 | eTMR4_CH4 | CAN2_TX | | | SPI4_PCS1 | | | eTMR3_CH4 | | | | | MPWM1_CH5 | | | Tri-State Input |
| 161 | PTE_25 | | | PTE_25 | eTMR4_CH5 | CAN2_RX | | | SPI4_SOUT | | | eTMR3_CH5 | | | | | MPWM1_CH6 | | | Tri-State Input |
| 162 | PTA_12 | ADC1_S24 | ADC1_S24 | PTA_12 | eTMR1_CH6 | CAN1_RX | SPI3_SCK | | eTMR2_QD_PHB | SAI0_BCLK | ACMP1_OUT | SPI1_PCS5 | eTMR3_CH2 | | CLKOUT_STANDBY | SENT0_RX_IN0 | MPWM1_CH7 | | | Tri-State Input |
| 163 | PTA_11 | | | PTA_11 | eTMR1_CH5 | CAN1_TX | SPI3_SIN | ACMP0_ACTIVE | SPI1_PCS0 | TMU_OUT8 | | eTMR3_CH1 | SPI7_PCS0 | | | SENT0_RX_IN1 | MPWM1_CH8 | | | Tri-State Input |
| 164 | PTA_10 | JTAG_TDO_SWD_SWO | | PTA_10 | eTMR1_CH4 | | SPI3_SOUT | | | TMU_OUT9 | | | | | | SENT0_RX_IN2 | | JTAG_TDO_SWD_SWO | | Tri-State Input |
| 165 | PTE_1 | | | PTE_1 | SPI0_SIN | | I2C1_SCL | SPI1_PCS0 | eTMR1_FLT1 | TMU_OUT10 | | SPI0_SCK | SPI7_SIN | LINFlexD7_TX | | SENT0_RX_IN3 | MPWM1_CH10 | | | Tri-State Input |
| 166 | PTE_0 | | | PTE_0 | SPI0_SCK | TCLK_IN1 | I2C1_SDA | SPI1_SOUT | eTMR1_FLT2 | TMU_OUT11 | | SPI0_SIN | SPI7_SOUT | LINFlexD7_RX | | | MPWM1_CH11 | | | Tri-State Input |
| 167 | PTE_26 | | | PTE_26 | eTMR3_CH6 | eTMR4_CH6 | | | | | | | | | | | MPWM1_CH12 | | | Tri-State Input |
| 168 | PTC_5 | JTAG_TDI | | PTC_5 | eTMR2_CH0 | RTC_CLKOUT | SPI3_PCS1 | I2C3_SDA | eTMR2_QD_PHB | SAI0_MCLK | | | SPI7_SCK | | | | MPWM1_CH13 | JTAG_TDI | | Pull Down Input |
| 169 | PTC_4 | JTAG_TCK_SWD_CLK | ACMP0_IN2/ACMP1_IN3 | PTC_4 | eTMR1_CH0 | RTC_CLKOUT | | I2C3_SCL | eTMR1_QD_PHB | | | | | | | | | JTAG_TCK_SWD_CLK | | Pull Up Input |
| 170 | PTA_5 | RCU_RESET_b | | PTA_5 | CAN3_TX | TCLK_IN1 | | | | FMU_ERR_IN3 | | | | | | | | RCU_RESET_b | | Pull Up Input |
| 171 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 172 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 173 | PTA_4 | JTAG_TMS_SWD_IO | | PTA_4 | CAN3_RX | | ACMP0_OUT | | | FMU_ERR_IN2 | | SPI7_PCS1 | | | | | | JTAG_TMS_SWD_IO | | Pull Up Input |
| 174 | PTE_27 | | | PTE_27 | eTMR3_CH7 | eTMR4_CH7 | | | | | | SPI7_PCS3 | | | | | | | | Tri-State Input |
| 175 | PTA_9 | ADC0_S31 | ADC0_S31 | PTA_9 | LINFlexD2_TX | SPI2_PCS0 | SPI1_SIN | eTMR3_FLT2 | eTMR1_FLT3 | eTMR4_FLT0 | | SPI3_PCS0 | SPI7_PCS2 | | FMU_ERR_IN2 | | MPWM1_CH14 | | | Tri-State Input |
| 176 | PTA_8 | ADC0_S26 | ADC0_S26 | PTA_8 | LINFlexD2_RX | SPI2_SOUT | SPI1_SCK | eTMR3_FLT3 | eTMR4_FLT1 | | eTMR4_CH4 | | | FMU_ERR_IN3 | | MPWM1_CH15 | | | | Tri-State Input |

## 2. 144LQFP 封装

| PIN | NAME | Default Function | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 | Default State |
|-----|------|------------------|------|------|------|------|------|------|------|------|---------------|
| 1 | PTE_16 | ADC0_S28 | ADC0_S28 | PTE_16 | LINFlexD3_TX | SPI2_SIN | eTMR2_CH7 | eTMR4_FLT0 | | TMU_OUT7 | FMU_ERR_OUT1 | SPI6_PCS0 | | | | | MPWM2_CH3 | FMU_ERR_IN1 | Tri-State Input |
| 2 | PTE_15 | ADC0_S27 | ADC0_S27 | PTE_15 | LINFlexD3_RX | SPI2_SCK | eTMR2_CH6 | eTMR4_FLT1 | | TMU_OUT6 | FMU_ERR_OUT0 | SPI6_PCS1 | ACMP1_ACTIVE | | | | MPWM2_CH4 | FMU_ERR_IN0 | Tri-State Input |
| 3 | VDD11 | VDD11 | VDD11 | | | | | | | | | | | | | | | | | VDD11 |
| 4 | VDD25 | VDD25 | VDD25 | | | | | | | | | | | | | | | | | VDD25 |
| 5 | PTE_11 | ADC0_S30 | ADC0_S30 | PTE_11 | SPI2_PCS0 | LPTMR0_ALT1 | eTMR2_CH5 | LINFlexD3_TX | ETM_TRACE_D0 | TMU_OUT5 | LINFlexD4_TX | | | | | SENT1_RX_IN0 | MPWM2_CH8 | | Tri-State Input |
| 6 | PTE_10 | ADC0_S29 | ADC0_S29 | PTE_10 | SCU_CLKOUT | SPI2_PCS1 | eTMR2_CH4 | LINFlexD3_RX | CLKOUT_STANDBY | TMU_OUT4 | LINFlexD4_RX | | SPI3_SIN | | | SENT1_RX_IN1 | MPWM2_CH9 | | Tri-State Input |
| 7 | PTE_13 | | | PTE_13 | eTMR4_CH5 | SPI2_PCS2 | eTMR2_FLT0 | SPI2_PCS0 | | | FMU_ERR_IN3 | | | | eTMR3_CH5 | SENT1_RX_IN2 | MPWM2_CH10 | | Tri-State Input |
| 8 | PTE_5 | | | PTE_5 | TCLK_IN2 | eTMR2_QD_PHA | eTMR2_CH3 | CAN0_TX | eTMR3_CH5 | | FMU_ERR_IN2 | | | | | SENT1_RX_IN3 | MPWM2_CH12 | | Tri-State Input |
| 9 | PTE_4 | | | PTE_4 | ETM_TRACE_D1 | eTMR2_QD_PHB | eTMR2_CH2 | CAN0_RX | eTMR3_CH4 | | SPI0_PCS0 | eTMR3_CH7 | | SPI1_PCS1 | | | MPWM2_CH13 | | Tri-State Input |
| 10 | PTA_25 | | | PTA_25 | eTMR5_CH0 | | | | | | | | | | | | MPWM2_CH15 | | | Tri-State Input |
| 11 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 12 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 13 | VDDA | VDDA | VDDA | | | | | | | | | | | | | | | | | VDDA |
| 14 | VREFH | VREFH | VREFH | | | | | | | | | | | | | | | | | VREFH |
| 15 | VREFL | VREFL | VREFL | | | | | | | | | | | | | | | | | VREFL |
| 16 | VSSA | VSSA | VSSA | | | | | | | | | | | | | | | | | VSSA |
| 17 | PTB_7 | EXTAL | EXTAL | PTB_7 | I2C0_SCL | | SPI3_SCK | eTMR4_FLT3 | | TMU_OUT2 | | | | | | | | | | Tri-State Input |
| 18 | PTB_6 | XTAL | XTAL | PTB_6 | I2C0_SDA | | SPI3_SIN | eTMR4_FLT2 | | TMU_OUT1 | | | | | | | | | | Tri-State Input |
| 19 | PTA_26 | | | PTA_26 | eTMR5_CH1 | SPI1_PCS0 | SPI0_PCS0 | | | ENET_PPS0 | | | eTMR4_CH1 | | | | | | Tri-State Input |
| 20 | PTE_14 | | | PTE_14 | eTMR0_FLT1 | | eTMR2_FLT1 | SCU_CLKOUT | | ENET_PPS1 | CAN4_RX | | eTMR2_CH3 | LINFlexD5_TX | | | | | Tri-State Input |
| 21 | PTE_3 | | | PTE_3 | eTMR0_FLT0 | SPI1_SIN | eTMR2_FLT0 | SPI3_SOUT | TMU_IN6 | ACMP0_OUT | CAN4_TX | eTMR2_CH3 | | ENET_PPS0 | LINFlexD5_RX | | | | Tri-State Input |
| 22 | PTA_27 | | | PTA_27 | eTMR5_CH2 | SPI1_SOUT | LINFlexD0_TX | CAN0_TX | | | | ENET_PPS1 | | eTMR4_CH2 | | | | | Tri-State Input |
| 23 | PTE_12 | DAC1_OUT | DAC1_OUT | PTE_12 | eTMR0_FLT3 | LINFlexD2_TX | eTMR5_FLT0 | SPI3_PCS0 | | | eTMR3_CH5 | ENET_PPS3 | | CAN5_TX | | | | | Tri-State Input |
| 24 | PTA_28 | ACMP1_IN5 | ACMP1_IN5 | PTA_28 | eTMR5_CH3 | SPI1_SCK | LINFlexD0_RX | CAN0_RX | | | | | eTMR4_CH3 | | | | | | Tri-State Input |
| 25 | PTD_17 | | | PTD_17 | eTMR0_FLT2 | LINFlexD2_RX | eTMR5_FLT1 | SPI3_PCS0 | | ENET_PPS2 | SPI5_PCS0 | | CAN5_RX | eTMR2_CH2 | ENET_MII_RMII_MDC | | | | Tri-State Input |
| 26 | PTA_29 | | | PTA_29 | eTMR5_CH4 | | LINFlexD2_TX | SPI1_SIN | | | | ENET_PPS2 | eTMR4_CH4 | | | | | | Tri-State Input |
| 27 | PTA_30 | | | PTA_30 | eTMR5_CH5 | LINFlexD2_RX | SPI0_SOUT | | | | | | eTMR4_CH5 | SPI1_SOUT | | | | | Tri-State Input |
| 28 | PTD_16 | EXTAL32 | EXTAL32 | PTD_16 | eTMR0_CH1 | CAN4_TX | SPI0_SIN | ACMP0_ACTIVE | ETM_TRACE_D2 | ETM_TRACE_CLKOUT | | eTMR4_CH7 | | LINFlexD8_TX | | ENET_MII_RMII_MDIO | | | Tri-State Input |
| 29 | PTD_15 | XTAL32 | XTAL32 | PTD_15 | eTMR0_CH0 | CAN4_RX | SPI0_SCK | SPI3_PCS1 | ETM_TRACE_D3 | LINFlexD8_RX | SAI1_SYNC | ENET_PPS2 | | CAN3_RX | eTMR4_CH6 | | | | Tri-State Input |
| 30 | PTE_9 | | | PTE_9 | eTMR0_CH7 | SPI1_SCK | I2C2_SDA | ENET_PPS3 | ENET_MII_RMII_TX_EN | | SPI5_SOUT | | CAN3_TX | eTMR4_CH5 | | | | | Tri-State Input |
| 31 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 32 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 33 | PTA_31 | | | PTA_31 | eTMR5_CH6 | | SPI0_PCS1 | | | TMU_OUT8 | | | eTMR4_CH6 | | | | MPWM0_CH4 | | | Tri-State Input |
| 34 | PTD_14 | | | PTD_14 | eTMR2_CH5 | LINFlexD1_TX | I2C0_SCL | ENET_PPS0 | SAI1_MCLK | CLKOUT_RUN | SPI5_SCK | SPI5_PCS3 | SCU_CLKOUT | ACMP0_ACTIVE | | | MPWM2_CH6 | | | Tri-State Input |
| 35 | PTD_13 | | | PTD_13 | eTMR2_CH4 | LINFlexD1_RX | I2C0_SDA | ENET_PPS1 | SAI1_DATA0 | RTC_CLKOUT | SPI5_SIN | SPI5_PCS2 | | | | | MPWM0_CH5 | | | Tri-State Input |
| 36 | PTB_18 | ADC0_S16 | ADC0_S16 | PTB_18 | eTMR5_CH7 | | SPI1_PCS1 | | | TMU_OUT9 | LINFlexD2_TX | | eTMR4_CH7 | | | | MPWM0_CH6 | | | Tri-State Input |
| 37 | PTB_20 | ADC0_S17 | ADC0_S17 | PTB_20 | LINFlexD3_TX | | | I2C1_SDA | | | | | | eTMR5_CH0 | | QSPI_IOFA[4] | | | Tri-State Input |
| 38 | PTB_21 | ADC0_S18 | ADC0_S18 | PTB_21 | LINFlexD3_RX | | | I2C1_SCL | | | | | | eTMR5_CH1 | | QSPI_IOFA[5] | | | Tri-State Input |
| 39 | PTE_8 | ACMP0_IN3 | ACMP0_IN3 | PTE_8 | eTMR0_CH6 | SPI5_PCS1 | I2C2_SCL | ENET_MII_RMII_MDC | SAI1_BCLK | | SPI3_PCS1 | | | | SENT0_RX_IN0 | QSPI_IOFA[6] | | | Tri-State Input |
| 40 | PTB_5 | | | PTB_5 | eTMR0_CH5 | SPI0_PCS1 | SPI0_PCS0 | CLKOUT_RUN | TMU_IN0 | ENET_MII_RMII_MDC | ENET_MII_RMII_TXD[0] | eTMR4_CH3 | I2C2_SCL | | SENT0_RX_IN1 | QSPI_IOFA[7] | | | Tri-State Input |
| 41 | PTB_4 | ACMP1_IN4 | ACMP1_IN4 | PTB_4 | eTMR0_CH4 | SPI0_SOUT | | | TMU_IN1 | ENET_MII_RMII_MDIO | ENET_MII_RMII_TXD[1] | eTMR4_CH2 | SCU_CLKOUT | | SENT0_RX_IN2 | | | QSPI_IOFB[0] | Tri-State Input |
| 42 | PTC_3 | ADC0_S11/ACMP0_IN4 | ADC0_S11/ACMP0_IN4 | PTC_3 | eTMR0_CH3 | CAN0_TX | LINFlexD0_TX | SPI4_PCS0 | QSPI_PCSFA | | | | | | SENT0_RX_IN3 | | | QSPI_IOFB[3] | Tri-State Input |
| 43 | PTC_2 | ADC0_S10/ACMP0_IN5 | ADC0_S10/ACMP0_IN5 | PTC_2 | eTMR0_CH2 | CAN0_RX | LINFlexD0_RX | SPI4_SCK | ETM_TRACE_CLKOUT | QSPI_IOFA[3] | ENET_MII_RMII_TXD[1] | SPI0_PCS2 | SPI3_PCS2 | ENET_MII_RMII_TXD[0] | | | | | Tri-State Input |
| 44 | PTD_7 | ACMP0_IN6 | ACMP0_IN6 | PTD_7 | LINFlexD2_TX | eTMR0_CH3 | eTMR2_FLT3 | SPI4_SIN | ETM_TRACE_D0 | QSPI_IOFA[1] | ENET_MII_RMII_TXD[0] | | SPI3_PCS3 | SPI0_PCS3 | ENET_MII_RMII_TXD[1] | | | | Tri-State Input |
| 45 | PTD_6 | ACMP_IN7 | ACMP_IN7 | PTD_6 | LINFlexD2_RX | eTMR0_CH2 | eTMR2_FLT2 | SPI4_SOUT | | SPI0_PCS0 | ENET_MII_TXD3 | ENET_MII_RMII_TX_CLK | | eTMR4_CH4 | ENET_MII_TXD2 | | | QSPI_IOFB[1] | Tri-State Input |
| 46 | PTD_5 | | | PTD_5 | eTMR2_CH3 | LPTMR0_ALT2 | eTMR2_FLT1 | SPI4_PCS1 | TMU_IN7 | SPI0_PCS1 | ENET_MII_TXD2 | ENET_MII_RX_CLK | | eTMR0_CH2 | ENET_MII_TXD3 | | | QSPI_IOFB[2] | Tri-State Input |
| 47 | PTD_12 | | | PTD_12 | eTMR2_CH2 | | ETM_TRACE_D1 | ENET_MII_RMII_TX_EN | SPI0_SOUT | QSPI_IOFA[2] | | ENET_MII_RMII_TX_CLK | | | SPI5_SIN | | | | Tri-State Input |
| 48 | PTD_11 | | | PTD_11 | eTMR2_CH1 | eTMR2_QD_PHA | ETM_TRACE_D2 | | SPI0_SCK | QSPI_IOFA[0] | ENET_MII_TXD2 | ENET_MII_RMII_TX_CLK | | ENET_MII_RMII_TX_EN | | SPI5_SOUT | | | Tri-State Input |
| 49 | PTD_10 | | | PTD_10 | eTMR2_CH0 | eTMR2_QD_PHB | ETM_TRACE_D3 | SPI0_SIN | CLKOUT_RUN | QSPI_SCKFA | ENET_MII_TXD3 | ENET_MII_RX_CLK | | eTMR4_CH2 | | SPI5_SCK | SCU_CLKOUT | | Tri-State Input |
| 50 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 51 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 52 | PTC_1 | ADC0_S9 | ADC0_S9 | PTC_1 | eTMR0_CH1 | SPI2_SOUT | CAN3_TX | | eTMR1_CH7 | | CAN3_RX | ENET_MII_RMII_RXD[0] | ENET_MII_RX_CLK | | | ENET_MII_RMII_RXD[1] | | QSPI_SCKFB | Tri-State Input |
| 53 | PTC_0 | ADC0_S8 | ADC0_S8 | PTC_0 | eTMR0_CH0 | SPI2_SIN | CAN3_RX | | eTMR1_CH6 | ENET_MII_RMII_TX_CLK | CAN3_TX | ENET_MII_RMII_RXD[1] | | | | ENET_MII_RMII_RXD[0] | | QSPI_DQSB | Tri-State Input |
| 54 | PTD_9 | | | PTD_9 | LINFlexD4_TX | | eTMR2_FLT3 | | eTMR1_CH5 | | | ENET_MII_RXD2 | I2C1_SCL | LINFlexD6_TX | FMU_ERR_IN2 | ENET_MII_RMII_RXD[0] | | QSPI_IOFB[4] | Tri-State Input |
| 55 | PTD_8 | | | PTD_8 | LINFlexD4_RX | | eTMR2_FLT2 | | eTMR1_CH4 | | SPI3_SOUT | ENET_MII_RXD3 | I2C1_SDA | LINFlexD6_RX | FMU_ERR_IN3 | ENET_MII_RMII_RXD[1] | | QSPI_IOFB[5] | Tri-State Input |
| 56 | PTC_17 | ADC0_S15 | ADC0_S15 | PTC_17 | eTMR1_FLT3 | CAN2_TX | SPI4_PCS0 | eTMR2_CH1 | | | SPI3_SCK | | | | | ENET_MII_RMII_RX_DV | | QSPI_IOFB[6] | Tri-State Input |
| 57 | PTC_16 | ADC0_S14 | ADC0_S14 | PTC_16 | eTMR1_FLT2 | CAN2_RX | SPI4_SCK | eTMR2_CH0 | | I2C1_SDA | SPI3_SIN | eTMR4_CH1 | | | LINFlexD2_RX | ENET_MII_RMII_RX_ER | | QSPI_IOFB[7] | Tri-State Input |
| 58 | PTB_22 | ADC0_S19 | ADC0_S19 | PTB_22 | eTMR5_CH2 | SPI3_PCS1 | | LINFlexD1_TX | | | CAN2_RX | ENET_MII_CRS | CAN1_TX | | | | | QSPI_IOFB[3] | Tri-State Input |
| 59 | PTC_15 | ADC0_S13 | ADC0_S13 | PTC_15 | eTMR1_CH3 | SPI2_SCK | SPI4_SIN | LINFlexD4_TX | TMU_IN8 | I2C1_SCL | CAN2_TX | ENET_MII_CRS | CAN1_RX | LINFlexD2_TX | | ENET_MII_RMII_RX_DV | ENET_MII_RXD2 | QSPI_PCSFB | Tri-State Input |
| 60 | PTB_23 | ADC0_S20 | ADC0_S20 | PTB_23 | | LINFlexD1_RX | | | | CAN1_RX | | ENET_MII_COL | eTMR5_CH3 | | | | | | Tri-State Input |
| 61 | PTC_14 | ADC0_S12 | ADC0_S12 | PTC_14 | eTMR1_CH2 | SPI2_PCS0 | SPI4_SOUT | LINFlexD4_RX | TMU_IN9 | eTMR3_CH4 | | ENET_MII_COL | CAN2_RX | | | ENET_MII_RMII_RX_ER | ENET_MII_RXD3 | | Tri-State Input |
| 62 | PTB_25 | ADC0_S21 | ADC0_S21 | PTB_25 | | | SPI4_PCS1 | SPI2_PCS0 | | | | eTMR5_CH5 | CAN2_TX | | | | | | Tri-State Input |
| 63 | PTB_3 | ADC0_S7 | ADC0_S7 | PTB_3 | eTMR1_CH1 | SPI0_SIN | eTMR1_QD_PHA | CAN4_TX | TMU_IN2 | | | | | SPI2_SOUT | SAI0_MCLK | | | | Tri-State Input |
| 64 | PTB_27 | ADC0_S22 | ADC0_S22 | PTB_27 | eTMR5_FLT2 | | | SPI2_SOUT | | | LINFlexD5_TX | eTMR5_CH7 | | | | | MPWM0_CH0 | | | Tri-State Input |
| 65 | PTB_28 | ADC0_S23 | ADC0_S23 | PTB_28 | eTMR5_FLT3 | | | SPI2_SIN | | ENET_PPS3 | | LINFlexD5_RX | | | | | MPWM0_CH1 | | | Tri-State Input |
| 66 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 67 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 68 | PTB_2 | ADC0_S6 | ADC0_S6 | PTB_2 | eTMR1_CH0 | SPI0_SCK | eTMR1_QD_PHB | | TMU_IN3 | SAI0_DATA0 | | CAN4_RX | LINFlexD9_RX | | SPI2_SIN | | MPWM0_CH2 | | Tri-State Input |
| 69 | PTB_29 | | | PTB_29 | | | | SPI2_SCK | | SAI0_DATA1 | LINFlexD6_TX | | LINFlexD9_TX | | | | MPWM0_CH3 | | | Tri-State Input |
| 70 | PTC_13 | | | PTC_13 | eTMR3_CH7 | eTMR2_CH7 | | | | SAI0_SYNC | | | | eTMR3_CH3 | | | | | | Tri-State Input |
| 71 | PTC_12 | | | PTC_12 | eTMR3_CH6 | eTMR2_CH6 | SPI2_PCS1 | | | SAI0_BCLK | | CAN6_TX | | eTMR3_CH2 | | | | | | Tri-State Input |
| 72 | PTC_19 | | | PTC_19 | | | | SPI2_PCS1 | | SAI0_DATA3 | LINFlexD7_TX | CAN6_RX | | | | | MPWM0_CH7 | | | Tri-State Input |
| 73 | PTC_23 | | | PTC_23 | SPI0_SCK | | | | | | | | | | | | MPWM0_CH11 | | | Tri-State Input |
| 74 | PTC_11 | | | PTC_11 | eTMR3_CH5 | eTMR4_CH2 | CAN5_TX | | TMU_IN10 | | | CAN5_RX | | eTMR3_CH1 | SPI4_SOUT | | | | | Tri-State Input |
| 75 | PTC_10 | ADC1_S27 | ADC1_S27 | PTC_10 | eTMR3_CH4 | | CAN5_RX | SPI4_PCS0 | TMU_IN11 | eTMR3_CH0 | eTMR0_CH6 | | CAN5_TX | | SPI2_PCS1 | | | | | Tri-State Input |
| 76 | PTB_1 | ADC0_S5 | ADC0_S5 | PTB_1 | LINFlexD0_TX | SPI0_SOUT | TCLK_IN0 | CAN0_TX | eTMR4_CH5 | | | | eTMR3_CH5 | | eTMR0_CH7 | | MPWM0_CH0 | | | Tri-State Input |
| 77 | PTB_0 | ADC0_S4 | ADC0_S4 | PTB_0 | LINFlexD0_RX | SPI0_PCS0 | LPTMR0_ALT3 | CAN0_RX | eTMR4_CH6 | | | | eTMR3_CH6 | | eTMR0_CH3 | | MPWM0_CH1 | | | Tri-State Input |
| 78 | PTC_28 | | | PTC_28 | eTMR4_CH7 | | | I2C1_SCL | | | CAN3_TX | | | eTMR3_CH7 | | | | | | Tri-State Input |
| 79 | PTC_9 | ACMP1_IN6 | ACMP1_IN6 | PTC_9 | LINFlexD1_TX | eTMR1_FLT1 | eTMR5_CH0 | CAN4_TX | SPI0_SIN | I2C0_SDA | | CAN1_RX | eTMR4_CH0 | | | SPI5_PCS1 | MPWM0_CH2 | | | Tri-State Input |
| 80 | PTC_8 | DAC0_OUT | DAC0_OUT | PTC_8 | LINFlexD1_RX | eTMR1_FLT0 | eTMR5_CH1 | CAN4_RX | SPI0_SCK | I2C0_SCL | | CAN1_TX | eTMR4_CH1 | | | SPI5_PCS0 | MPWM0_CH3 | | | Tri-State Input |
| 81 | PTC_29 | | | PTC_29 | eTMR5_CH2 | | | I2C1_SDA | | | CAN3_RX | eTMR4_CH2 | | | | | | | | Tri-State Input |
| 82 | PTA_7 | ADC0_S3 | ADC0_S3 | PTA_7 | eTMR0_FLT2 | eTMR5_CH3 | RTC_CLKIN | I2C2_SCL | | | LINFlexD3_TX | SPI0_PCS1 | eTMR4_CH3 | CAN0_TX | | | SPI5_SCK | | | Tri-State Input |
| 83 | PTA_6 | ADC0_S2 | ADC0_S2 | PTA_6 | eTMR0_FLT1 | SPI1_PCS1 | eTMR5_CH5 | I2C2_SDA | SPI3_PCS1 | | LINFlexD3_RX | CAN0_RX | eTMR4_CH5 | | | SPI5_SIN | | | | Tri-State Input |
| 84 | PTC_30 | | | PTC_30 | eTMR5_CH4 | | | | | | CAN4_TX | eTMR4_CH4 | | | | | | | | Tri-State Input |
| 85 | PTA_17 | | | PTA_17 | eTMR0_CH6 | eTMR3_FLT0 | | eTMR5_FLT0 | SPI3_SOUT | | LINFlexD4_TX | | | | | | MPWM2_CH0 | | | Tri-State Input |
| 86 | PTC_31 | | | PTC_31 | eTMR5_CH6 | | I2C1_SDA | | | | CAN4_RX | | eTMR4_CH6 | | | | | | | Tri-State Input |
| 87 | PTE_7 | | | PTE_7 | eTMR0_CH7 | eTMR3_FLT0 | | | SPI3_SCK | | | LINFlexD4_RX | | SPI5_SOUT | | | | | Tri-State Input |
| 88 | PTD_18 | ADC1_S16 | ADC1_S16 | PTD_18 | eTMR5_CH7 | CAN5_TX | I2C1_SCL | I2C1_SDA | | | CAN7_TX | | | | | | | | | Tri-State Input |
| 89 | PTD_19 | ADC1_S17 | ADC1_S17 | PTD_19 | | CAN5_RX | | I2C1_SCL | | | CAN7_RX | | | | | | | | | Tri-State Input |
| 90 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 91 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 92 | PTA_17 | | | PTA_17 | eTMR0_CH6 | eTMR3_FLT0 | | eTMR5_FLT0 | SPI3_SOUT | | LINFlexD4_TX | | | | | | MPWM2_CH0 | | | Tri-State Input |
| 93 | PTB_17 | ADC1_S26 | ADC1_S26 | PTB_17 | eTMR0_CH5 | SPI1_PCS3 | eTMR5_FLT1 | | SPI3_PCS0 | | LINFlexD4_RX | | eTMR3_CH7 | | | | MPWM2_CH1 | | | Tri-State Input |
| 94 | PTB_16 | ADC1_S15 | ADC1_S15 | PTB_16 | eTMR0_CH4 | SPI1_SOUT | LINFlexD4_TX | | | | | SENT1_RX_IN0 | | | | | | | | Tri-State Input |
| 95 | PTB_15 | ADC1_S14 | ADC1_S14 | PTB_15 | eTMR0_CH3 | SPI1_SIN | | | LINFlexD7_TX | | | SENT1_RX_IN1 | | | | | MPWM2_CH2 | | | Tri-State Input |
| 96 | PTB_14 | ADC1_S9 | ADC1_S9 | PTB_14 | eTMR0_CH2 | SPI1_SCK | | | LINFlexD7_RX | | | SENT1_RX_IN2 | | | | | MPWM2_CH3 | | | Tri-State Input |
| 97 | PTB_13 | ADC1_S8 | ADC1_S8 | PTB_13 | eTMR0_CH1 | eTMR3_FLT1 | CAN2_TX | | | LINFlexD8_TX | SPI3_PCS2 | SENT1_RX_IN3 | | | | | | | | Tri-State Input |
| 98 | PTB_12 | ADC1_S7 | ADC1_S7 | PTB_12 | eTMR0_CH0 | eTMR3_FLT2 | CAN2_RX | | | LINFlexD8_RX | SPI3_PCS3 | | | | | | | | | Tri-State Input |
| 99 | PTD_22 | ADC1_S18 | ADC1_S18 | PTD_22 | eTMR4_FLT2 | | | | | | | eTMR5_CH3 | | | | | | | | Tri-State Input |
| 100 | PTD_4 | ADC1_S6 | ADC1_S6 | PTD_4 | eTMR0_FLT3 | eTMR3_FLT3 | | | | SPI5_PCS0 | | eTMR5_CH7 | SPI1_PCS1 | | SPI5_PCS2 | | | | | Tri-State Input |
| 101 | PTD_3 | ADC1_S3 | ADC1_S3 | PTD_3 | eTMR3_CH5 | SPI1_PCS0 | I2C1_SCL | CAN5_TX | TMU_IN4 | CORE_NMI_b | | eTMR5_CH6 | LINFlexD3_RX | | | | | | | Tri-State Input |
| 102 | PTD_2 | ADC1_S2 | ADC1_S2 | PTD_2 | eTMR3_CH4 | SPI1_SOUT | I2C1_SDA | CAN5_RX | TMU_IN5 | SPI5_SOUT | | eTMR5_CH5 | LINFlexD3_TX | | | | | | | Tri-State Input |
| 103 | PTD_23 | ADC1_S19 | ADC1_S19 | PTD_23 | eTMR4_FLT3 | | | | | | | eTMR5_CH4 | | | | | | | | Tri-State Input |
| 104 | PTA_3 | ADC1_S1 | ADC1_S1 | PTA_3 | eTMR3_CH1 | I2C0_SCL | | | LINFlexD0_TX | SPI5_SCK | FMU_ERR_OUT1 | eTMR5_CH4 | SPI1_SCK | | | | | FMU_ERR_IN1 | | Tri-State Input |
| 105 | PTA_2 | ADC1_S0/ACMP1_IN2 | ADC1_S0/ACMP1_IN2 | PTA_2 | eTMR3_CH0 | I2C0_SDA | | | LINFlexD0_RX | SPI5_SIN | FMU_ERR_OUT0 | eTMR5_CH3 | | | SPI1_SIN | | | FMU_ERR_IN0 | | Tri-State Input |
| 106 | PTD_24 | ADC1_S20 | ADC1_S20 | PTD_24 | | | | | | | | | eTMR5_CH5 | | | | | | | | Tri-State Input |
| 107 | PTB_11 | ADC1_S30 | ADC1_S30 | PTB_11 | eTMR3_CH3 | LINFlexD5_TX | | | | | SPI4_SIN | eTMR5_CH2 | | | | | | | | Tri-State Input |
| 108 | PTB_10 | ADC1_S29 | ADC1_S29 | PTB_10 | eTMR3_CH2 | LINFlexD5_RX | SAI1_MCLK | LINFlexD9_TX | | | SPI4_SCK | eTMR5_CH1 | | | | | | | | Tri-State Input |
| 109 | PTB_9 | ADC0_S25 | ADC0_S25 | PTB_9 | eTMR5_CH0 | eTMR3_CH1 | SAI1_DATA0 | LINFlexD9_RX | | | SPI4_SOUT | | | | | | | | | Tri-State Input |
| 110 | PTD_27 | ADC1_S21 | ADC1_S21 | PTD_27 | eTMR5_FLT2 | | | | SPI5_SOUT | | | | | | | | | | | | Tri-State Input |
| 111 | PTB_8 | ADC0_S24 | ADC0_S24 | PTB_8 | eTMR3_CH0 | | SAI1_BCLK | | SPI0_PCS5 | | SPI4_PCS0 | eTMR4_CH7 | | | | | | | | | Tri-State Input |
| 112 | PTD_28 | ADC1_S22 | ADC1_S22 | PTD_28 | eTMR5_FLT3 | | | | SPI5_SIN | | | | | | | | | | | | Tri-State Input |
| 113 | PTA_1 | ADC0_S1/ACMP_IN1 | ADC0_S1/ACMP_IN1 | PTA_1 | eTMR1_CH1 | LINFlexD5_TX | | eTMR1_QD_PHA | SPI0_PCS6 | TMU_OUT0 | SPI4_PCS1 | | | | | | | | | | | Tri-State Input |
| 114 | PTD_29 | ADC1_S23 | ADC1_S23 | PTD_29 | | | | | SPI5_PCS2 | | | | | | | | | | | | Tri-State Input |
| 115 | PTA_0 | ADC0_S0/ACMP_IN0 | ADC0_S0/ACMP_IN0 | PTA_0 | eTMR2_CH1 | LINFlexD5_RX | | eTMR2_QD_PHA | SPI0_PCS7 | TMU_OUT3 | SPI4_PCS2 | | eTMR3_CH0 | | | | | FMU_ERR_IN2 | | Tri-State Input |
| 116 | PTD_30 | | | PTD_30 | | | | | SPI5_PCS3 | | | | | | | | | | | | Tri-State Input |
| 117 | PTC_7 | ADC1_S5 | ADC1_S5 | PTC_7 | LINFlexD1_TX | CAN1_TX | eTMR3_CH3 | eTMR3_CH7 | eTMR1_QD_PHA | | I2C1_SCL | | SPI0_PCS0 | | CAN2_TX | | | FMU_ERR_IN3 | | Tri-State Input |
| 118 | PTC_6 | ADC1_S4 | ADC1_S4 | PTC_6 | LINFlexD1_RX | CAN1_RX | eTMR3_CH2 | eTMR3_CH6 | eTMR1_QD_PHB | | I2C1_SDA | | SPI0_PCS1 | | CAN2_RX | SPI1_PCS1 | MPWM1_CH9 | | | Tri-State Input |
| 119 | PTA_16 | ADC1_S13 | ADC1_S13 | PTA_16 | eTMR1_CH3 | SPI1_PCS2 | SPI0_PCS4 | LINFlexD6_TX | | | SPI4_PCS3 | | | | | | MPWM1_CH0 | | | Tri-State Input |
| 120 | PTA_15 | ADC1_S12 | ADC1_S12 | PTA_15 | eTMR1_CH2 | SPI0_PCS3 | SPI2_PCS3 | LINFlexD6_RX | SPI5_PCS0 | SAI0_SYNC | | | | | | | MPWM1_CH1 | | | Tri-State Input |
| 121 | PTE_6 | ADC1_S11 | ADC1_S11 | PTE_6 | SPI0_PCS2 | | eTMR3_CH7 | | SAI0_DATA1 | | eTMR4_CH6 | | ETM_TRACE_D2 | ETM_TRACE_CLKOUT | | | MPWM1_CH2 | | | Tri-State Input |
| 122 | PTE_2 | ADC1_S10 | ADC1_S10 | PTE_2 | SPI0_SOUT | LPTMR0_ALT3 | eTMR3_CH6 | | SAI0_DATA2 | | eTMR0_CH3 | eTMR4_CH0 | | ETM_TRACE_D3 | | | MPWM1_CH3 | | | Tri-State Input |
| 123 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 124 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 125 | PTE_19 | | | PTE_19 | eTMR2_CH6 | | | I2C4_SDA | | | | | | | | | | | | | | Tri-State Input |
| 126 | PTE_20 | | | PTE_20 | eTMR4_CH0 | | | I2C4_SCL | | | eTMR3_CH0 | | | | | | | | | | Tri-State Input |
| 127 | PTA_14 | ADC1_S28 | ADC1_S28 | PTA_14 | eTMR0_FLT0 | eTMR3_FLT1 | | | eTMR1_FLT0 | SAI0_DATA3 | | eTMR3_CH4 | SPI1_PCS3 | SPI5_PCS1 | | | MPWM1_CH0 | | | Tri-State Input |
| 128 | PTE_21 | | | PTE_21 | eTMR4_CH1 | | | | SPI4_SIN | | | eTMR3_CH1 | | | | | MPWM1_CH1 | | | Tri-State Input |
| 129 | PTE_22 | | | PTE_22 | eTMR4_CH2 | | | | SPI4_SCK | | | eTMR3_CH2 | | | | | MPWM1_CH2 | | | Tri-State Input |
| 130 | PTA_13 | ADC1_S25 | ADC1_S25 | PTA_13 | eTMR1_CH7 | CAN1_TX | SPI3_PCS0 | | eTMR2_QD_PHA | SAI0_DATA0 | SPI1_PCS4 | eTMR3_CH3 | | | | | MPWM1_CH3 | | | Tri-State Input |
| 131 | PTE_23 | | | PTE_23 | eTMR4_CH3 | CAN1_RX | | | SPI4_PCS0 | | | eTMR3_CH3 | | | | | MPWM1_CH4 | | | Tri-State Input |
| 132 | PTE_24 | | | PTE_24 | eTMR4_CH4 | CAN2_TX | | | SPI4_PCS1 | | | eTMR3_CH4 | | | | | MPWM1_CH5 | | | Tri-State Input |
| 133 | PTE_25 | | | PTE_25 | eTMR4_CH5 | CAN2_RX | | | SPI4_SOUT | | | eTMR3_CH5 | | | | | MPWM1_CH6 | | | Tri-State Input |
| 134 | PTA_12 | ADC1_S24 | ADC1_S24 | PTA_12 | eTMR1_CH6 | CAN1_RX | SPI3_SCK | | eTMR2_QD_PHB | SAI0_BCLK | ACMP1_OUT | SPI1_PCS5 | eTMR3_CH2 | | CLKOUT_STANDBY | SENT0_RX_IN0 | MPWM1_CH7 | | | Tri-State Input |
| 135 | PTA_11 | | | PTA_11 | eTMR1_CH5 | CAN1_TX | SPI3_SIN | ACMP0_ACTIVE | SPI1_PCS0 | TMU_OUT8 | | eTMR3_CH1 | SPI7_PCS0 | | | SENT0_RX_IN1 | MPWM1_CH8 | | | Tri-State Input |
| 136 | PTA_10 | JTAG_TDO_SWD_SWO | | PTA_10 | eTMR1_CH4 | | SPI3_SOUT | | | TMU_OUT9 | | | | | | SENT0_RX_IN2 | | JTAG_TDO_SWD_SWO | | Tri-State Input |
| 137 | PTE_1 | | | PTE_1 | SPI0_SIN | | I2C1_SCL | SPI1_PCS0 | eTMR1_FLT1 | TMU_OUT10 | | SPI0_SCK | SPI7_SIN | LINFlexD7_TX | | SENT0_RX_IN3 | MPWM1_CH10 | | | Tri-State Input |
| 138 | PTE_0 | | | PTE_0 | SPI0_SCK | TCLK_IN1 | I2C1_SDA | SPI1_SOUT | eTMR1_FLT2 | TMU_OUT11 | | SPI0_SIN | SPI7_SOUT | LINFlexD7_RX | | | MPWM1_CH11 | | | Tri-State Input |
| 139 | PTC_5 | JTAG_TDI | | PTC_5 | eTMR2_CH0 | RTC_CLKOUT | SPI3_PCS1 | I2C3_SDA | eTMR2_QD_PHB | SAI0_MCLK | | | SPI7_SCK | | | | MPWM1_CH13 | JTAG_TDI | | Pull Down Input |
| 140 | PTC_4 | JTAG_TCK_SWD_CLK | ACMP0_IN2/ACMP1_IN3 | PTC_4 | eTMR1_CH0 | RTC_CLKOUT | | I2C3_SCL | eTMR1_QD_PHB | | | | | | | | | JTAG_TCK_SWD_CLK | | Pull Up Input |
| 141 | PTA_5 | RCU_RESET_b | | PTA_5 | CAN3_TX | TCLK_IN1 | | | | FMU_ERR_IN3 | | | | | | | | RCU_RESET_b | | Pull Up Input |
| 142 | PTA_4 | JTAG_TMS_SWD_IO | | PTA_4 | CAN3_RX | | ACMP0_OUT | | | FMU_ERR_IN2 | | SPI7_PCS1 | | | | | | JTAG_TMS_SWD_IO | | Pull Up Input |
| 143 | PTA_9 | ADC0_S31 | ADC0_S31 | PTA_9 | LINFlexD2_TX | SPI2_PCS0 | SPI1_SIN | eTMR3_FLT2 | eTMR1_FLT3 | eTMR4_FLT0 | | SPI3_PCS0 | SPI7_PCS2 | | FMU_ERR_IN2 | | MPWM1_CH14 | | | Tri-State Input |
| 144 | PTA_8 | ADC0_S26 | ADC0_S26 | PTA_8 | LINFlexD2_RX | SPI2_SOUT | SPI1_SCK | eTMR3_FLT3 | eTMR4_FLT1 | | eTMR4_CH4 | | | FMU_ERR_IN3 | | MPWM1_CH15 | | | | Tri-State Input |

## 3. 100LQFP 封装

| PIN | NAME | Default Function | ALT0 | ALT1 | ALT2 | ALT3 | ALT4 | ALT5 | ALT6 | ALT7 | Default State |
|-----|------|------------------|------|------|------|------|------|------|------|------|---------------|
| 1 | PTE_16 | ADC0_S28 | ADC0_S28 | PTE_16 | LINFlexD3_TX | SPI2_SIN | eTMR2_CH7 | eTMR4_FLT0 | | TMU_OUT7 | FMU_ERR_OUT1 | SPI6_PCS0 | | | | | MPWM2_CH3 | FMU_ERR_IN1 | Tri-State Input |
| 2 | PTE_15 | ADC0_S27 | ADC0_S27 | PTE_15 | LINFlexD3_RX | SPI2_SCK | eTMR2_CH6 | eTMR4_FLT1 | | TMU_OUT6 | FMU_ERR_OUT0 | SPI6_PCS1 | ACMP1_ACTIVE | | | | MPWM2_CH4 | FMU_ERR_IN0 | Tri-State Input |
| 3 | VDD11 | VDD11 | VDD11 | | | | | | | | | | | | | | | | | VDD11 |
| 4 | VDD25 | VDD25 | VDD25 | | | | | | | | | | | | | | | | | VDD25 |
| 5 | PTE_11 | ADC0_S30 | ADC0_S30 | PTE_11 | SPI2_PCS0 | LPTMR0_ALT1 | eTMR2_CH5 | LINFlexD3_TX | ETM_TRACE_D0 | TMU_OUT5 | LINFlexD4_TX | | | | | SENT1_RX_IN0 | MPWM2_CH8 | | Tri-State Input |
| 6 | PTE_10 | ADC0_S29 | ADC0_S29 | PTE_10 | SCU_CLKOUT | SPI2_PCS1 | eTMR2_CH4 | LINFlexD3_RX | CLKOUT_STANDBY | TMU_OUT4 | LINFlexD4_RX | | SPI3_SIN | | | SENT1_RX_IN1 | MPWM2_CH9 | | Tri-State Input |
| 7 | PTE_13 | | | PTE_13 | eTMR4_CH5 | SPI2_PCS2 | eTMR2_FLT0 | SPI2_PCS0 | | | FMU_ERR_IN3 | | | | eTMR3_CH5 | SENT1_RX_IN2 | MPWM2_CH10 | | Tri-State Input |
| 8 | PTE_5 | | | PTE_5 | TCLK_IN2 | eTMR2_QD_PHA | eTMR2_CH3 | CAN0_TX | eTMR3_CH5 | | FMU_ERR_IN2 | | | | | SENT1_RX_IN3 | MPWM2_CH12 | | Tri-State Input |
| 9 | PTE_4 | | | PTE_4 | ETM_TRACE_D1 | eTMR2_QD_PHB | eTMR2_CH2 | CAN0_RX | eTMR3_CH4 | | SPI0_PCS0 | eTMR3_CH7 | | SPI1_PCS1 | | | MPWM2_CH13 | | Tri-State Input |
| 10 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 11 | VDDA | VDDA | VDDA | | | | | | | | | | | | | | | | | VDDA |
| 12 | VREFH | VREFH | VREFH | | | | | | | | | | | | | | | | | VREFH |
| 13 | VREFL | VREFL | VREFL | | | | | | | | | | | | | | | | | VREFL |
| 14 | VSSA | VSSA | VSSA | | | | | | | | | | | | | | | | | VSSA |
| 15 | PTB_7 | EXTAL | EXTAL | PTB_7 | I2C0_SCL | | SPI3_SCK | eTMR4_FLT3 | | TMU_OUT2 | | | | | | | | | | Tri-State Input |
| 16 | PTB_6 | XTAL | XTAL | PTB_6 | I2C0_SDA | | SPI3_SIN | eTMR4_FLT2 | | TMU_OUT1 | | | | | | | | | | Tri-State Input |
| 17 | PTE_14 | | | PTE_14 | eTMR0_FLT1 | | eTMR2_FLT1 | SCU_CLKOUT | | ENET_PPS1 | CAN4_RX | | eTMR2_CH3 | LINFlexD5_TX | | | | | Tri-State Input |
| 18 | PTE_3 | | | PTE_3 | eTMR0_FLT0 | SPI1_SIN | eTMR2_FLT0 | SPI3_SOUT | TMU_IN6 | ACMP0_OUT | CAN4_TX | eTMR2_CH3 | | ENET_PPS0 | LINFlexD5_RX | | | | Tri-State Input |
| 19 | PTE_12 | DAC1_OUT | DAC1_OUT | PTE_12 | eTMR0_FLT3 | LINFlexD2_TX | eTMR5_FLT0 | SPI3_PCS0 | | | eTMR3_CH5 | ENET_PPS3 | | CAN5_TX | | | | | Tri-State Input |
| 20 | PTD_17 | | | PTD_17 | eTMR0_FLT2 | LINFlexD2_RX | eTMR5_FLT1 | SPI3_PCS0 | | ENET_PPS2 | SPI5_PCS0 | | CAN5_RX | eTMR2_CH2 | ENET_MII_RMII_MDC | | | | Tri-State Input |
| 21 | PTD_16 | EXTAL32 | EXTAL32 | PTD_16 | eTMR0_CH1 | CAN4_TX | SPI0_SIN | ACMP0_ACTIVE | ETM_TRACE_D2 | ETM_TRACE_CLKOUT | | eTMR4_CH7 | | LINFlexD8_TX | | ENET_MII_RMII_MDIO | | | Tri-State Input |
| 22 | PTD_15 | XTAL32 | XTAL32 | PTD_15 | eTMR0_CH0 | CAN4_RX | SPI0_SCK | SPI3_PCS1 | ETM_TRACE_D3 | LINFlexD8_RX | SAI1_SYNC | ENET_PPS2 | | CAN3_RX | eTMR4_CH6 | | | | Tri-State Input |
| 23 | PTE_9 | | | PTE_9 | eTMR0_CH7 | SPI1_SCK | I2C2_SDA | ENET_PPS3 | ENET_MII_RMII_TX_EN | | SPI5_SOUT | | CAN3_TX | eTMR4_CH5 | | | | | Tri-State Input |
| 24 | PTD_14 | | | PTD_14 | eTMR2_CH5 | LINFlexD1_TX | I2C0_SCL | ENET_PPS0 | SAI1_MCLK | CLKOUT_RUN | SPI5_SCK | SPI5_PCS3 | SCU_CLKOUT | ACMP0_ACTIVE | | | MPWM2_CH6 | | | Tri-State Input |
| 25 | PTD_13 | | | PTD_13 | eTMR2_CH4 | LINFlexD1_RX | I2C0_SDA | ENET_PPS1 | SAI1_DATA0 | RTC_CLKOUT | SPI5_SIN | SPI5_PCS2 | | | | | MPWM0_CH5 | | | Tri-State Input |
| 26 | PTE_8 | ACMP0_IN3 | ACMP0_IN3 | PTE_8 | eTMR0_CH6 | SPI5_PCS1 | I2C2_SCL | ENET_MII_RMII_MDC | SAI1_BCLK | | SPI3_PCS1 | | | | SENT0_RX_IN0 | QSPI_IOFA[6] | | | Tri-State Input |
| 27 | PTB_5 | | | PTB_5 | eTMR0_CH5 | SPI0_PCS1 | SPI0_PCS0 | CLKOUT_RUN | TMU_IN0 | ENET_MII_RMII_MDC | ENET_MII_RMII_TXD[0] | eTMR4_CH3 | I2C2_SCL | | SENT0_RX_IN1 | QSPI_IOFA[7] | | | Tri-State Input |
| 28 | PTB_4 | ACMP1_IN4 | ACMP1_IN4 | PTB_4 | eTMR0_CH4 | SPI0_SOUT | | | TMU_IN1 | ENET_MII_RMII_MDIO | ENET_MII_RMII_TXD[1] | eTMR4_CH2 | SCU_CLKOUT | | SENT0_RX_IN2 | | | QSPI_IOFB[0] | Tri-State Input |
| 29 | PTC_3 | ADC0_S11/ACMP0_IN4 | ADC0_S11/ACMP0_IN4 | PTC_3 | eTMR0_CH3 | CAN0_TX | LINFlexD0_TX | SPI4_PCS0 | QSPI_PCSFA | | | | | | SENT0_RX_IN3 | | | QSPI_IOFB[3] | Tri-State Input |
| 30 | PTC_2 | ADC0_S10/ACMP0_IN5 | ADC0_S10/ACMP0_IN5 | PTC_2 | eTMR0_CH2 | CAN0_RX | LINFlexD0_RX | SPI4_SCK | ETM_TRACE_CLKOUT | QSPI_IOFA[3] | ENET_MII_RMII_TXD[1] | SPI0_PCS2 | SPI3_PCS2 | ENET_MII_RMII_TXD[0] | | | | | Tri-State Input |
| 31 | PTD_7 | ACMP0_IN6 | ACMP0_IN6 | PTD_7 | LINFlexD2_TX | eTMR0_CH3 | eTMR2_FLT3 | SPI4_SIN | ETM_TRACE_D0 | QSPI_IOFA[1] | ENET_MII_RMII_TXD[0] | | SPI3_PCS3 | SPI0_PCS3 | ENET_MII_RMII_TXD[1] | | | | Tri-State Input |
| 32 | PTD_6 | ACMP_IN7 | ACMP_IN7 | PTD_6 | LINFlexD2_RX | eTMR0_CH2 | eTMR2_FLT2 | SPI4_SOUT | | SPI0_PCS0 | ENET_MII_TXD3 | ENET_MII_RMII_TX_CLK | | eTMR4_CH4 | ENET_MII_TXD2 | | | QSPI_IOFB[1] | Tri-State Input |
| 33 | PTD_5 | | | PTD_5 | eTMR2_CH3 | LPTMR0_ALT2 | eTMR2_FLT1 | SPI4_PCS1 | TMU_IN7 | SPI0_PCS1 | ENET_MII_TXD2 | ENET_MII_RX_CLK | | eTMR0_CH2 | ENET_MII_TXD3 | | | QSPI_IOFB[2] | Tri-State Input |
| 34 | PTD_12 | | | PTD_12 | eTMR2_CH2 | | ETM_TRACE_D1 | ENET_MII_RMII_TX_EN | SPI0_SOUT | QSPI_IOFA[2] | | ENET_MII_RMII_TX_CLK | | | SPI5_SIN | | | | Tri-State Input |
| 35 | PTD_11 | | | PTD_11 | eTMR2_CH1 | eTMR2_QD_PHA | ETM_TRACE_D2 | | SPI0_SCK | QSPI_IOFA[0] | ENET_MII_TXD2 | ENET_MII_RMII_TX_CLK | | ENET_MII_RMII_TX_EN | | SPI5_SOUT | | | Tri-State Input |
| 36 | PTD_10 | | | PTD_10 | eTMR2_CH0 | eTMR2_QD_PHB | ETM_TRACE_D3 | SPI0_SIN | CLKOUT_RUN | QSPI_SCKFA | ENET_MII_TXD3 | ENET_MII_RX_CLK | | eTMR4_CH2 | | SPI5_SCK | SCU_CLKOUT | | Tri-State Input |
| 37 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 38 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 39 | PTC_1 | ADC0_S9 | ADC0_S9 | PTC_1 | eTMR0_CH1 | SPI2_SOUT | CAN3_TX | | eTMR1_CH7 | | CAN3_RX | ENET_MII_RMII_RXD[0] | ENET_MII_RX_CLK | | | ENET_MII_RMII_RXD[1] | | QSPI_SCKFB | Tri-State Input |
| 40 | PTC_0 | ADC0_S8 | ADC0_S8 | PTC_0 | eTMR0_CH0 | SPI2_SIN | CAN3_RX | | eTMR1_CH6 | ENET_MII_RMII_TX_CLK | CAN3_TX | ENET_MII_RMII_RXD[1] | | | | ENET_MII_RMII_RXD[0] | | QSPI_DQSB | Tri-State Input |
| 41 | PTD_9 | | | PTD_9 | LINFlexD4_TX | | eTMR2_FLT3 | | eTMR1_CH5 | | | ENET_MII_RXD2 | I2C1_SCL | LINFlexD6_TX | FMU_ERR_IN2 | ENET_MII_RMII_RXD[0] | | QSPI_IOFB[4] | Tri-State Input |
| 42 | PTD_8 | | | PTD_8 | LINFlexD4_RX | | eTMR2_FLT2 | | eTMR1_CH4 | | SPI3_SOUT | ENET_MII_RXD3 | I2C1_SDA | LINFlexD6_RX | FMU_ERR_IN3 | ENET_MII_RMII_RXD[1] | | QSPI_IOFB[5] | Tri-State Input |
| 43 | PTC_17 | ADC0_S15 | ADC0_S15 | PTC_17 | eTMR1_FLT3 | CAN2_TX | SPI4_PCS0 | eTMR2_CH1 | | | SPI3_SCK | | | | | ENET_MII_RMII_RX_DV | | QSPI_IOFB[6] | Tri-State Input |
| 44 | PTC_16 | ADC0_S14 | ADC0_S14 | PTC_16 | eTMR1_FLT2 | CAN2_RX | SPI4_SCK | eTMR2_CH0 | | I2C1_SDA | SPI3_SIN | eTMR4_CH1 | | | LINFlexD2_RX | ENET_MII_RMII_RX_ER | | QSPI_IOFB[7] | Tri-State Input |
| 45 | PTC_15 | ADC0_S13 | ADC0_S13 | PTC_15 | eTMR1_CH3 | SPI2_SCK | SPI4_SIN | LINFlexD4_TX | TMU_IN8 | I2C1_SCL | CAN2_TX | ENET_MII_CRS | CAN1_RX | LINFlexD2_TX | | ENET_MII_RMII_RX_DV | ENET_MII_RXD2 | QSPI_PCSFB | Tri-State Input |
| 46 | PTC_14 | ADC0_S12 | ADC0_S12 | PTC_14 | eTMR1_CH2 | SPI2_PCS0 | SPI4_SOUT | LINFlexD4_RX | TMU_IN9 | eTMR3_CH4 | | ENET_MII_COL | CAN2_RX | | | ENET_MII_RMII_RX_ER | ENET_MII_RXD3 | | Tri-State Input |
| 47 | PTB_3 | ADC0_S7 | ADC0_S7 | PTB_3 | eTMR1_CH1 | SPI0_SIN | eTMR1_QD_PHA | CAN4_TX | TMU_IN2 | | | | | SPI2_SOUT | SAI0_MCLK | | | | Tri-State Input |
| 48 | PTB_2 | ADC0_S6 | ADC0_S6 | PTB_2 | eTMR1_CH0 | SPI0_SCK | eTMR1_QD_PHB | | TMU_IN3 | SAI0_DATA0 | | CAN4_RX | LINFlexD9_RX | | SPI2_SIN | | MPWM0_CH2 | | Tri-State Input |
| 49 | PTC_13 | | | PTC_13 | eTMR3_CH7 | eTMR2_CH7 | | | | SAI0_SYNC | | | | eTMR3_CH3 | | | | | | Tri-State Input |
| 50 | PTC_12 | | | PTC_12 | eTMR3_CH6 | eTMR2_CH6 | SPI2_PCS1 | | | SAI0_BCLK | | CAN6_TX | | eTMR3_CH2 | | | | | | Tri-State Input |
| 51 | PTC_11 | | | PTC_11 | eTMR3_CH5 | eTMR4_CH2 | CAN5_TX | | TMU_IN10 | | | CAN5_RX | | eTMR3_CH1 | SPI4_SOUT | | | | | Tri-State Input |
| 52 | PTC_10 | ADC1_S27 | ADC1_S27 | PTC_10 | eTMR3_CH4 | | CAN5_RX | SPI4_PCS0 | TMU_IN11 | eTMR3_CH0 | eTMR0_CH6 | | CAN5_TX | | SPI2_PCS1 | | | | | Tri-State Input |
| 53 | PTB_1 | ADC0_S5 | ADC0_S5 | PTB_1 | LINFlexD0_TX | SPI0_SOUT | TCLK_IN0 | CAN0_TX | eTMR4_CH5 | | | | eTMR3_CH5 | | eTMR0_CH7 | | MPWM0_CH0 | | | Tri-State Input |
| 54 | PTB_0 | ADC0_S4 | ADC0_S4 | PTB_0 | LINFlexD0_RX | SPI0_PCS0 | LPTMR0_ALT3 | CAN0_RX | eTMR4_CH6 | | | | eTMR3_CH6 | | eTMR0_CH3 | | MPWM0_CH1 | | | Tri-State Input |
| 55 | PTC_9 | ACMP1_IN6 | ACMP1_IN6 | PTC_9 | LINFlexD1_TX | eTMR1_FLT1 | eTMR5_CH0 | CAN4_TX | SPI0_SIN | I2C0_SDA | | CAN1_RX | eTMR4_CH0 | | | SPI5_PCS1 | MPWM0_CH2 | | | Tri-State Input |
| 56 | PTC_8 | DAC0_OUT | DAC0_OUT | PTC_8 | LINFlexD1_RX | eTMR1_FLT0 | eTMR5_CH1 | CAN4_RX | SPI0_SCK | I2C0_SCL | | CAN1_TX | eTMR4_CH1 | | | SPI5_PCS0 | MPWM0_CH3 | | | Tri-State Input |
| 57 | PTA_7 | ADC0_S3 | ADC0_S3 | PTA_7 | eTMR0_FLT2 | eTMR5_CH3 | RTC_CLKIN | I2C2_SCL | | | LINFlexD3_TX | SPI0_PCS1 | eTMR4_CH3 | CAN0_TX | | | SPI5_SCK | | | Tri-State Input |
| 58 | PTA_6 | ADC0_S2 | ADC0_S2 | PTA_6 | eTMR0_FLT1 | SPI1_PCS1 | eTMR5_CH5 | I2C2_SDA | SPI3_PCS1 | | LINFlexD3_RX | CAN0_RX | eTMR4_CH5 | | | SPI5_SIN | | | | Tri-State Input |
| 59 | PTE_7 | | | PTE_7 | eTMR0_CH7 | eTMR3_FLT0 | | | SPI3_SCK | | | LINFlexD4_RX | | SPI5_SOUT | | | | | Tri-State Input |
| 60 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 61 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 62 | PTA_17 | | | PTA_17 | eTMR0_CH6 | eTMR3_FLT0 | | eTMR5_FLT0 | SPI3_SOUT | | LINFlexD4_TX | | | | | | MPWM2_CH0 | | | Tri-State Input |
| 63 | PTB_17 | ADC1_S26 | ADC1_S26 | PTB_17 | eTMR0_CH5 | SPI1_PCS3 | eTMR5_FLT1 | | SPI3_PCS0 | | LINFlexD4_RX | | eTMR3_CH7 | | | | MPWM2_CH1 | | | Tri-State Input |
| 64 | PTB_16 | ADC1_S15 | ADC1_S15 | PTB_16 | eTMR0_CH4 | SPI1_SOUT | LINFlexD4_TX | | | | | SENT1_RX_IN0 | | | | | | | | Tri-State Input |
| 65 | PTB_15 | ADC1_S14 | ADC1_S14 | PTB_15 | eTMR0_CH3 | SPI1_SIN | | | LINFlexD7_TX | | | SENT1_RX_IN1 | | | | | MPWM2_CH2 | | | Tri-State Input |
| 66 | PTB_14 | ADC1_S9 | ADC1_S9 | PTB_14 | eTMR0_CH2 | SPI1_SCK | | | LINFlexD7_RX | | | SENT1_RX_IN2 | | | | | MPWM2_CH3 | | | Tri-State Input |
| 67 | PTB_13 | ADC1_S8 | ADC1_S8 | PTB_13 | eTMR0_CH1 | eTMR3_FLT1 | CAN2_TX | | | LINFlexD8_TX | SPI3_PCS2 | SENT1_RX_IN3 | | | | | | | | Tri-State Input |
| 68 | PTB_12 | ADC1_S7 | ADC1_S7 | PTB_12 | eTMR0_CH0 | eTMR3_FLT2 | CAN2_RX | | | LINFlexD8_RX | SPI3_PCS3 | | | | | | | | | Tri-State Input |
| 69 | PTD_4 | ADC1_S6 | ADC1_S6 | PTD_4 | eTMR0_FLT3 | eTMR3_FLT3 | | | | SPI5_PCS0 | | eTMR5_CH7 | SPI1_PCS1 | | SPI5_PCS2 | | | | | Tri-State Input |
| 70 | PTD_3 | ADC1_S3 | ADC1_S3 | PTD_3 | eTMR3_CH5 | SPI1_PCS0 | I2C1_SCL | CAN5_TX | TMU_IN4 | CORE_NMI_b | | eTMR5_CH6 | LINFlexD3_RX | | | | | | | Tri-State Input |
| 71 | PTD_2 | ADC1_S2 | ADC1_S2 | PTD_2 | eTMR3_CH4 | SPI1_SOUT | I2C1_SDA | CAN5_RX | TMU_IN5 | SPI5_SOUT | | eTMR5_CH5 | LINFlexD3_TX | | | | | | | Tri-State Input |
| 72 | PTA_3 | ADC1_S1 | ADC1_S1 | PTA_3 | eTMR3_CH1 | I2C0_SCL | | | LINFlexD0_TX | SPI5_SCK | FMU_ERR_OUT1 | eTMR5_CH4 | SPI1_SCK | | | | | FMU_ERR_IN1 | | Tri-State Input |
| 73 | PTA_2 | ADC1_S0/ACMP1_IN2 | ADC1_S0/ACMP1_IN2 | PTA_2 | eTMR3_CH0 | I2C0_SDA | | | LINFlexD0_RX | SPI5_SIN | FMU_ERR_OUT0 | eTMR5_CH3 | | | SPI1_SIN | | | FMU_ERR_IN0 | | Tri-State Input |
| 74 | PTB_11 | ADC1_S30 | ADC1_S30 | PTB_11 | eTMR3_CH3 | LINFlexD5_TX | | | | | SPI4_SIN | eTMR5_CH2 | | | | | | | | Tri-State Input |
| 75 | PTB_10 | ADC1_S29 | ADC1_S29 | PTB_10 | eTMR3_CH2 | LINFlexD5_RX | SAI1_MCLK | LINFlexD9_TX | | | SPI4_SCK | eTMR5_CH1 | | | | | | | | Tri-State Input |
| 76 | PTB_9 | ADC0_S25 | ADC0_S25 | PTB_9 | eTMR5_CH0 | eTMR3_CH1 | SAI1_DATA0 | LINFlexD9_RX | | | SPI4_SOUT | | | | | | | | | Tri-State Input |
| 77 | PTB_8 | ADC0_S24 | ADC0_S24 | PTB_8 | eTMR3_CH0 | | SAI1_BCLK | | SPI0_PCS5 | | SPI4_PCS0 | eTMR4_CH7 | | | | | | | | | Tri-State Input |
| 78 | PTA_1 | ADC0_S1/ACMP_IN1 | ADC0_S1/ACMP_IN1 | PTA_1 | eTMR1_CH1 | LINFlexD5_TX | | eTMR1_QD_PHA | SPI0_PCS6 | TMU_OUT0 | SPI4_PCS1 | | | | | | | | | | | Tri-State Input |
| 79 | PTA_0 | ADC0_S0/ACMP_IN0 | ADC0_S0/ACMP_IN0 | PTA_0 | eTMR2_CH1 | LINFlexD5_RX | | eTMR2_QD_PHA | SPI0_PCS7 | TMU_OUT3 | SPI4_PCS2 | | eTMR3_CH0 | | | | | FMU_ERR_IN2 | | Tri-State Input |
| 80 | PTC_7 | ADC1_S5 | ADC1_S5 | PTC_7 | LINFlexD1_TX | CAN1_TX | eTMR3_CH3 | eTMR3_CH7 | eTMR1_QD_PHA | | I2C1_SCL | | SPI0_PCS0 | | CAN2_TX | | | FMU_ERR_IN3 | | Tri-State Input |
| 81 | PTC_6 | ADC1_S4 | ADC1_S4 | PTC_6 | LINFlexD1_RX | CAN1_RX | eTMR3_CH2 | eTMR3_CH6 | eTMR1_QD_PHB | | I2C1_SDA | | SPI0_PCS1 | | CAN2_RX | SPI1_PCS1 | MPWM1_CH9 | | | Tri-State Input |
| 82 | PTA_16 | ADC1_S13 | ADC1_S13 | PTA_16 | eTMR1_CH3 | SPI1_PCS2 | SPI0_PCS4 | LINFlexD6_TX | | | SPI4_PCS3 | | | | | | MPWM1_CH0 | | | Tri-State Input |
| 83 | PTA_15 | ADC1_S12 | ADC1_S12 | PTA_15 | eTMR1_CH2 | SPI0_PCS3 | SPI2_PCS3 | LINFlexD6_RX | SPI5_PCS0 | SAI0_SYNC | | | | | | | MPWM1_CH1 | | | Tri-State Input |
| 84 | PTE_6 | ADC1_S11 | ADC1_S11 | PTE_6 | SPI0_PCS2 | | eTMR3_CH7 | | SAI0_DATA1 | | eTMR4_CH6 | | ETM_TRACE_D2 | ETM_TRACE_CLKOUT | | | MPWM1_CH2 | | | Tri-State Input |
| 85 | PTE_2 | ADC1_S10 | ADC1_S10 | PTE_2 | SPI0_SOUT | LPTMR0_ALT3 | eTMR3_CH6 | | SAI0_DATA2 | | eTMR0_CH3 | eTMR4_CH0 | | ETM_TRACE_D3 | | | MPWM1_CH3 | | | Tri-State Input |
| 86 | VSS | VSS | VSS | | | | | | | | | | | | | | | | | VSS |
| 87 | VDD | VDD | VDD | | | | | | | | | | | | | | | | | VDD |
| 88 | PTA_14 | ADC1_S28 | ADC1_S28 | PTA_14 | eTMR0_FLT0 | eTMR3_FLT1 | | | eTMR1_FLT0 | SAI0_DATA3 | | eTMR3_CH4 | SPI1_PCS3 | SPI5_PCS1 | | | MPWM1_CH0 | | | Tri-State Input |
| 89 | PTA_13 | ADC1_S25 | ADC1_S25 | PTA_13 | eTMR1_CH7 | CAN1_TX | SPI3_PCS0 | | eTMR2_QD_PHA | SAI0_DATA0 | SPI1_PCS4 | eTMR3_CH3 | | | | | MPWM1_CH3 | | | Tri-State Input |
| 90 | PTA_12 | ADC1_S24 | ADC1_S24 | PTA_12 | eTMR1_CH6 | CAN1_RX | SPI3_SCK | | eTMR2_QD_PHB | SAI0_BCLK | ACMP1_OUT | SPI1_PCS5 | eTMR3_CH2 | | CLKOUT_STANDBY | SENT0_RX_IN0 | MPWM1_CH7 | | | Tri-State Input |
| 91 | PTA_11 | | | PTA_11 | eTMR1_CH5 | CAN1_TX | SPI3_SIN | ACMP0_ACTIVE | SPI1_PCS0 | TMU_OUT8 | | eTMR3_CH1 | SPI7_PCS0 | | | SENT0_RX_IN1 | MPWM1_CH8 | | &nbs | | Tri-State Input |
| 92 | PTA_10 | JTAG_TDO_SWD_SWO | | PTA_10 | eTMR1_CH4 | | SPI3_SOUT | | | TMU_OUT9 | | | | | | SENT0_RX_IN2 | | JTAG_TDO_SWD_SWO | | Tri-State Input |
| 93 | PTE_1 | | | PTE_1 | SPI0_SIN | | I2C1_SCL | SPI1_PCS0 | eTMR1_FLT1 | TMU_OUT10 | | SPI0_SCK | SPI7_SIN | LINFlexD7_TX | | SENT0_RX_IN3 | MPWM1_CH10 | | | Tri-State Input |
| 94 | PTE_0 | | | PTE_0 | SPI0_SCK | TCLK_IN1 | I2C1_SDA | SPI1_SOUT | eTMR1_FLT2 | TMU_OUT11 | | SPI0_SIN | SPI7_SOUT | LINFlexD7_RX | | | MPWM1_CH11 | | | Tri-State Input |
| 95 | PTC_5 | JTAG_TDI | | PTC_5 | eTMR2_CH0 | RTC_CLKOUT | SPI3_PCS1 | I2C3_SDA | eTMR2_QD_PHB | SAI0_MCLK | | | SPI7_SCK | | | | MPWM1_CH13 | JTAG_TDI | | Pull Down Input |
| 96 | PTC_4 | JTAG_TCK_SWD_CLK | ACMP0_IN2/ACMP1_IN3 | PTC_4 | eTMR1_CH0 | RTC_CLKOUT | | I2C3_SCL | eTMR1_QD_PHB | | | | | | | | | JTAG_TCK_SWD_CLK | | Pull Up Input |
| 97 | PTA_5 | RCU_RESET_b | | PTA_5 | CAN3_TX | TCLK_IN1 | | | | FMU_ERR_IN3 | | | | | | | | RCU_RESET_b | | Pull Up Input |
| 98 | PTA_4 | JTAG_TMS_SWD_IO | | PTA_4 | CAN3_RX | | ACMP0_OUT | | | FMU_ERR_IN2 | | SPI7_PCS1 | | | | | | JTAG_TMS_SWD_IO | | Pull Up Input |
| 99 | PTA_9 | ADC0_S31 | ADC0_S31 | PTA_9 | LINFlexD2_TX | SPI2_PCS0 | SPI1_SIN | eTMR3_FLT2 | eTMR1_FLT3 | eTMR4_FLT0 | | SPI3_PCS0 | SPI7_PCS2 | | FMU_ERR_IN2 | | MPWM1_CH14 | | | Tri-State Input |
| 100 | PTA_8 | ADC0_S26 | ADC0_S26 | PTA_8 | LINFlexD2_RX | SPI2_SOUT | SPI1_SCK | eTMR3_FLT3 | eTMR4_FLT1 | | eTMR4_CH4 | | | FMU_ERR_IN3 | | MPWM1_CH15 | | | | Tri-State Input |

## 附录：封装引脚数对照

| 封装 | 引脚数 | VDD/VSS引脚对 | OSC引脚 | 调试接口引脚 |
|------|--------|---------------|---------|-------------|
| 176LQFP | 176 | 8 | 4 | 4 |
| 144LQFP | 144 | 6 | 2 | 4 |
| 100LQFP | 100 | 5 | 2 | 4 |

## 版本信息

| Version | Author | Description |
|---------|--------|-------------|
| V1.0 | Auto-generated | 基于YTM32B1HA0x_PINMUX_V1.1生成，按引脚编号排序 |

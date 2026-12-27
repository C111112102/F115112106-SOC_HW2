# HW2.1 - Zynq7020 Interrupt Control

## 作業題目

延續 HW2 第三題，將內建 GPIO 改成自訂 IP，硬體端負責持續跑馬燈與 SW7 邊緣中斷偵測，軟體端透過中斷服務常式（ISR）切換跑馬燈方向並清除中斷訊號。
# 題目三(自訂IP) ANS

# Hardware Design

## Vivado Block Design

![Block](https://github.com/C111112102/F115112106-SOC_HW2/blob/main/Image/Block_MYIP.png)


## 1. 系統整體架構 (System Architecture Overview)

本專案移除 Xilinx 官方的 AXI GPIO IP（axi_gpio_0 與 axi_gpio_1），改採以 Verilog 完全自訂之 myip_v1_0 Custom IP，並與 Zynq-7020 PS（Processing System）進行 AXI4-Lite 匯流排連接與硬體中斷對接。在本架構中，軟硬體分工如下：

PL 端（Verilog RTL）：透過除頻計時器（100 MHz $\rightarrow$ 10 Hz）持續驅動 8 顆 LED 跑馬燈；並以兩級同步器偵測最後一顆開關 sws_8bits[7] 的狀態變化，當 SW7 撥動時拉高硬體中斷線 irq_out。

PS 端（SDK C 語言 ISR）：當 ARM CPU 收到 IRQ_F2P[0]（GIC SPI ID #61）中斷時進入 Custom_IP_ISR，讀取 SW7 狀態並寫入 slv_reg0[0]（Offset 0x00）切換跑馬燈正反向，最後寫入 slv_reg2（Offset 0x08）清除硬體中斷。

```text
【Zynq-7020 PS 端 (ARM CPU)】
       │
       ├── AXI4-Lite 匯流排 ───> 【myip_0 (Custom IP - PL 端)】
       │                            ├── slv_reg0 (0x00) <─────── 方向控制寫入 (0:正向左移, 1:反向右移)
       │                            │     └── 除頻跑馬燈邏輯 ──> leds_8bits[7:0] ──> [XDC] ──> 實體 8 顆 LED
       │                            ├── slv_reg1 (0x04) ───────> 同步後開關狀態 (sws_sync[7:0])
       │                            ├── slv_reg2 (0x08) <─────── 中斷手動清除邏輯 (寫入 0x01 清除)
       │                            └── slv_reg3 (0x0C) ───────> 中斷狀態旗標 (irq_reg)
       └── IRQ_F2P[0:0] <────────── irq_out (僅 sws_8bits[7] 變化時觸發)
```

## 2. 硬體架構與 RTL 設計 (Hardware RTL Design)
本 IP 採用 雙層階層化設計 (Hierarchical Design)：

頂層模組 (myip_v1_0.v)：作為 IP 的外包裝門面，負責宣告與外部開關、LED 及 PS 端 IRQ 腳位的連線，並將時脈參數與 AXI 匯流排訊號透傳給底層。

內層邏輯模組 (myip_v1_0_S00_AXI.v)：包含 AXI4-Lite 讀寫通道解碼、除頻跑馬燈移位暫存器 led_reg、兩級開關同步器，以及 SW7 邊緣觸發中斷與手動清除邏輯。

### RTL 暫存器與 I/O 位址規劃 (Register Map)

|    暫存器 / 腳位   | 位址偏移量 (Offset) |       讀/寫權限      |                       功能與邏輯說明                       |
| ----------------- | ------------------ | -------------------- | -------------------------------------------------------- |
| slv_reg0[0] / leds_8bits[7:0]  |          0x00       |        讀 / 寫 (R/W)     |        跑馬燈方向控制暫存器：由 CPU 寫入 0（正向左移）或 1（反向右移），實體 LED 由內部 led_reg 持續除頻驅動。        |
|  slv_reg1[7:0] / sws_8bits[7:0]  |   0x04  |        唯讀 (R)    |  讀取經兩級同步器後的 8 位元開關狀態；硬體僅監控 sws_8bits[7] 產生中斷。  |
|      slv_reg2    |         0x08       |       讀 / 寫 (R/W)    |   中斷清除暫存器：CPU 寫入 0x01 時產生 clear_irq_command 脈衝，將 irq_out 降回 0。  |
|      slv_reg3[0] / irq_out   |        0x0C      |      唯讀 (R)  |   中斷狀態暫存器：偵測到 sws_8bits[7] 狀態改變時拉高為 1 並送出中斷訊號。  |

### 頂層模組程式碼 (myip_v1_0.v)
```v
`timescale 1 ns / 1 ps

module myip_v1_0 #
(
    // Parameters of Axi Slave Bus Interface S00_AXI
    parameter integer C_S_AXI_CLK_FREQ_HZ  = 100000000,
    parameter integer LED_STEP_HZ          = 10,
    parameter integer C_S00_AXI_DATA_WIDTH = 32,
    parameter integer C_S00_AXI_ADDR_WIDTH = 4
)
(
    // Users to add ports here
    output wire [7:0] leds_8bits,  // 控制 8 顆 LED
    input  wire [7:0] sws_8bits,   // 讀取 8 位元指撥開關/按鈕
    output wire       irq_out,     // 送給 Zynq PS 的中斷訊號線
    // User ports ends

    // Ports of Axi Slave Bus Interface S00_AXI
    input wire  s00_axi_aclk,
    input wire  s00_axi_aresetn,
    input wire [C_S00_AXI_ADDR_WIDTH-1 : 0] s00_axi_awaddr,
    input wire [2 : 0] s00_axi_awprot,
    input wire  s00_axi_awvalid,
    output wire s00_axi_awready,
    input wire [C_S00_AXI_DATA_WIDTH-1 : 0] s00_axi_wdata,
    input wire [(C_S00_AXI_DATA_WIDTH/8)-1 : 0] s00_axi_wstrb,
    input wire  s00_axi_wvalid,
    output wire s00_axi_wready,
    output wire [1 : 0] s00_axi_bresp,
    output wire s00_axi_bvalid,
    input wire  s00_axi_bready,
    input wire [C_S00_AXI_ADDR_WIDTH-1 : 0] s00_axi_araddr,
    input wire [2 : 0] s00_axi_arprot,
    input wire  s00_axi_arvalid,
    output wire s00_axi_arready,
    output wire [C_S00_AXI_DATA_WIDTH-1 : 0] s00_axi_rdata,
    output wire [1 : 0] s00_axi_rresp,
    output wire s00_axi_rvalid,
    input wire  s00_axi_rready
);

    // Instantiation of Axi Bus Interface S00_AXI
    myip_v1_0_S00_AXI # (
        .C_S_AXI_CLK_FREQ_HZ(C_S_AXI_CLK_FREQ_HZ),
        .LED_STEP_HZ(LED_STEP_HZ),
        .C_S_AXI_DATA_WIDTH(C_S00_AXI_DATA_WIDTH),
        .C_S_AXI_ADDR_WIDTH(C_S00_AXI_ADDR_WIDTH)
    ) myip_v1_0_S00_AXI_inst (
        .sws_8bits(sws_8bits),
        .leds_8bits(leds_8bits),
        .irq_out(irq_out),
        .S_AXI_ACLK(s00_axi_aclk),
        .S_AXI_ARESETN(s00_axi_aresetn),
        .S_AXI_AWADDR(s00_axi_awaddr),
        .S_AXI_AWPROT(s00_axi_awprot),
        .S_AXI_AWVALID(s00_axi_awvalid),
        .S_AXI_AWREADY(s00_axi_awready),
        .S_AXI_WDATA(s00_axi_wdata),
        .S_AXI_WSTRB(s00_axi_wstrb),
        .S_AXI_WVALID(s00_axi_wvalid),
        .S_AXI_WREADY(s00_axi_wready),
        .S_AXI_BRESP(s00_axi_bresp),
        .S_AXI_BVALID(s00_axi_bvalid),
        .S_AXI_BREADY(s00_axi_bready),
        .S_AXI_ARADDR(s00_axi_araddr),
        .S_AXI_ARPROT(s00_axi_arprot),
        .S_AXI_ARVALID(s00_axi_arvalid),
        .S_AXI_ARREADY(s00_axi_arready),
        .S_AXI_RDATA(s00_axi_rdata),
        .S_AXI_RRESP(s00_axi_rresp),
        .S_AXI_RVALID(s00_axi_rvalid),
        .S_AXI_RREADY(s00_axi_rready)
    );

endmodule
```
### 內層邏輯模組程式碼 (myip_v1_0_S00_AXI.v)
```v
// ============================================================
// User logic: 持續跑馬燈 + 僅最後一顆開關發中斷 + 驅動控制方向
// ============================================================

// 1. 跑馬燈除頻節拍
localparam integer LED_DIV_COUNT =
    (LED_STEP_HZ > 0) ? (C_S_AXI_CLK_FREQ_HZ / LED_STEP_HZ) : 10000000;

reg [31:0] led_div_count;
wire       led_tick = (led_div_count == LED_DIV_COUNT - 1);

always @(posedge S_AXI_ACLK) begin
    if (!S_AXI_ARESETN)
        led_div_count <= 32'd0;
    else if (led_tick)
        led_div_count <= 32'd0;
    else
        led_div_count <= led_div_count + 1'b1;
end

// 2. 開關同步與最後一顆開關 sws_8bits[7] 邊緣暫存
reg [7:0] sws_meta;
reg [7:0] sws_sync;
reg       sws7_d1;

always @(posedge S_AXI_ACLK) begin
    if (!S_AXI_ARESETN) begin
        sws_meta <= 8'b0;
        sws_sync <= 8'b0;
        sws7_d1  <= 1'b0;
    end
    else begin
        sws_meta <= sws_8bits;
        sws_sync <= sws_meta;
        sws7_d1  <= sws_sync[7];
    end
end

always @(posedge S_AXI_ACLK) begin
    if (!S_AXI_ARESETN)
        slv_reg1 <= 32'b0;
    else
        slv_reg1 <= {24'b0, sws_sync};
end

// 3. 持續跑馬燈：完全依 slv_reg0[0] 決定方向（硬體不自行看開關改方向）
reg [7:0] led_reg;

always @(posedge S_AXI_ACLK) begin
    if (!S_AXI_ARESETN) begin
        led_reg <= 8'b0000_0001;
    end
    else if (led_tick) begin
        if (slv_reg0[0] == 1'b0)
            led_reg <= {led_reg[6:0], led_reg[7]}; // 正向 (左移)
        else
            led_reg <= {led_reg[0], led_reg[7:1]}; // 反向 (右移)
    end
end

assign leds_8bits = led_reg;

// 4. 中斷觸發與清除：僅在最後一顆開關 sws_sync[7] 變化時拉高 irq_out
reg irq_reg;

always @(posedge S_AXI_ACLK) begin
    if (!S_AXI_ARESETN) begin
        irq_reg  <= 1'b0;
        slv_reg3 <= 32'b0;
    end
    else begin
        if (sws_sync[7] != sws7_d1) begin
            irq_reg  <= 1'b1;
            slv_reg3 <= 32'h0000_0001;
        end
        else if (clear_irq_command) begin
            irq_reg  <= 1'b0;
            slv_reg3 <= 32'h0000_0000;
        end
        else begin
            slv_reg3 <= {31'b0, irq_reg};
        end
    end
end

assign irq_out = irq_reg;

endmodule
```
## 3. Pin Constraints - XDC
```v
# =====================================================================
# 1. 8-bits LED 輸出腳位設定 (LVCMOS33 3.3V 電壓標準)
# =====================================================================
set_property IOSTANDARD LVCMOS33 [get_ports {leds_8bits[*]}]

set_property PACKAGE_PIN T22 [get_ports {leds_8bits[0]}]
set_property PACKAGE_PIN T21 [get_ports {leds_8bits[1]}]
set_property PACKAGE_PIN U22 [get_ports {leds_8bits[2]}]
set_property PACKAGE_PIN U21 [get_ports {leds_8bits[3]}]
set_property PACKAGE_PIN V22 [get_ports {leds_8bits[4]}]
set_property PACKAGE_PIN W22 [get_ports {leds_8bits[5]}]
set_property PACKAGE_PIN U19 [get_ports {leds_8bits[6]}]
set_property PACKAGE_PIN U14 [get_ports {leds_8bits[7]}]

# =====================================================================
# 2. 8-bits 按鈕/開關 輸入腳位設定 (LVCMOS33 3.3V 電壓標準)
# =====================================================================
set_property IOSTANDARD LVCMOS33 [get_ports {sws_8bits[*]}]

set_property PACKAGE_PIN F22 [get_ports {sws_8bits[0]}]
set_property PACKAGE_PIN G22 [get_ports {sws_8bits[1]}]
set_property PACKAGE_PIN H22 [get_ports {sws_8bits[2]}]
set_property PACKAGE_PIN F21 [get_ports {sws_8bits[3]}]
set_property PACKAGE_PIN H19 [get_ports {sws_8bits[4]}]
set_property PACKAGE_PIN H18 [get_ports {sws_8bits[5]}]
set_property PACKAGE_PIN H17 [get_ports {sws_8bits[6]}]
set_property PACKAGE_PIN M15 [get_ports {sws_8bits[7]}]
```
## 4. UG585 手冊對照與 GIC 中斷架構
對照 Xilinx UG585 (Zynq-7000 TRM) 手冊內容：
```text
1. PL-to-PS 中斷 Port：IRQ_F2P[0:0]

2. GIC SPI Interrupt ID：SPI ID #61 (對應硬體 IRQ 通道)

3. GIC 控制器 Base Address：
       Distributor Base Address: 0xF8F0_1000
       CPU Interface Base Address: 0xF8F0_0100
```
## 5. 軟體驅動設計 (Vitis / SDK C Driver)
### C 語言端捨棄官方 xgpio.h 庫，改採底層 xil_io.h 進行暫存器存取與手動中斷清除：
```c
#include <stdio.h>
#include "xparameters.h"
#include "xil_io.h"
#include "xscugic.h"
#include "xil_exception.h"
#include "xil_types.h"
#include "xstatus.h"

// ============================================================
// 1. 自訂 IP 基底位址與中斷 ID
// ============================================================
#define MY_IP_BASEADDR          XPAR_MYIP_0_S00_AXI_BASEADDR
#define INTC_DEVICE_ID          XPAR_SCUGIC_SINGLE_DEVICE_ID

// PL IRQ 接到 IRQ_F2P[0]，Zynq-7000 對應 SPI ID #61
#define INTC_CUSTOM_IP_IRPT_ID  61

// ============================================================
// 2. AXI4-Lite 暫存器位址
// ============================================================
#define REG_DIR_OFFSET          0x00  // slv_reg0: 方向控制 (0 = 正向左移, 1 = 反向右移)
#define REG_SW_OFFSET           0x04  // slv_reg1: 開關狀態 (唯讀)
#define REG_CLR_INTR_OFFSET     0x08  // slv_reg2: 寫入 0x01 清除中斷
#define REG_INTR_STATUS_OFFSET  0x0C  // slv_reg3: 中斷狀態 (唯讀)

// ============================================================
// 3. 全域變數
// ============================================================
XScuGic IntcInstance;

// ============================================================
// 4. 自訂 IP 中斷服務常式 (ISR)
// ============================================================
void Custom_IP_ISR(void *CallbackRef)
{
    u32 sw_status;
    u32 intr_status;
    u32 dir_val;

    // 讀取目前開關狀態與中斷狀態
    sw_status   = Xil_In32(MY_IP_BASEADDR + REG_SW_OFFSET);
    intr_status = Xil_In32(MY_IP_BASEADDR + REG_INTR_STATUS_OFFSET);

    // 依 SW7 (bit 7) 決定方向並寫入 slv_reg0 (0x00)
    dir_val = (sw_status & 0x80) ? 1U : 0U;
    Xil_Out32(MY_IP_BASEADDR + REG_DIR_OFFSET, dir_val);

    xil_printf("\r\n========== Interrupt ==========\r\n");
    xil_printf("Switch Status : 0x%02X\r\n", (unsigned int)(sw_status & 0xFF));
    xil_printf("Interrupt     : 0x%08X\r\n", (unsigned int)intr_status);

    if (dir_val)
    {
        xil_printf("SW7 = HIGH : Reverse Direction (Write 0x01 to 0x00)\r\n");
    }
    else
    {
        xil_printf("SW7 = LOW  : Forward Direction (Write 0x00 to 0x00)\r\n");
    }

    // 清除 PL 端中斷：寫入 slv_reg2 (0x08) = 0x01
    Xil_Out32(MY_IP_BASEADDR + REG_CLR_INTR_OFFSET, 0x01);
    xil_printf("Interrupt Cleared!\r\n");
}

// ============================================================
// 5. GIC 初始化與中斷註冊
// ============================================================
int IntcInitFunction(u16 DeviceId)
{
    XScuGic_Config *IntcConfig;
    int status;

    IntcConfig = XScuGic_LookupConfig(DeviceId);
    if (IntcConfig == NULL)
    {
        return XST_FAILURE;
    }

    status = XScuGic_CfgInitialize(
        &IntcInstance,
        IntcConfig,
        IntcConfig->CpuBaseAddress
    );
    if (status != XST_SUCCESS)
    {
        return XST_FAILURE;
    }

    Xil_ExceptionInit();

    Xil_ExceptionRegisterHandler(
        XIL_EXCEPTION_ID_INT,
        (Xil_ExceptionHandler)XScuGic_InterruptHandler,
        &IntcInstance
    );

    // 設定 PL 中斷為上升沿觸發 (0x03)
    XScuGic_SetPriorityTriggerType(
        &IntcInstance,
        INTC_CUSTOM_IP_IRPT_ID,
        0xA0,
        0x03
    );

    status = XScuGic_Connect(
        &IntcInstance,
        INTC_CUSTOM_IP_IRPT_ID,
        (Xil_ExceptionHandler)Custom_IP_ISR,
        NULL
    );
    if (status != XST_SUCCESS)
    {
        return XST_FAILURE;
    }

    // 啟用前先清除殘留中斷，並依目前 SW7 狀態初始化跑馬燈方向
    u32 init_sw  = Xil_In32(MY_IP_BASEADDR + REG_SW_OFFSET);
    u32 init_dir = (init_sw & 0x80) ? 1U : 0U;
    Xil_Out32(MY_IP_BASEADDR + REG_DIR_OFFSET, init_dir);
    Xil_Out32(MY_IP_BASEADDR + REG_CLR_INTR_OFFSET, 0x01);

    XScuGic_Enable(&IntcInstance, INTC_CUSTOM_IP_IRPT_ID);
    Xil_ExceptionEnable();

    return XST_SUCCESS;
}

// ============================================================
// 6. Main
// ============================================================
int main(void)
{
    int status;

    xil_printf("\r\n");
    xil_printf("====================================\r\n");
    xil_printf(" Zynq-7020 LED Running Light System\r\n");
    xil_printf("====================================\r\n");

    status = IntcInitFunction(INTC_DEVICE_ID);
    if (status != XST_SUCCESS)
    {
        xil_printf("GIC Initialization Failed!\r\n");
        return XST_FAILURE;
    }

    xil_printf("Interrupt System Initialized!\r\n");
    xil_printf("LED Running Light Started!\r\n");
    xil_printf("SW7 LOW  : Forward Direction\r\n");
    xil_printf("SW7 HIGH : Reverse Direction\r\n");
    xil_printf("Waiting for SW7 Interrupt...\r\n");

    while (1)
    {
        // 跑馬燈持續由 PL 硬體除頻移位，方向由 PS 端 ISR 寫入 0x00 控制
    }

    return XST_SUCCESS;
}
```

## 6. 實驗結果驗證
1. Vivado Block Design 畫面：myip_0 成功取代 GPIO IP，且 irq_out 連接至 Zynq PS 的 IRQ_F2P[0:0]。

2. 跑馬燈功能：
```text
當 SW7 = 0 時，ISR 寫入 0x00 至 slv_reg0，8 顆 LED 呈現正向（向左）迴圈跑馬燈。

當 SW7 = 1 時，ISR 寫入 0x01 至 slv_reg0，8 顆 LED 切換為反向（向右）迴圈跑馬燈。
```
3. 中斷功能：撥動 SW0～SW6 不會觸發中斷；僅撥動最後一顆開關 SW7 時，Vitis / SDK Terminal 正確印出中斷訊息、更新方向暫存器並透過 slv_reg2 完成中斷清除。

# 實驗結果影片

[Practical Video](https://github.com/C111112102/F115112106-SOC_HW2/blob/main/Vedio/Practical%20Video%20MYIP.mp4)

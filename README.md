# NEW8110 — Project Recovery Action Plan
## Situation: No Official Flash Tool or Firmware Available

---

## What We Know Now (Research Summary)

| Fact | Source |
|---|---|
| NEW8110 = ARM9 32-bit, Linux-based SEOS OS | FCC filing, made-in-china.com |
| NEW8110 and NEW8210 share **identical platform & OS** | Scribd development manual, community reports |
| The **NEW8210 Download Tool works on the NEW8110** | Multiple developer sources confirm this |
| A community (`aplisgroup`) has built open Python replacements for the packaging/signing tools | [GitHub: aplisgroup/newpos-8210-toolchain](https://github.com/aplisgroup/newpos-8210-toolchain) |
| The default GCC cross-compiler provided with the SDK is **4.3.4** (ARM, Linux host or Windows) | aplisgroup README |
| The Download Tool is available at **bk-pay.com** (NEW8210 section) | Multiple sources |
| The Download Tool also works over **TCP/IP**, not just serial | Scribd dev manual |
| There is a **Developer Mode** (SSH access) that can be unlocked via USB-OTG patch | Community documentation |

---

## Path 1 — Get the NEW8210 Download Tool (Highest Priority 🔴)

The NEW8110 and NEW8210 run the **same OS/platform**. The NEW8210's Download Tool is confirmed to work on the NEW8110.

### Step 1A: Download from bk-pay.com
Navigate to: **https://www.bk-pay.com/h-col-132.html**

Download these files:
- `NEW8210 Download Tool.zip` (1.57MB) — the actual Windows flashing tool
- `NEW8210 Download Tool User Manual.rar` (204KB) — exact protocol instructions
- `NEW8210 APPLICATION DEVELOPMENT MANUAL.rar` — full dev guide with signing instructions
- `sdk-new8210-1.3.7.rar` — the companion SDK (similar to yours but for 8210)

> [!NOTE]
> If bk-pay.com is gated (403), try the browser directly — it may require a live browser session.
> Alternative: Search Google for `NEW8210 Download Tool.zip` — it appears on multiple hosting sites.

### Step 1B: What the Download Tool Does

Based on the dev manual, the NEW8210/8110 Download Tool:
- Runs on **Windows** (XP/7/10)
- Connects via **COM port (serial)** at typically 115200 or 921600 baud
- Also supports **TCP/IP connection** (if device has network)
- Handles the proprietary bootloader handshake automatically (explains the `b` bytes)
- Transfers: applications (`.bin`), fonts, desktop configs, parameter files
- The `b` (0x62) byte IS the NEW POS bootloader sync — the Download Tool responds with the proper multi-byte challenge

### Step 1C: How to Use the Download Tool

```
1. Put device in KERNEL/BOOT download mode (your existing method)
2. Open DownloadTool.exe on Windows
3. Select COM port and baud rate (try 115200 first, then 921600)
4. Load your .bin application file
5. Click "Download" — tool handles the 'b' sync handshake automatically
6. Device reboots and runs your app
```

---

## Path 2 — Contact aplisgroup (Community Experts 🟡)

The company `aplisgroup` has already solved all the toolchain problems for this exact platform:
- Custom GCC 4.7.3 cross-compiler (vs default 4.3.4)
- Python script to replace the manual DownloadTool packaging
- Python script for application signing (bypasses the IC card requirement)
- CI/CD pipeline for automated builds

**Contact them directly:**
📧 **aplisgroup@gmail.com**

Tell them:
> "I'm developing on a NEW8110 (same platform as NEW8210). I have the SDK8110 (libseos, libemv, etc.). I need help with: 1) the Download Tool compatible with NEW8110, 2) your Python packaging script, 3) your signing script. Happy to discuss."

They explicitly say *"we would be happy to share our experience and help you out with setting up your project."*

---

## Path 3 — Developer Mode via USB-OTG (SSH Access 🟡)

If you can get the device to boot normally (i.e., the OS is intact), you can unlock **Developer Mode** which gives you full SSH access to transfer files directly — bypassing the Download Tool entirely.

### Requirements
- USB-OTG cable (standard micro USB OTG)
- FAT32-formatted USB flash drive
- A "developer mode patch" file (a special `.img` or update package)

### Process
```
1. Format USB drive as FAT32
2. Place the developer mode patch file in the root
3. Connect via USB-OTG to the POS terminal
4. On the terminal: Menu → Downloading → Offline Update
5. Select the patch file and confirm
6. Terminal reboots in developer mode with SSH enabled
7. Connect via SSH (via Ethernet/WiFi): ssh root@<device-ip>
8. Use SCP/SFTP to transfer your compiled .bin directly
```

**Where to get the developer mode patch:**
- Ask on: [mstcompany.net](https://mstcompany.net) — they document this procedure
- Ask aplisgroup — they have it
- Ask NEW POS Technology resellers (not the manufacturer directly — distributors)

---

## Path 4 — Contact Regional Distributors (Not Manufacturer 🟡)

NEW POS Technology's head office doesn't maintain these old tools. But **regional distributors** who service these devices in the field DO have them — it's how they flash replacement devices.

**Search for:**
- NEW POS Technology distributors in your country
- Payment terminal service centers that work on POS hardware
- eBay/AliExpress sellers of NEW8110/8210 — often know the flash procedures

**Email template:**
> "Hello, I'm a developer working on a NEW8110 terminal. I have official SDK access. I need: (1) the DownloadTool software, (2) a base firmware image. I'm building a custom ticket printing application. Can you help?"

---

## Path 5 — Build and Test the Application Now (Don't Wait 🟢)

While you hunt for the flash tool, you can **build your actual application** right now. When you get the tool, you'll have the binary ready.

### Toolchain Setup (Linux)

```bash
# Install ARM cross-compiler (matches the SDK libraries)
sudo apt-get install gcc-arm-linux-gnueabi binutils-arm-linux-gnueabi

# Verify version
arm-linux-gnueabi-gcc --version
# Should show GCC 4.x (ARM)

# Navigate to your SDK
cd /home/emith/Dev/Hardware/Firmware/NewPosFirmware
```

### Project Structure to Create

```
MyTicketApp/
├── Makefile
├── src/
│   ├── main.c          ← AppMain() entry point
│   ├── ticket.c        ← Thermal printer logic
│   ├── cloud.c         ← TCP/HTTP cloud connection
│   └── config.c        ← Parameter storage (paraRead/Write)
└── sdk -> ../SDK8110_extracted   ← symlink or copy
```

### Makefile (Ready to Use)

```makefile
CC      = arm-linux-gnueabi-gcc
STRIP   = arm-linux-gnueabi-strip

SDK_DIR = ../SDK8110_extracted

CFLAGS  = -Wall -Os -march=armv5te -mfloat-abi=soft \
           -I$(SDK_DIR)/inc \
           -I$(SDK_DIR)/inc/openssl \
           -I$(SDK_DIR)/inc/http \
           -ffunction-sections -fdata-sections

LDFLAGS = -L$(SDK_DIR)/lib \
           -Wl,--start-group \
           -lseos -lhttp -lssl -lcrypto -lftp2 -lzint -lpdf417 -lTMS -lalloc \
           -Wl,--end-group \
           -lm -lpthread \
           -Wl,--gc-sections

TARGET  = ticket_app.bin
SRCS    = src/main.c src/ticket.c src/cloud.c src/config.c

all: $(TARGET)

$(TARGET): $(SRCS)
	$(CC) $(CFLAGS) -o $@ $^ $(LDFLAGS)
	$(STRIP) $@
	@echo "Built: $@ ($(shell stat -c%s $@) bytes)"

clean:
	rm -f $(TARGET)
```

### Skeleton Application

```c
/* src/main.c - NEW8110 Ticket Printer Application */
#include "posapi.h"
#include "basefunc.h"

/* Forward declarations */
void ticket_print(const char *order, const char *item, int qty, int price);
int  cloud_connect(const char *host, int port);
void config_load(void);

int AppMain(void)    /* Entry point — NOT standard main() */
{
    UINT8 sn[32]  = {0};
    UINT8 ver[32] = {0};

    /* --- System Init --- */
    sysReadSN(sn);
    sysReadVer(ver);
    lcdPrintf((UINT8 *)"Ticket Printer v1.0\nSN: %s\n", sn);
    sysBeep();

    /* --- Load persistent config --- */
    config_load();

    /* --- Test print --- */
    ticket_print("ORD-001", "Entry Ticket", 1, 500);

    /* --- Cloud connection loop --- */
    // int sock = cloud_connect("api.yourserver.com", 443);
    // while (1) {
    //     // poll for new tickets, print them
    //     sysDelayMs(5000);
    // }

    sysExit(0);
    return 0;
}
```

```c
/* src/ticket.c - Thermal Printer Module */
#include "posapi.h"

void ticket_print(const char *order, const char *item, int qty, int price)
{
    INT32 ret = prnInit();
    if (ret != OK) {
        lcdPrintf((UINT8 *)"Printer Error: %d\n", ret);
        return;
    }

    /* Check paper */
    if (prnStatus() != OK) {
        lcdPrintf((UINT8 *)"No Paper!\n");
        return;
    }

    /* Header — double size */
    prnSetFont((INT8 *)"ASCII", (INT8 *)"STANDARD", 0, 24, 0);
    prnSetFontZoom(2, 2);
    prnPrintf((UINT8 *)"  TICKET\n");

    /* Divider */
    prnSetFontZoom(1, 1);
    prnPrintf((UINT8 *)"--------------------------------\n");

    /* Body */
    prnSetFont((INT8 *)"ASCII", (INT8 *)"STANDARD", 0, 16, 0);
    prnPrintf((UINT8 *)"Order  : %s\n", order);
    prnPrintf((UINT8 *)"Item   : %s\n", item);
    prnPrintf((UINT8 *)"Qty    : %d\n", qty);
    prnPrintf((UINT8 *)"Price  : %d\n", price);
    prnPrintf((UINT8 *)"--------------------------------\n");

    /* Footer */
    prnPrintf((UINT8 *)"    Thank You!\n");
    prnStep(5);     /* Feed 5 lines to clear cutter */

    /* Fire the print head */
    ret = prnStart();
    if (ret != OK) {
        lcdPrintf((UINT8 *)"Print Failed: %d\n", ret);
    }
}
```

```c
/* src/cloud.c - TCP Cloud Connection Module */
#include "posapi.h"
#include <netinet/in.h>

int cloud_connect(const char *host, int port)
{
    INT32 ret;

    /* 1. Init cellular modem */
    lcdPrintf((UINT8 *)"Connecting...\n");
    ret = WnetInit(30000);   /* 30s timeout */
    if (ret != OK) {
        lcdPrintf((UINT8 *)"Modem init failed: %d\n", ret);
        return -1;
    }

    /* 2. Check SIM */
    ret = WnetCheckSim();
    if (ret != OK) {
        lcdPrintf((UINT8 *)"No SIM!\n");
        return -1;
    }

    /* 3. Signal check */
    INT32 signal = 0;
    WnetSignal(&signal);
    lcdPrintf((UINT8 *)"Signal: %d/31\n", signal);

    /* 4. Open TCP socket */
    int sock = NetSocket(AF_INET, SOCK_STREAM, 0);
    if (sock < 0) {
        lcdPrintf((UINT8 *)"Socket failed\n");
        return -1;
    }

    /* 5. Connect by hostname (DNS auto-resolved) */
    ret = NetConnectURL(sock, host, (in_port_t)port);
    if (ret != 0) {
        lcdPrintf((UINT8 *)"Connect failed: %d\n", ret);
        NetClose(sock);
        return -1;
    }

    lcdPrintf((UINT8 *)"Connected!\n");
    return sock;  /* Use NetSend/NetRecv on this fd */
}
```

```c
/* src/config.c - Persistent Key/Value Config */
#include "posapi.h"
#include <string.h>

#define DEFAULT_SERVER  "api.yourserver.com"
#define DEFAULT_PORT    "443"

static char g_server[128] = {0};
static char g_port[8]     = {0};

void config_load(void)
{
    UINT8 val[128] = {0};

    if (paraReadData((UINT8 *)"SERVER_HOST", val) == OK) {
        memcpy(g_server, val, sizeof(g_server) - 1);
    } else {
        /* First run — write defaults */
        paraWriteData((UINT8 *)"SERVER_HOST", (UINT8 *)DEFAULT_SERVER);
        memcpy(g_server, DEFAULT_SERVER, strlen(DEFAULT_SERVER));
    }

    memset(val, 0, sizeof(val));
    if (paraReadData((UINT8 *)"SERVER_PORT", val) == OK) {
        memcpy(g_port, val, sizeof(g_port) - 1);
    } else {
        paraWriteData((UINT8 *)"SERVER_PORT", (UINT8 *)DEFAULT_PORT);
        memcpy(g_port, DEFAULT_PORT, strlen(DEFAULT_PORT));
    }
}

const char *config_get_server(void) { return g_server; }
int         config_get_port(void)   { return atoi(g_port); }
```

---

## Summary — Your Priority Order

```
🔴 TODAY:
  1. Go to bk-pay.com/h-col-132.html and download the NEW8210 Download Tool
  2. Email aplisgroup@gmail.com — they can help directly

🟡 PARALLEL:
  3. Set up ARM cross-compiler and build your app with the Makefile above
  4. Contact regional NEW POS distributors for the download tool

🟢 ONCE YOU HAVE THE TOOL:
  5. Put device in KERNEL mode → open DownloadTool.exe → load .bin → flash
  6. Test ticket printing with the skeleton code above
  7. Add cloud connectivity (WnetInit → NetConnectURL → NetSend/Recv)
```

---

## Technical Notes on the `b` Bootloader Bytes

- `0x62` ('b') is the NEW POS SEOS bootloader **sync pulse**
- The Download Tool responds with a proprietary multi-byte challenge packet
- **You cannot replicate this manually** in PuTTY — the tool handles it automatically
- Baud rate for download: **115200** (initial handshake), may auto-negotiate to **921600** for bulk transfer
- Both serial (COM port) and TCP/IP modes are supported by the Download Tool

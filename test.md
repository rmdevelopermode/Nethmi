# NEW8110 SDK — Complete Technical Analysis
## Based on `SDK8110.zip` (Legally Provided by NEW POS Technology)

---

## 1. What's in the ZIP — Package Structure

The ZIP extracts to a clean, minimal **static library SDK** (no flashing tools, no `.pac` files, no `.exe`). This is an **application development SDK**, not a firmware flashing toolkit.

```
SDK8110_extracted/
├── inc/                          ← C header files (API contracts)
│   ├── posapi.h                  ← MASTER API — ~2000 lines, all hardware APIs
│   ├── basefunc.h                ← POSIX compatibility shims (printf, fopen, malloc…)
│   ├── tmslib.h                  ← TMS OTA update library
│   ├── DbgPrint.h                ← Debug printf macros
│   ├── Epp.h                     ← Encrypted PIN Pad (EPP) external device
│   ├── emvapi.h                  ← EMV chip card payment API
│   ├── font.h                    ← Font rendering
│   ├── barcode.h                 ← 1D/2D barcode scanning
│   ├── zint.h                    ← Barcode generation (Zint library)
│   ├── pdf417.h                  ← PDF417 barcode
│   ├── ftp.h / ftp2.h            ← FTP client APIs
│   ├── modem.h / modem_iface.h   ← PSTN/analog modem APIs
│   ├── list.h                    ← Linked list utilities
│   ├── alloc.h                   ← Memory allocator
│   ├── profile.h                 ← Configuration profile (INI-style) storage
│   ├── posixlib.h                ← Extended POSIX lib shims
│   ├── LibArabic.h               ← Arabic text rendering
│   ├── desfire.h                 ← DESFire NFC card API
│   ├── pn512_drv.h               ← PN512 NFC reader driver
│   ├── emv_pboc_ec.h             ← China PBOC/EC payment
│   ├── qpbocapi.h                ← Quick PBOC payment
│   ├── visa.h                    ← VISA payment API
│   ├── tmslib.h                  ← TMS remote download
│   ├── http/                     ← HTTP client library headers
│   │   ├── libhttp.h
│   │   ├── HttpRequest.h
│   │   ├── HttpResponse.h
│   │   ├── HttpPacket.h
│   │   └── HttpAttribute.h
│   └── openssl/                  ← Full OpenSSL 0.9.x headers (TLS support)
│       └── (71 headers: ssl.h, rsa.h, aes.h, sha.h, x509.h, etc.)
│
└── lib/                          ← Pre-compiled ARM static libraries (.a)
    ├── libseos.a      (781 KB)   ← CORE OS/HAL — links posapi.h symbols
    ├── libcrypto.a   (1.6 MB)   ← OpenSSL libcrypto
    ├── libssl.a       (327 KB)   ← OpenSSL libssl (TLS 1.x)
    ├── libemv.a       (233 KB)   ← EMV kernel (Release)
    ├── libemv.a.0.0.4.Release    ← EMV v0.0.4 release
    ├── libemv.a.0.0.4.Debug      ← EMV v0.0.4 debug (2 MB, with symbols)
    ├── libemv.a.Release          ← Alternate release build
    ├── libEppLib.a    (210 KB)   ← EPP external PIN pad
    ├── libTMS.a       (102 KB)   ← TMS remote update library
    ├── libdesfire.a    (94 KB)   ← DESFire NFC
    ├── libzint.a      (516 KB)   ← Barcode generation
    ├── libpdf417.a     (28 KB)   ← PDF417 barcode
    ├── libftp.a        (22 KB)   ← FTP client v1
    ├── libftp2.a       (23 KB)   ← FTP client v2
    ├── libhttp.a       (35 KB)   ← HTTP client
    ├── libssl.a        (327 KB)  ← TLS
    ├── liballoc.a       (8 KB)   ← Custom allocator
    └── libArabic.a     (12 KB)  ← Arabic rendering
```

> [!IMPORTANT]
> **There are NO flashing tools, `.exe` files, `.pac` firmware images, or boot protocol scripts in this ZIP.**
> This SDK is **purely for application development** — writing apps that run *on top of* the NEW8110's OS.
> Flashing tools (e.g., `NPT_DownloadTool` or similar) are a **separate package** you need to request from NEW POS Technology.

---

## 2. Platform Architecture — What You're Building On

The NEW8110 runs a **proprietary real-time OS** (based on Linux internals) with a custom HAL called **"SEOS"** (Systems Embedded OS). Your application is a compiled ARM binary that links against `libseos.a`.

```
┌─────────────────────────────────────┐
│      Your Application (.bin/.elf)    │
├─────────────────────────────────────┤
│   SDK Libraries (libseos, libemv…)  │  ← What you link against
├─────────────────────────────────────┤
│   SEOS (NEW POS proprietary RTOS)   │  ← Lives on device, NOT in SDK
├─────────────────────────────────────┤
│   Hardware (ARM SoC, printer, etc.) │
└─────────────────────────────────────┘
```

**Key constants from `posapi.h`:**
```c
#define YES   0x01
#define NO    0x00
#define OK    0x00
#define ERROR 0x01
#define ON    0x01
#define OFF   0x00
```

---

## 3. API Reference — All Available Hardware Modules

### 3.1 System Functions (`posapi.h` — `sys*`)

```c
// Device identity
void   sysReadSN(UINT8 *SerialNo);            // Read device serial number
void   sysReadVer(UINT8 *VerInfo);            // Read firmware version string
int32_t sysGetCPU_UniqueSN(UINT8 *pbyUniqueSnOut); // CPU unique ID
INT32  sysReadConfig(UINT8 *ConfigInfo);      // Read system config

// Time management
INT32  sysSetTime(UINT8 *TimeStr);            // Set RTC (format: "YYMMDDhhmmss")
void   sysGetTime(UINT8 *TimeStr);            // Get RTC
UINT32 sysGetTimerCount(void);                // Millisecond counter
void   sysDelayMs(UINT32 CountMs);            // Blocking delay
void   sysTimerSet(UINT32 TimerNo, UINT32 CountMs); // Set countdown timer
UINT32 sysTimerCheck(UINT32 TimerNo);         // Check if timer expired

// Power management
void   sysPowerOff(void);
void   sysReset(void);
INT32  sysGetPowerStatus(void);               // Returns charge state
INT32  sysGetVolt(void);                      // Battery voltage (mV)
UINT32 sysPowerSave(UINT32 Event, UINT32 TimeOutMs); // Sleep until event

// Buzzer
void   sysBeep(void);                         // Default beep
void   sysBeef(UINT32 Freq, UINT32 BeepTime); // Custom frequency/duration

// Misc
INT32  sysCheckFirstRun(void);                // Returns YES on first boot
void   sysExit(int iExitCode);               // Exit application
void   sysSetExportPower(int iMode);          // ON/OFF external power port
int    sysGetSpVer(void);                     // Get SP version

// Events (for sysPowerSave wakeup mask)
#define EVENT_TIMEOUT     0x01
#define EVENT_KEYPRESS    0x02
#define EVENT_MAGSWIPED   0x04
#define EVENT_ICCIN       0x08
#define EVENT_PORTRECV    0x10
#define EVENT_WNETRECV    0x20
```

---

### 3.2 LCD Display (`posapi.h` — `lcd*`)

```c
void lcdPrintf(UINT8 *FmtBuf, ...);          // Printf-style to LCD
void lcdPrintfExt(UINT8 *FmtBuf, ...);       // Extended printf to LCD

// Icon display constants
#define ICON_ETH    10    // Ethernet icon
#define OPENICON     1    // Show icon
// (printer, ICC, lock, battery, ext power, up/down arrows, ethernet, mail)
```

---

### 3.3 Thermal Printer (`posapi.h` — `prn*` / `Prn*`)

This is the most critical module for your ticket printing project.

```c
// Initialization
INT32  prnInit(void);                         // MUST call first

// Font configuration
INT32  prnSetFont(INT8 *pFontName,            // e.g., "ASCII"
                  INT8 *pFontCharacter,        // charset
                  INT32 Style,                 // NORMAL/BOLD/ITALIC
                  INT32 Size,                  // point size
                  INT32 FontPriority);
void   prnSetFontZoom(INT32 WidthZoom, INT32 HeightZoom);  // 1=normal, 2=double
void   prnSetSpace(INT32 Width, INT32 Height);              // Character spacing
void   prnLeftIndent(INT32 Indent);                         // Left margin (dots)
void   prnSetGray(INT32 Level);                             // Print darkness

// Content functions
INT32  prnPrintf(UINT8 *FmtBuf, ...);         // Print formatted text
INT32  prnWprintf(wchar_t *FmtBuf, ...);      // Wide char (Unicode) text
INT32  prnLogo(INT32 Rotate, UINT8 *pBitMapBuf); // Print bitmap/logo

// Advanced drawing
int    PrnDrawDot(UINT32 X, UINT32 Y, UINT32 Color);
int    PrnDrawLine(UINT32 X1, UINT32 Y1, UINT32 X2, UINT32 Y2, UINT32 Color);

// Execution
INT32  prnStart(void);                        // EXECUTE print job — feeds paper
INT32  prnStatus(void);                       // Check: 0=OK, non-zero=error
INT32  prnGetCurLine(void);                   // Current dot line position
void   prnStep(INT32 Line);                   // Advance paper N lines
INT32  prnTemperature(void);                  // Thermal head temperature

// Black mark (pre-cut ticket paper)
void   prnEnBlackMark(int32_t Mode, int32_t BlackMarkHeight);
int32_t prnBlackMarkStep(int32_t MaxStep, int32_t BlackMarkNum);

// Save/restore print buffer (for multi-copy receipts)
int    PrnStore(int *piCurDotLine, int *piCurPrnLine,
                UINT8 *pbyBuffOut, int iBuffSize);
int    PrnRestore(int iCurDotLine, int iCurPrnLine,
                  const UINT8 *pbyBuffIn, int iBuffSize);

// String width measurement
I32    prnGetStringWidth(U08 *FmtBuf, ...);
```

**Minimal ticket print example:**
```c
#include "posapi.h"

void print_ticket(const char *order_id, const char *item, int amount) {
    prnInit();
    prnSetFont("ASCII", "STANDARD", 0, 24, 0);
    prnSetFontZoom(2, 2);                     // Double size header
    prnPrintf((UINT8 *)"  MY TICKET\n");
    prnSetFontZoom(1, 1);
    prnPrintf((UINT8 *)"Order: %s\n", order_id);
    prnPrintf((UINT8 *)"Item:  %s\n", item);
    prnPrintf((UINT8 *)"Total: %d\n", amount);
    prnStep(3);                               // Feed 3 lines
    prnStart();                               // Fire the print head
}
```

---

### 3.4 Serial Port / RS232 (`posapi.h` — `port*`)

```c
// Port identifiers
#define PORT_COM1    0x00    // External RS232 (debug/peripheral)
#define PORT_MODEM   0x01    // Internal modem
#define PORT_WNET    0x02    // Wireless network module
#define PORT_PINPAD  0x03    // External PIN pad
#define PORT_GPS     0x04    // GPS module

// Return codes
#define PORT_RET_OK         0x00
#define PORT_RET_NOTEMPTY   0x01   // Buffer not empty
#define PORT_RET_PORTERR    0x02   // Invalid port number
#define PORT_RET_NOTOPEN    0x03   // Port not opened
#define PORT_RET_BUSY       0x05   // In use
#define PORT_RET_TIMEOUT    0xFF   // Receive timeout

// API
INT32  portOpen(INT32 PortNum, UINT8 *PortPara);
// PortPara format: "115200,8,n,1" (baud,data,parity,stop)

INT32  portClose(INT32 PortNum);
INT32  portSends(INT32 PortNum, UINT8 *SendBuf, UINT32 SendLen);
INT32  portRecv(INT32 PortNum, UINT8 *RecvBuf, UINT32 TimeOutMs);
```

**Usage example:**
```c
portOpen(PORT_COM1, (UINT8 *)"115200,8,n,1");
portSends(PORT_COM1, (UINT8 *)"Hello Host\n", 11);
UINT8 buf[256];
INT32 ret = portRecv(PORT_COM1, buf, 3000);  // 3 second timeout
portClose(PORT_COM1);
```

---

### 3.5 Wireless Networking / GSM-LTE (`posapi.h` — `Wnet*`)

```c
int32_t WnetInit(int32_t TimeoutMs);          // Initialize wireless module
int32_t WnetGetInfo(int32_t *NetType,         // Get network type (2G/3G/4G)
                    int32_t *ModType,
                    uint8_t *ModVer);
int32_t WnetReset(void);                      // Reset module
int32_t WnetSignal(int32_t *Signal);          // Get signal strength (0-31)
int32_t WnetCheckSim(void);                   // Verify SIM inserted
int32_t WnetGetIMEI(int8_t *IMEI);            // Get IMEI string
int32_t WnetDnsResolve(const int8_t *name,
                       int8_t *result,
                       int32_t maxlen);       // DNS lookup
int     WnetGetCurrentSim(void);              // Active SIM slot
int     WnetGetNumberOfSim(void);             // Number of SIM slots

// TCP/IP network configuration
int     NetGetTCPIPCfg(int devtype, tcpipcfg_t *cfgparms);
int     NetSetTCPIPCfg(int devtype, const tcpipcfg_t *cfgparms);

// BSD-socket style networking (works over GPRS/LTE/WiFi)
int     NetSocket(int family, int type, int protocol);  // like socket()
int     NetConnect(int sockfd, const struct sockaddr *servaddr, socklen_t addrlen);
int     NetConnectURL(int sockfd, const char *servurl, in_port_t servport);
int     NetSend(int sockfd, const void *buff, int nbytes, int flags);
int     NetRecv(int sockfd, void *buff, int nbytes, int flags);
int     NetClose(int sockfd);
int     NetBind(int sockfd, const struct sockaddr *myaddr, socklen_t addrlen);
int     NetListen(int sockfd, int backlog);
int     NetAccept(int sockfd, struct sockaddr *cliaddr, socklen_t *addrlen);
int     NetSendto(int sockfd, ...);           // UDP send
int     NetRecvfrom(int sockfd, ...);         // UDP receive
int     NetSetsockopt(int sockfd, ...);
int     NetGetsockopt(int sockfd, ...);
```

**TCP cloud connection pattern:**
```c
#include "posapi.h"
#include <netinet/in.h>
#include <arpa/inet.h>

int connect_to_cloud(const char *host, int port) {
    // 1. Init cellular
    WnetInit(30000);                          // 30s timeout for registration
    
    // 2. Check SIM
    if (WnetCheckSim() != OK) return -1;
    
    // 3. Open socket
    int sock = NetSocket(AF_INET, SOCK_STREAM, 0);
    if (sock < 0) return -1;
    
    // 4. Connect by hostname (DNS auto-resolved)
    int ret = NetConnectURL(sock, host, (in_port_t)port);
    if (ret != 0) { NetClose(sock); return -1; }
    
    return sock;   // use NetSend/NetRecv on this socket
}
```

---

### 3.6 WiFi (`posapi.h` — `Wifi*`)

```c
int WifiScanAP(int maxlistnum, WiFiAPInfo_t APlist[]);
int WifiGetCurConnect(WiFiStatus_t *CurStatus);
int WifiGetLocalIP(char *ipstr);
int WifiSetParms(const WiFiConfig_t *parms);
int WifiSetDefAP(const WiFiDefAP_t *defAPParms);
int WifiSetAP(int index, const WiFiAPx_t *APxParms);
```
After connecting WiFi, use the same `NetSocket` / `NetConnect` / `NetSend` / `NetRecv` APIs.

---

### 3.7 HTTP Client (`inc/http/`, `lib/libhttp.a`)

```c
#include "http/libhttp.h"
#include "http/HttpRequest.h"
#include "http/HttpResponse.h"

// High-level HTTP GET/POST — built on top of NetSocket
// Use libhttp.a for REST API calls to your cloud backend
```

---

### 3.8 TLS/SSL (`inc/openssl/`, `lib/libssl.a`, `lib/libcrypto.a`)

Full **OpenSSL 0.9.x** is available. This gives you:
- TLS 1.0/1.1/1.2
- RSA, AES, DES, SHA, MD5, ECDSA, X.509 certificates
- HTTPS over your cloud connection

---

### 3.9 TMS — Terminal Management System / OTA Updates (`tmslib.h`)

```c
typedef struct {
    int32_t  protocol;    // TMS_PROTO_NEWTMS (=0)
    int32_t  prompt;      // TMS_PROMPT_EN or TMS_PROMPT_CHN
    int32_t  enbreak;     // YES: allow CANCEL key to abort
    int32_t  commtype;    // TMS_COMM_GPRS / TMS_COMM_UART / TMS_COMM_PPP
    int32_t  commport;    // socket fd or port handle
    uint8_t  termID[16];  // your terminal's unique ID
    int32_t  specifiedtmk; // YES/NO — provide your own TMK
    int32_t  tmklen;
    uint8_t  tmk[24];     // Terminal Master Key
} tmsctrl_t;

// TMS error codes
#define E_CANCEL      1100   // User pressed CANCEL
#define E_DATAERR     1101   // Data error
#define E_HANDSHAKE   1102   // Handshake failed
#define E_AUTH        1103   // Auth key error
#define E_CHECKSUM    1104   // Checksum error
#define E_NOSPACE     1105   // No flash space
#define E_SIGERR      1109   // Signature validation failed
#define E_NOAPP       1115   // No app to update
```
The TMS library connects to a NEW POS TMS server to download and install firmware/app updates OTA.

---

### 3.10 File System (`posapi.h` — `file*`)

```c
// NEW POS proprietary file system (not POSIX paths)
INT32  fileOpen(UINT8 *FileName, UINT32 Mode);   // Mode: O_RDONLY, O_WRONLY, O_RDWR, O_CREAT
INT32  fileRead(INT32 FileID, UINT8 *DataBuf, INT32 Len);
INT32  fileWrite(INT32 FileID, UINT8 *DataBuf, INT32 Len);
// (seek, close, delete, rename, size functions also exist)

// Extended open (specify which app owns the file)
INT32  fileOpenExt(UINT8 *FileName, UINT32 Mode,
                   UINT32 BelongApp, UINT32 FileType);
```

---

### 3.11 Key-Value Parameter Storage (`posapi.h` — `para*`)

```c
// Persistent INI-style key/value storage
UINT8  paraReadData(UINT8 *ParaName, UINT8 *ParaValue);
UINT8  paraWriteData(UINT8 *ParaName, UINT8 *ParaValue);
```
Use this to store config (server IP, port, terminal ID, etc.) persistently.

---

### 3.12 Crypto / Security (`posapi.h`, `openssl/`)

```c
// Built-in hardware-accelerated AES
int aes_set_encrypt_key(const unsigned char *userKey, const int bits, ...);
int aes_set_decrypt_key(const unsigned char *userKey, const int bits, ...);
// (CBC, ECB, CFB, OFB modes available)

// MD5
void md5_update(md5_ctx *tfm, const UINT8 *data, unsigned int len);

// PIN Pad security (TDES keys)
int  PedWriteAesMasterKey(...);
int  PedWriteAesMacKey(...);
int  PedGetAesMac(...);
int  PedGetAesCmac(...);
int  PedSetAesIV(int IVlen, const UINT8 *IVvalue);
```

---

## 4. Regarding Flashing — What You Actually Need

> [!WARNING]
> The `SDK8110.zip` contains **ZERO flashing tools**. The `b` bytes you see on the serial port are from the device's **bootloader** which is **NOT controlled by anything in this SDK**.

To flash the device, you need **one of these**, which are separate packages from NEW POS Technology:

| What you need | Description |
|---|---|
| **NPT Download Tool** (Windows `.exe`) | Official NEW POS flashing GUI |
| **`.pac` firmware image** | The OS/kernel image to flash |
| **USB driver** | For PC-to-device USB flashing |

**The `b` stream explained:**
- The bootloader sends `0x62` ('b') repeatedly as a **sync byte**
- This is the NEW POS proprietary bootloader waiting for its own handshake
- It is **NOT YMODEM/ZMODEM** — standard terminal tools won't work
- The official download tool sends a proprietary multi-byte challenge response to the 'b' stream

**Action: Contact NEW POS Technology again** and specifically request:
- `NPT_DownloadTool` (or `POS_Download.exe` / `FlashTool.exe`)
- A factory/blank `.pac` OS image for NEW8110
- USB composite driver for the download cable

---

## 5. Build Toolchain Setup

### 5.1 Compiler

The libraries are compiled for **ARM Linux** (the `lib/*.a` files are ELF ARM objects):

```bash
# Check the arch
file lib/libseos.a
# Expected: ELF 32-bit LSB relocatable, ARM, EABI5

# You need ARM cross-compiler:
sudo apt install gcc-arm-linux-gnueabi
# or for hard-float:
sudo apt install gcc-arm-linux-gnueabihf
```

### 5.2 Makefile Template

```makefile
CC      = arm-linux-gnueabi-gcc
STRIP   = arm-linux-gnueabi-strip

CFLAGS  = -Wall -Os -march=armv7-a \
           -I./inc \
           -I./inc/openssl \
           -I./inc/http

LDFLAGS = -L./lib \
           -lseos \
           -lhttp \
           -lssl \
           -lcrypto \
           -lftp2 \
           -lzint \
           -lpdf417 \
           -lTMS \
           -lalloc \
           -lm -lpthread

TARGET  = myticketapp.bin
SRCS    = main.c ticket.c cloud.c

all: $(TARGET)

$(TARGET): $(SRCS)
	$(CC) $(CFLAGS) -o $@ $^ $(LDFLAGS)
	$(STRIP) $@
```

### 5.3 Minimal Application Entry Point

```c
/* main.c — NEW8110 Application Entry */
#include "posapi.h"
#include "basefunc.h"

int AppMain(void)        /* Entry point — NOT standard main() */
{
    /* 1. Initialize hardware */
    prnInit();
    
    /* 2. Read device info */
    UINT8 sn[32] = {0};
    sysReadSN(sn);
    
    /* 3. Display on LCD */
    lcdPrintf((UINT8 *)"NEW8110 Ticket\n%s\n", sn);
    
    /* 4. Print a test ticket */
    prnSetFont((INT8 *)"ASCII", (INT8 *)"STANDARD", 0, 24, 0);
    prnPrintf((UINT8 *)"TICKET #0001\n");
    prnPrintf((UINT8 *)"Item: Test\n");
    prnStep(5);
    prnStart();
    
    /* 5. Beep done */
    sysBeep();
    sysDelayMs(2000);
    
    return 0;
}
```

> [!NOTE]
> On NEW POS platforms, the application entry point is typically `AppMain()` or a specific function name registered with the OS. Confirm this with NEW POS documentation — do **not** assume `main()`.

---

## 6. Cloud-Connected Ticket Printing Architecture

For your custom cloud-connected ticket device, here is the recommended architecture:

```
┌──────────────────────────────────────────────────────┐
│                   Your Application                    │
│                                                       │
│  ┌─────────────┐    ┌──────────────┐   ┌──────────┐  │
│  │  Cloud Sync  │    │ Ticket Queue │   │ Printer  │  │
│  │  (NetSocket) │───▶│  (fileOpen)  │──▶│ (prnInit)│  │
│  │  TLS via     │    │  (paraRead)  │   │ prnStart)│  │
│  │  libssl.a    │    └──────────────┘   └──────────┘  │
│  └──────┬───────┘                                     │
│         │                                             │
│  WnetInit() ──▶ WnetCheckSim() ──▶ NetConnectURL()   │
└──────────────────────────────────────────────────────┘
```

**Recommended cloud flow:**
1. `WnetInit(30000)` — attach to cellular network
2. `WnetCheckSim()` — verify SIM
3. `NetConnectURL(sock, "api.yourserver.com", 443)` — connect HTTPS
4. Use `libssl.a` for TLS handshake
5. Use `libhttp.a` for REST API polling
6. Store ticket data: `fileOpen` + `fileWrite`
7. Print: `prnInit` → `prnPrintf` → `prnStart`
8. Store config: `paraWriteData("SERVER_IP", "1.2.3.4")`

---

## 7. Next Steps

| Priority | Action |
|---|---|
| 🔴 **Critical** | Contact NEW POS for the separate **flashing/download tool package** |
| 🔴 **Critical** | Request the NEW8110 **OS firmware image (.pac)** for flashing |
| 🟡 **High** | Set up ARM cross-compiler toolchain |
| 🟡 **High** | Ask NEW POS for a **sample project / Makefile** (often available separately) |
| 🟢 **Dev** | Write `AppMain()` with `prnInit` + `prnPrintf` + `prnStart` as first test |
| 🟢 **Dev** | Implement `WnetInit` → `NetConnectURL` cloud connection |
| 🟢 **Dev** | Use `libhttp.a` for REST API to your ticket cloud backend |

# Driver LCD JDL7158 / JDL0432B11 (IC TM1621) - STM32 HAL (C)

Library ini adalah driver untuk layar segmen custom **JDL7158 / JDL0432B11** berbasis IC **TM1621**, yang dirancang khusus untuk perangkat monitoring baterai **LiFePO4 / BMS** menggunakan **STM32CubeIDE (HAL C Driver)**.

Mendukung berbagai seri STM32: `STM32F1`, `STM32F4`, `STM32G0`, `STM32F0`, `STM32F3`, `STM32L4`, `STM32G4`, dan `STM32H7`.

---

## 1. Variabel / Parameter yang Ditampilkan ke Layar

Driver ini menyimpan data sementara di dalam struktur `JDL7158_HandleTypeDef` dan menampilkannya ke segmen LCD saat fungsi `JDL7158_Update()` dipanggil.

| Parameter | Variabel Struct | Tipe Data | Fungsi Setter | Keterangan & Format Tampilan |
| :--- | :--- | :--- | :--- | :--- |
| **Tegangan (Voltage)** | `valTegangan` | `float` | `JDL7158_SetTegangan(&lcd, volt)` | Ditampilkan pada Digit 1–3 dengan 1 angka di belakang koma (contoh: `52.4` V). |
| **Arus (Current)** | `valArus` | `float` | `JDL7158_SetArus(&lcd, ampere)` | Ditampilkan pada Digit 12–14 dengan 1 angka di belakang koma (contoh: `12.5` A). |
| **SoC (Baterai %)** | `valSoC` | `uint8_t` | `JDL7158_SetSoC(&lcd, percent)` | Ditampilkan pada Digit 9–11 (`0` – `100`%). Jika $\ge 100$, simbol angka `1` ratusan aktif. |
| **Suhu (Temperature)** | `valSuhu` | `float` | `JDL7158_SetSuhu(&lcd, tempC)` | Ditampilkan pada Digit 15–17 dengan 1 angka di belakang koma (contoh: `32.5` °C). |
| **Energi (kWh)** | `valEnergi` | `uint16_t` | `JDL7158_SetEnergi(&lcd, kwh)` | Ditampilkan pada Digit 4–6 sebagai bilangan bulat (contoh: `125` kWh). |
| **Kode Error** | `valErrCode` | `uint8_t` | `JDL7158_SetErrorCode(&lcd, errCode)` | Jika `> 0`, menampilkan simbol `!` (S5) serta `E` + angka error (Digit 7–8). Jika `0`, disembunyikan. |
| **Backlight** | *(Langsung ke GPIO)* | `uint8_t` | `JDL7158_SetBacklight(&lcd, state)` | `1` = Nyala, `0` = Mati (**Active LOW** pada hardware: logika `LOW` menyalakan backlight). |

---

## 2. Konfigurasi Pin (Wiring) & Tegangan Kerja

### Pin GPIO STM32
Driver menggunakan 4 pin **GPIO Output** yang dapat dikonfigurasi bebas di STM32CubeMX (pada komentar header dicontohkan menggunakan Port B):

| Pin LCD (TM1621) | Contoh Pin STM32 | Arah | Fungsi |
| :--- | :--- | :--- | :--- |
| **CS** | `GPIOB`, `GPIO_PIN_6` | Output | Chip Select (Active LOW saat transaksi data) |
| **WR** | `GPIOB`, `GPIO_PIN_5` | Output | Write Clock (Pulsa sinkronisasi bit data) |
| **DATA** | `GPIOB`, `GPIO_PIN_4` | Output | Data Serial (Bit-banging MSB/LSB sesuai mode) |
| **BLK** | `GPIOB`, `GPIO_PIN_7` | Output | Kontrol Backlight LCD (**Active LOW**; set `0` jika tidak dipakai) |

> **Catatan Konfigurasi CubeMX:** Set semua pin di atas sebagai **GPIO_Output**, Output Level **High** (kecuali BLK jika ingin langsung menyala), dan Mode **Output Push Pull**.

### Tegangan Kerja (Voltage)
* **IC TM1621:** Umumnya beroperasi pada rentang **2.4V – 5.2V** (sangat kompatibel langsung dengan logika **3.3V** STM32 maupun **5V**).
* **Backlight (BLK):** Disesuaikan dengan spesifikasi modul LCD JDL7158/JDL0432B11 Anda. Jika modul menggunakan rangkaian transistor/driver internal active-low, cukup hubungkan langsung ke pin GPIO STM32.

---

## 3. Mekanisme Pengiriman Data (Protokol TM1621)

Driver ini menggunakan metode **Bit-Banging Serial 3-Wire** (`CS`, `WR`, `DATA`) dengan delay mikrodetik (`JDL7158_DelayUs(10)`) agar timing stabil pada IC TM1621:

1. **Inisialisasi (`JDL7158_Init`):**
   * Menyetel `CS`, `WR`, `DATA` ke `HIGH` dan `BLK` ke `LOW` (Backlight ON).
   * Melakukan pulsa reset pada pin `CS`.
   * Mengirimkan urutan perintah (`ID: 0b100`, 8-bit command, 1-bit dummy) dengan jeda `10ms` antar perintah:
     1. `TM1621_CMD_SYS_DIS` (`0x00`) — Matikan osilator sistem
     2. `TM1621_CMD_SYS_EN` (`0x01`) — Aktifkan osilator sistem
     3. `TM1621_CMD_RC256K` (`0x18`) — Gunakan osilator internal RC 256 kHz
     4. `TM1621_CMD_BIAS` (`0x29`) — Mode 1/3 Bias, 4 Commons
     5. `TM1621_CMD_LCD_ON` (`0x03`) — Nyalakan bias generator LCD
2. **Buffer & Pemetaan Segmen (`JDL7158_Update`):**
   * Semua angka dan simbol dekoratif (`S1`–`S15`) dikonversi ke bitmask 7-segment lalu disimpan ke array `lcdBuffer[32]` (32 nibble / 4-bit per alamat RAM TM1621).
3. **Transfer RAM (`updateAllRAM`):**
   * Menurunkan `CS` ke `LOW`.
   * Mengirim **Command ID Write** (`0b101`, 3-bit) diikuti **Alamat Awal** (`0x00`, 6-bit).
   * Mengirim seluruh **32 alamat × 4 bit** (`lcdBuffer[0..31]`) secara berurutan pada setiap transisi `WR` dari `LOW` ke `HIGH`.
   * Menaikkan `CS` kembali ke `HIGH` untuk mengakhiri transaksi.

---

## 4. Cara Integrasi ke Proyek Lain (STM32CubeIDE)

### Langkah 1: Salin File Driver
Masukkan kedua file berikut ke dalam folder proyek STM32CubeIDE Anda:
* `JDL7158_TM1621.h` $\rightarrow$ ke folder `Core/Inc/`
* `JDL7158_TM1621.c` $\rightarrow$ ke folder `Core/Src/`

### Langkah 2: Konfigurasi Pin di `.ioc` (CubeMX)
Aktifkan 4 pin sebagai `GPIO_Output` (misalnya `PB4`, `PB5`, `PB6`, `PB7`), lalu simpan (`Ctrl+S`) untuk *generate code*.

### Langkah 3: Panggil di `main.c`
Berikut adalah contoh implementasi lengkap di dalam `main.c`:

```c
/* USER CODE BEGIN Includes */
#include "JDL7158_TM1621.h"
/* USER CODE END Includes */

/* USER CODE BEGIN PV */
JDL7158_HandleTypeDef hLcd;
/* USER CODE END PV */

int main(void)
{
  HAL_Init();
  SystemClock_Config();
  MX_GPIO_Init();

  /* USER CODE BEGIN 2 */
  // Inisialisasi LCD (sesuaikan Port & Pin dengan konfigurasi CubeMX Anda)
  JDL7158_Init(&hLcd,
               GPIOB, GPIO_PIN_6,  // CS
               GPIOB, GPIO_PIN_5,  // WR
               GPIOB, GPIO_PIN_4,  // DATA
               GPIOB, GPIO_PIN_7); // BLK (Backlight)

  // Menyalakan backlight (1 = ON, 0 = OFF)
  JDL7158_SetBacklight(&hLcd, 1);
  /* USER CODE END 2 */

  while (1)
  {
    /* USER CODE BEGIN 3 */
    // 1. Update data parameter dari sensor / BMS Anda
    JDL7158_SetTegangan(&hLcd, 52.8f);   // 52.8 V
    JDL7158_SetArus(&hLcd, 15.4f);       // 15.4 A
    JDL7158_SetSoC(&hLcd, 85);           // 85 %
    JDL7158_SetSuhu(&hLcd, 31.2f);       // 31.2 °C
    JDL7158_SetEnergi(&hLcd, 120);       // 120 kWh
    JDL7158_SetErrorCode(&hLcd, 0);      // 0 = Normal (tidak ada error)

    // 2. Kirim semua perubahan buffer ke layar LCD
    JDL7158_Update(&hLcd);

    // 3. Beri jeda refresh layar (misal setiap 500ms)
    HAL_Delay(500);
    /* USER CODE END 3 */
  }
}
```

### Tips Integrasi Penting
* **Jika tanpa kontrol pin Backlight:** Isi parameter `blkPort` dengan `NULL` dan `blkPin` dengan `0` pada fungsi `JDL7158_Init()`.
* **Penyesuaian Timing Delay:** Fungsi `JDL7158_DelayUs()` menggunakan loop `nop` sederhana (`us * 20U`). Jika Anda menggunakan MCU dengan *clock speed* yang sangat tinggi (misalnya STM32F4/H7 di atas 100 MHz), Anda mungkin perlu menaikkan pengali `20U` apabila layar tidak merespons atau berkedip.
* **Fungsi `JDL7158_Set...` tidak langsung mengubah layar:** Selalu panggil `JDL7158_Update(&hLcd)` setelah memperbarui satu atau beberapa parameter agar buffer RAM dikirimkan ke IC TM1621.

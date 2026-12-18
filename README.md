# Hệ thống Mạch Ngoại vi Âm thanh Số cho Trợ lý Giọng nói XiaoZhi AI (`ESP32-S3`)

> **Học phần:** Mạch Điện – Điện Tử (`CO2103`) — Khoa Khoa học và Kỹ thuật Máy tính, Trường Đại học Bách khoa – ĐHQG TP.HCM (HCMUT)  
> **Giảng viên hướng dẫn:** TS. Nguyễn Văn Hiếu  
> **Nhóm thực hiện (Lớp L02 – Nhóm 8):**  
> - **Lâm Ngọc Phước (`2510360`)** — *Phụ trách chính thiết kế Mạch Micro MEMS giao tiếp số PDM*  
> - **Nguyễn Tấn Lộc (`2510339`)** — *Phụ trách chính thiết kế Mạch Loa Class-D giao tiếp số I2S*  
> **Thời gian thực hiện:** 11/2026 – 12/2026 | **Công cụ:** Altium Designer

---

## 1. Tổng quan Kiến trúc & Quyết định Kỹ thuật

Hệ thống gồm 2 mô-đun phần cứng rời chuẩn đầu nối **Grove Digital 4 chân** (không dùng cổng I2C để tránh suy giảm cạnh xung MHz và điều kiện START/STOP giả), kết nối trực tiếp với bo chủ `ESP32-S3` (Yolo UNO) cho hệ thống trợ lý giọng nói mã nguồn mở **XiaoZhi AI**:

- **Mạch Micro MEMS PDM (`20 × 20 mm`, 1 cổng Grove Digital):**
  - Giải quyết đồng thời vấn đề IC tham khảo `INMP441` đã ngừng sản xuất (**EOL/Obsolete**) và giới hạn chỉ có 2 chân tín hiệu trên 1 cổng Grove bằng vi mạch **Knowles `SPH0641LU4H-1`** (giao tiếp **PDM 2 dây** `PDM_CLK` / `PDM_DATA`, giải điều chế phần cứng PDM-to-PCM trên ngoại vi `I2S0` của `ESP32-S3`).
  - Nguồn cấp **LDO nhiễu thấp `AP2112K-3.3`** cho phép tương thích an toàn cả nguồn `3.3 V` lẫn `5 V` từ cổng Grove; lọc nguồn cho cảm biến bằng tụ gốm **Class-I `C0G/NP0`** để loại bỏ nhiễu áp điện (*piezoelectric microphonics*).
  - Bố trí **lỗ thu âm mặt đáy (Bottom-Port)** bao quanh bởi vòng đồng GND hàn kín cách ly nhiễu, điện trở dập phản xạ đường truyền và bảo vệ **ESD** tại đầu nối Grove.
- **Mạch Loa Khuếch đại Class-D I2S (`40 × 40 mm`, 2 cổng Grove Digital):**
  - Sử dụng IC khuếch đại số **`MAX98357AETE+T`** giao tiếp I2S (`BCLK`, `LRCLK`, `DIN`, `SD_MODE`) trên `I2S1`, hỗ trợ chọn độ lợi (Gain) qua jumper, tụ bulk polymer, bộ lọc EMI đầu ra và cấp nguồn song song qua 2 cổng Grove để giảm sụt áp cáp.

### Bảng Phân bổ Cổng Grove & GPIO (`ESP32-S3`)
| Mạch | Cổng Grove | GPIO (`SIG1` / `SIG2`) | Tín hiệu | Nguồn |
| :--- | :--- | :--- | :--- | :-: |
| **Micro (PDM)** | Grove Digital D6–D5 | `GPIO8` / `GPIO9` (`I2S0 PDM RX`) | `PDM_CLK` / `PDM_DATA` | `5 V` (LDO xuống `3.3 V`) |
| **Loa – Cổng #1** | Grove Digital D10–D9 | `GPIO18` / `GPIO21` (`I2S1 TX`) | `LRCLK` / `BCLK` | `5 V` |
| **Loa – Cổng #2** | Grove Digital D8–D7 | `GPIO10` / `GPIO17` (`I2S1 TX`) | `DIN` / `SD_MODE` | `5 V` |

---

## 2. Hình ảnh Thiết kế PCB 3D & 2D

| Mạch Micro MEMS PDM (`SPH0641LU4H-1`) — 3D Isometric | Mạch Loa Class-D I2S (`MAX98357A`) — 3D Isometric |
| :---: | :---: |
| ![Micro 3D Isometric](Images/3D/Micro_Isometric.png) | ![Speaker 3D Isometric](Images/3D/Speaker_Isometric.png) |

| Micro 2D (Top) | Micro 2D (Bottom) | Speaker 2D (Top) | Speaker 2D (Bottom) |
| :---: | :---: | :---: | :---: |
| ![Micro Top](Images/2D/Micro_Top.png) | ![Micro Bottom](Images/2D/Micro_Bottom.png) | ![Speaker Top](Images/2D/Speaker_Top.png) | ![Speaker Bottom](Images/2D/Speaker_Bottom.png) |

---

## 3. Cấu trúc Hồ sơ Dự án

- [`Altium_Projects/`](Altium_Projects/) — Toàn bộ file thiết kế Altium Designer (`SchDoc`, `PcbDoc`, `PrjPcb`) của cả 2 mạch `XiaoZhi_Micro_PDM` và `XiaoZhi_Speaker_I2S`.
- [`Schematics_PDF/`](Schematics_PDF/) — Sơ đồ nguyên lý PDF: [`Micro_schematic.pdf`](Schematics_PDF/Micro_schematic.pdf) · [`Speaker_schematic.pdf`](Schematics_PDF/Speaker_schematic.pdf).
- [`Fabrication_Gerber_Drill/`](Fabrication_Gerber_Drill/) — Hồ sơ xuất gia công mạch in Gerber & NC Drill đạt 0 lỗi ERC/DRC.
- [`Report_and_BOM/`](Report_and_BOM/) — Báo cáo kỹ thuật đầy đủ [`Bao_Cao_CO2103_XiaoZhi_AI.pdf`](Report_and_BOM/Bao_Cao_CO2103_XiaoZhi_AI.pdf) và bảng danh mục linh kiện [`BOM_CO2103_XiaoZhi_AI.xlsx`](Report_and_BOM/BOM_CO2103_XiaoZhi_AI.xlsx).
- [`Images/`](Images/) — Hình ảnh 2D & 3D (Top / Bottom / Isometric) của cả 2 bo mạch.

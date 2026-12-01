# ARM Single-Cycle Processor — Design Verification Project

Môi trường kiểm chứng SystemVerilog hoàn chỉnh cho bộ xử lý **ARM Single-Cycle** (hỗ trợ 7 lệnh cơ bản: `ADD`, `SUB`, `AND`, `ORR`, `LDR`, `STR`, `BEQ` và mở rộng `B`, thực thi có điều kiện, ghi `R15/PC`), tương thích **ModelSim Intel FPGA Starter Edition 10.5b** và **Icarus Verilog 12.0 (`-g2012`)**.

---

## 1. Cấu trúc thư mục

```text
ARM_Verification/
├── README.md                          # Hướng dẫn chạy lại mô phỏng & mô tả môi trường verification
├── rtl/                               # Thiết kế RTL (DUT)
│   ├── single_cycle_arm_ch7.sv        # CPU ARM Single-Cycle gốc giảng viên cung cấp (giữ nguyên)
│   ├── imem.sv                        # Instruction Memory gốc giảng viên cung cấp (giữ nguyên)
│   ├── dmem.sv                        # Data Memory 64 x 32-bit (chuẩn Harris & Harris Ch7)
│   └── top.sv                         # Module top kết nối arm + imem + dmem
├── tb/                                # Môi trường kiểm chứng (SystemVerilog)
│   ├── tb_top.sv                      # Testbench tổng: Unit Tests + Full-CPU Regression
│   ├── driver.sv                      # Driver: tạo clock 100MHz, reset, nạp file hex (.dat)
│   ├── monitor.sv                     # Monitor: bắt tín hiệu trước posedge (negedge) và sau posedge
│   ├── reference_model.sv             # Reference Model độc lập cho PC, Flags(NZCV), R0..R14, DMEM
│   └── scoreboard.sv                  # Scoreboard tự so sánh DUT vs RefModel & thống kê Coverage
├── tests/                             # 7 chương trình kiểm thử (.s + memfile.dat)
│   ├── test_add_sub/                  # ADD/SUB: 0, bằng nhau, âm/dương, tràn dấu/nhớ, INT_MAX/INT_MIN
│   ├── test_logic/                    # AND/ORR: toàn 0, toàn 1, 0x55555555/0xAAAAAAAA, 1-bit-1
│   ├── test_memory/                   # LDR/STR: địa chỉ 0,4,16,96,100,252; dữ liệu 0/biên; ghi đè & đọc lại
│   ├── test_branch/                   # BEQ taken/not-taken (xuôi & lùi), vòng lặp, B, ghi R15, ADDEQ/ADDNE
│   ├── test_integration/              # Tích hợp 7 lệnh phụ thuộc dữ liệu + bản chuẩn giáo trình Harris & Harris
│   └── test_reset_seq/                # Reset khởi động + chạy tuần tự + reset bất đồng bộ giữa chừng & chạy lại
├── sim/                               # Script mô phỏng ModelSim 10.5b
│   ├── run.do                         # Script tự động chạy toàn bộ bài test trong ModelSim GUI
│   ├── run_batch.do                   # Script chạy ModelSim dạng headless CLI (tùy chọn)
│   ├── wave.do                        # Cấu hình nhóm tín hiệu hiển thị trên cửa sổ Wave
│   └── memfile.dat                    # File mặc định tại thư mục sim/ để imem.sv nạp sạch không warning
├── results/                           # Bằng chứng kết quả mô phỏng thực tế
│   ├── simulation.log                 # Log mô phỏng đầy đủ (Unit Tests + 7 CPU suites)
│   ├── coverage_summary.txt           # Báo cáo độ bao phủ tự động sinh từ Scoreboard
│   └── waveforms/
│       ├── arm_verification_all.vcd   # File waveform VCD toàn bộ quá trình mô phỏng
│       ├── wave_integration_7instr.png
│       ├── wave_branch_beq.png
│       └── wave_reset_sequential.png
└── report/
    └── README.txt                     # Nơi đặt file final_report.pdf sau khi bạn hoàn tất báo cáo
```

---

## 2. Hướng dẫn chạy lại mô phỏng từ đầu trên ModelSim 10.5b

### Cách 1: Chạy tự động bằng `run.do` (Khuyên dùng)
1. Mở phần mềm **ModelSim - Intel FPGA Starter Edition 10.5b**.
2. Trong cửa sổ **Transcript** ở phía dưới, gõ lệnh (thay bằng đường dẫn thực tế tới thư mục chứa `ARM_Verification` trên máy của bạn, dùng dấu gạch chéo `/`):
   ```tcl
   do "C:/duong/dan/toi/ARM_Verification/sim/run.do"
   ```
3. Script `run.do` sẽ tự động:
   - Chuyển thư mục làm việc về `ARM_Verification/sim/`.
   - Xóa và tạo lại thư viện `work`.
   - Biên dịch toàn bộ 4 file RTL trong `rtl/` và 5 file testbench trong `tb/` với cờ `-sv`.
   - Nạp `work.tb_top` với `-voptargs=+acc` và mở cấu hình waveform `wave.do`.
   - Chạy toàn bộ **Phase 1 (Unit Tests)** và **Phase 2 (7 bộ test CPU)** rồi tạm dừng ở `$stop` để bạn xem waveform.
   - Ghi toàn bộ log vào `results/simulation.log` và xuất `results/coverage_summary.txt`.
4. Sau khi xem xong waveform, gõ `quit -sim` trong Transcript để thoát mô phỏng.

### Cách 2: Biên dịch và chạy từng bước thủ công trong ModelSim
```tcl
cd "C:/duong/dan/toi/ARM_Verification/sim"
vlib work
vlog -sv ../rtl/single_cycle_arm_ch7.sv ../rtl/imem.sv ../rtl/dmem.sv ../rtl/top.sv
vlog -sv ../tb/driver.sv ../tb/monitor.sv ../tb/reference_model.sv ../tb/scoreboard.sv ../tb/tb_top.sv
vsim -voptargs=+acc work.tb_top
do wave.do
run -all
```

### Chạy riêng từng bài test (tùy chọn)
Có thể truyền plusarg `+TEST=<tên_bài_test>` khi gọi `vsim`:
- `+TEST=unit` (chỉ chạy Unit Test)
- `+TEST=test_add_sub`
- `+TEST=test_logic`
- `+TEST=test_memory`
- `+TEST=test_branch`
- `+TEST=test_integration_textbook`
- `+TEST=test_integration`
- `+TEST=test_reset_seq`

> **Lưu ý:** Nếu chạy đơn lẻ một bài test, file `results/coverage_summary.txt` sẽ được ghi đè bởi kết quả của bài test đó. Hãy chạy mặc định (`+TEST=all` / `do run.do`) để có tổng hợp coverage đầy đủ cho cả 7 bộ test.

---

## 3. Kiến trúc môi trường kiểm chứng

1. **Phase 1 — Unit Verification (`tb_top.sv`)**:
   - `decoder` (`u_dec_ut`): kiểm tra tất cả lệnh Data Processing (`ADD`, `SUB`, `AND`, `ORR` dạng immediate/register, `S=0`/`S=1`, ghi `Rd=15`), `LDR`, `STR`, `B` (72 phép kiểm tra).
   - `condcheck` (`u_cc_ut`): kiểm tra vét cạn **15 mã điều kiện × 16 tổ hợp cờ `{N,Z,C,V}` = 240/240 trường hợp** (khắc phục giới hạn chỉ thử 2 mẫu cờ trong tài liệu tutorial).
   - `controller` (`u_ctrl_ut`): kiểm tra mã lệnh 32-bit thực tế và cơ chế chặn/cho phép ghi thanh ghi theo cờ trạng thái (`ADDEQ`, `ADDNE`).

2. **Phase 2 — System-Level Verification (`Driver – Monitor – Reference Model – Scoreboard`)**:
   - **`driver.sv`**: tạo xung clock 100 MHz (`#5` nửa chu kỳ), tạo tín hiệu `reset`, nạp mã máy `.dat` vào `imem` của DUT và Reference Model.
   - **`monitor.sv`**: lấy mẫu các tín hiệu tổ hợp thực thi tại `negedge clk` (trước cạnh chốt lệnh) và lấy mẫu trạng thái sau khi chốt tại `posedge clk + #1`.
   - **`reference_model.sv`**: mô hình độc lập tính toàn bộ `PC`, `Flags {N,Z,C,V}`, `RegFile[0..14]`, `DMEM[0..63]`, `ALUResult`, `RegWrite`, `MemWrite`, `PCSrc`, `PCNext` theo đúng đặc tả tập lệnh.
   - **`scoreboard.sv`**: so sánh tự động từng chu kỳ (730 chu kỳ = 10.076 phép so sánh trường tín hiệu) + kiểm tra toàn bộ trạng thái cuối (`R0..R14`, `Flags`, `DMEM[0..63]`) sau mỗi bài test + tổng hợp coverage.

---

## 4. Kết quả kiểm chứng & Phát hiện kỹ thuật (hữu ích cho báo cáo)

### Tổng kết kết quả chạy thực tế (`results/simulation.log`, `results/coverage_summary.txt`)
- **Unit Tests:** `PASS = 328, FAIL = 0` (trong đó `CondCheck`: `240/240` tổ hợp `Cond x Flags`).
- **Full-CPU Verification:** `7 / 7` bộ test **PASSED**, tổng cộng **730 chu kỳ** và **10.076 phép kiểm tra từng trường** với `FAIL = 0`.
- **Coverage:** đạt **7/7 (100%)** tập lệnh mục tiêu, đủ `BEQ` taken/not-taken, `LDR`/`STR` đa địa chỉ + ghi đè, toán hạng biên (`0`, `0xFFFFFFFF`, `0x55555555`, `0xAAAAAAAA`, `0x7FFFFFFF`, `0x80000000`), reset khởi động + reset giữa chừng, và chương trình tích hợp.

### Phát hiện kỹ thuật cần lưu ý trong `single_cycle_arm_ch7.sv`
Khi chạy kiểm thử độc lập khối `decoder` đối chiếu với Slide 15 tài liệu tutorial (`STR MemtoReg = 0`), testbench đã phát hiện:
- Tại **dòng 137** của `rtl/single_cycle_arm_ch7.sv`, lệnh `STR` gán `controls = 10'b1001110100;`, tức bit `MemtoReg = 1` thay vì `0`.
- **Phân tích tác động:** Vì `STR` có `RegW = 0` và `PCS = 0` (`Branch = 0`), ngõ ra `Result` từ bộ chọn `result_mux` không được ghi vào `regfile` hay `PC`, nên về mặt chức năng kiến trúc CPU không gây sai dữ liệu bộ nhớ (`MemtoReg` là *don't-care* theo Bảng 7.2 giáo trình Harris & Harris). Tuy nhiên về mặt thiết kế phần cứng sạch, đặt `MemtoReg = 0` (`10'b1001100100`) sẽ tránh đọc/chọn ngõ `ReadData` không cần thiết khi `STR` thực thi.
- **Đặc tả giới hạn đã kiểm chứng của RTL giáo trình:** Trong `single_cycle_arm_ch7.sv`, `extend` cho lệnh Data Processing Immediate (`ImmSrc = 2'b00`) sử dụng `{24'b0, Instr[7:0]}` (bỏ qua 4 bit `rot` `Instr[11:8]`), và thanh ghi thứ hai không thực hiện barrel shifter (`Instr[11:4]`), đồng thời `LDR/STR` luôn cộng offset dương `Instr[11:0]`. Tất cả test case đều tuân thủ đúng các giới hạn phần cứng này.

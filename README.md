# Hi, I'm Supawich Pila-Ngarm 👋

**3rd-Year Computer Engineering Undergraduate** · Faculty of Engineering, Khon Kaen University  
Building across the stack — from **Computer Vision & Edge AI (YOLOv8 / ONNX Runtime / OpenCV)** and **bare-metal embedded systems (STM32 / FPGA)** to **Python back-end APIs & databases (FastAPI / Flask / SQL)**.

---

## Featured Projects

### [ChessVision — Over-the-Board Chess Piece Detector & Game Recorder](https://github.com/vistrox/ChessVision)
*Creator* · `Python` `YOLOv8` `PyTorch` `OpenCV` `ONNX Runtime` `FastAPI` `Docker` `Pytest`
- End-to-end chess piece object detector and FEN game recorder built as an affordable edge-camera alternative to \$500+ electronic chessboards.
- Trained **v1 (`YOLOv8n`, 99.2% mAP@50, 12 classes, 13.8 FPS ONNX CoreML)** and diagnosed real-world single-board domain shift; built **v2 (`YOLOv8s` multi-angle + augmentations, 98.5% mAP@50)** boosting unseen wooden-board detections from `4 → 25`, with an automatic **v1 → v2 fallback** in the containerized FastAPI Model API (`6/6` passing tests + CI).

### [LabManager — MakerSpace Equipment Booking System](https://github.com/vistrox/LabManagerFinal)
*Back-End & Database Developer* · `Python` `Flask` `SQLAlchemy` `SQLite` `Alembic` `Flask-Login` `JSON APIs`
- Full-stack reservation platform for KKU Faculty of Engineering MakerSpace (3D printers, laser cutters, and lab workstations) featuring 4 normalized relational schemas, Alembic migrations, institutional `@kkumail.com` authentication (`PBKDF2-SHA256`), and live date-filtered JSON endpoints.

### [Smart Vaccine Cold-Chain Storage Box](https://github.com/jakkapat01/vaccine)
*Co-Creator (System Design & Hardware)* · `STM32F411RE` `ADC Sensors` `I2C OLED` `PWM Servo` `EXTI` `UART`
- Co-designed system architecture and safety workflow (Nurse/Admin PIN access, risk-gated lid unlock, thermal/light/timeout alarms) and integrated/validated peripherals on a NUCLEO-F411RE board via 115200-baud UART diagnostics.

### [FPGA Arcade Shooting Game (Space Show)](https://github.com/peerapas-sr/VHDL-Arcade-shooting-game)
*Hardware Subsystem Developer* · `VHDL` `Xilinx Vivado` `Digilent Nexys A7 (Artix-7)`
- Designed and verified the `Score_7Seg` hardware module (4-digit BCD score counter, persistent High Score / High Level registers, ~1 kHz 8-digit time-multiplexed 7-segment display driver), simulation testbench (`tb_Score7Seg`), and Nexys A7 XDC pin constraints.

### [x86-64 Strict Assembly Debugger (`AsmDebugger`)](https://github.com/vistrox/AsmDebugger)
*Developer* · `Python` `Streamlit` `Google Gemini API` `Pydantic` `Pillow`
- Multimodal AI debugging assistant that analyzes uploaded screenshots of x86-64 Assembly code or debugger terminals using structured Pydantic JSON outputs (`temperature=0.1`) and multi-turn follow-up chat.

---

## Technical Skills

- **Languages:** Python, C, SQL, VHDL, Java, HTML/CSS, JavaScript
- **ML & Computer Vision:** YOLOv8, PyTorch, OpenCV, ONNX Runtime, NumPy, Roboflow, Model Evaluation (mAP / IoU), Domain-Shift Analysis
- **Back-End & Data:** FastAPI, Flask, REST/JSON APIs, SQLAlchemy, SQLite, Alembic / Flask-Migrate, Pydantic, Streamlit, Docker
- **Embedded & Hardware:** STM32 (F411RE, HAL/CMSIS), FPGA (Artix-7 / Nexys A7), ADC/TIM/EXTI, I2C, UART, PWM
- **Tools:** Git, GitHub, GitHub Actions CI, VS Code, STM32CubeIDE, Xilinx Vivado

---

## Contact

- **Email:** supawich.p@kkumail.com
- **GitHub:** [github.com/vistrox](https://github.com/vistrox)

# Griductive Solver

Bộ giải trò chơi **Griductive** không đoán mò, sử dụng logic mệnh đề, mã hóa CNF tự động và bộ giải SAT DPLL tự cài đặt.

## 1. Thành viên

| Mã  | Họ tên | Vai trò chính                      |
| --- | ------ | ---------------------------------- |
| A   | Thúy   | Nhóm trưởng, Logic Agent, tích hợp |
| B   | Phong  | Bộ giải DPLL, thực nghiệm          |
| C   | Duy    | Mã hóa CNF, extension              |
| D   | Kiệt   | Game Engine, dữ liệu puzzle        |
| E   | Vy     | GUI, báo cáo, video                |

## 2. Yêu cầu và cài đặt

**Yêu cầu:** Python 3.10 trở lên.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## 3. Hướng dẫn chạy chương trình

```bash
# Mở giao diện đồ họa
python main.py

# Chạy Logic Agent giải một màn chơi trên terminal
python main.py --solve puzzles/3x3/p3x3_01.json

# Chạy toàn bộ thực nghiệm và xuất biểu đồ
python -m experiments.run_experiments
python -m experiments.plot_results

# Chạy bộ kiểm thử đơn vị
python -m pytest tests/
```

# Chapter 1: Foundations of Logic (Cơ sở Logic)

> **Course:** Discrete Structures (122044) – Week 1–2  

## Mục lục chương 1
1. [Propositions (Mệnh đề)](#1-propositions-mệnh-đề)
2. [Propositional Operations (Các phép toán mệnh đề)](#2-propositional-operations-các-phép-toán-mệnh-đề)
3. [Laws of Logic (Các quy luật logic)](#3-laws-of-logic-các-quy-luật-logic)
4. [Propositional Expressions (Biểu thức mệnh đề)](#4-propositional-expressions-biểu-thức-mệnh-đề)
5. Predicates & Quantifiers *(Đang cập nhật từ slide 41+)*
6. The Principle of Induction *(Đang cập nhật từ slide 41+)*
7. Methods of Inference *(Đang cập nhật từ slide 41+)*

---

## 0. Introduction: Tại sao học Logic mệnh đề?
Logic mệnh đề là nền tảng của mọi hệ thống suy luận có cấu trúc và được ứng dụng trực tiếp trong nhiều ngành tại UTH:
* **Công nghệ thông tin (IT):** Thiết kế mạch số (cổng AND/OR/NOT), tối ưu điều kiện rẽ nhánh (`if`/`while`), truy vấn cơ sở dữ liệu (mệnh đề `WHERE` trong SQL) và hệ chuyên gia trong AI.
* **Logistics & Chuỗi cung ứng:** Xây dựng luật điều phối kho bãi (`If ... then ...`).
* **Kỹ thuật ô tô:** Logic điều khiển ECU và hệ thống cảnh báo an toàn.
* **Xây dựng & Điện - Điện tử:** Mạch điều khiển PLC và tiêu chuẩn an toàn dựa trên luật.

---

## 1. Propositions (Mệnh đề)

### 1.1 Khái niệm
* **Mệnh đề (Proposition):** Là một câu khẳng định có thể xác định được tính **Đúng (True)** hoặc **Sai (False)**, không thể vừa đúng vừa sai cùng lúc.
* **Không phải mệnh đề:** Câu cảm thán, câu hỏi, câu mệnh lệnh (ví dụ: *"Restart the server!"*, *"How are you?"*) và câu chứa biến chưa gán giá trị (ví dụ: *"x + 1 = 5"*).

### 1.2 Phân loại mệnh đề
* **Mệnh đề nguyên thủy (Atomic proposition):** Mệnh đề đơn giản nhất, không thể phân tách nhỏ hơn.
* **Mệnh đề phức hợp (Compound proposition):** Được tạo thành từ các mệnh đề nguyên thủy kết hợp với các liên từ logic (`And`, `Or`, `If...then`, `Not`).

| Liên từ | Các cách diễn đạt tương đương thường gặp |
|---|---|
| **And** | both ... and ...; although ... yet ...; not only ... but also ... |
| **Or** | either ... or ... |
| **If ... then ...** | suppose ... then ...; a sufficient condition for ... is ...; a necessary condition for ... is ... |
| **Not** | isn't, doesn't, hardly ... |

### 1.3 Hằng mệnh đề, Biến mệnh đề & Chân trị
* **Hằng mệnh đề:** Ký hiệu bằng chữ in hoa ($A, B, C, P, Q, \dots$).
* **Biến mệnh đề:** Ký hiệu bằng chữ in thường ($p, q, r, t, x, y, \dots$).
* **Chân trị (Truth value):** Đúng (`1` / `True` / `T`) và Sai (`0` / `False` / `F`).

---

## 2. Propositional Operations (Các phép toán mệnh đề)

### 2.1 Bảng tổng hợp 5 phép toán cơ bản

| Tiếng Việt | Tiếng Anh | Ký hiệu | Tên gọi | Quy tắc nhớ nhanh |
|---|---|---|---|---|
| Không | Not | $\neg p$ | Negation (Phủ định) | Đảo ngược chân trị của $p$ |
| Và | And | $p \land q$ | Conjunction (Hội) | Chỉ đúng (`1`) khi **cả hai** cùng đúng |
| Hoặc | Or | $p \lor q$ | Disjunction (Tuyển) | Chỉ sai (`0`) khi **cả hai** cùng sai |
| Nếu ... thì ... | If ... then ... | $p \rightarrow q$ | Implication (Kéo theo) | Chỉ sai (`0`) khi **$p$ đúng và $q$ sai** |
| Khi và chỉ khi | If and only if | $p \leftrightarrow q$ | Biconditional (Tương đương) | Đúng (`1`) khi $p$ và $q$ **cùng chân trị** |

### 2.2 Bảng chân trị tổng hợp

| $p$ | $q$ | $\neg p$ | $p \land q$ | $p \lor q$ | $p \rightarrow q$ | $p \leftrightarrow q$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 0 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 1 | 1 | 1 | 1 |

> **Lưu ý lập trình:** Phủ định của điều kiện `x > 0` là `x <= 0` (không phải `x < 0`). Trong phép kéo theo $p \rightarrow q$, nếu giả thiết $p$ sai (`0`) thì mệnh đề $p \rightarrow q$ luôn đúng (`1`).

---

## 3. Laws of Logic (Các quy luật logic)

Bảng 10 quy luật tương đương logic cơ bản dùng để biến đổi và rút gọn biểu thức:

| Tên quy luật (Law name) | Biểu thức tương đương |
|---|---|
| **Domination (Luật nuốt)** | $p \lor 1 \Leftrightarrow 1$ ; $\quad p \land 0 \Leftrightarrow 0$ |
| **Identity (Luật đồng nhất)** | $p \land 1 \Leftrightarrow p$ ; $\quad p \lor 0 \Leftrightarrow p$ |
| **Idempotent (Luật lũy đẳng)** | $p \land p \Leftrightarrow p$ ; $\quad p \lor p \Leftrightarrow p$ |
| **Double negation (Phủ định kép)** | $\neg(\neg p) \Leftrightarrow p$ |
| **Complement (Luật bù)** | $p \land \neg p \Leftrightarrow 0$ ; $\quad p \lor \neg p \Leftrightarrow 1$ |
| **Commutative (Giao hoán)** | $p \lor q \Leftrightarrow q \lor p$ ; $\quad p \land q \Leftrightarrow q \land p$ |
| **Associative (Kết hợp)** | $p \lor (q \lor r) \Leftrightarrow (p \lor q) \lor r$ ; $\quad p \land (q \land r) \Leftrightarrow (p \land q) \land r$ |
| **Distributive (Phân phối)** | $p \land (q \lor r) \Leftrightarrow (p \land q) \lor (p \land r)$ ; $\quad p \lor (q \land r) \Leftrightarrow (p \lor q) \land (p \lor r)$ |
| **De Morgan** | $\neg(p \land q) \Leftrightarrow \neg p \lor \neg q$ ; $\quad \neg(p \lor q) \Leftrightarrow \neg p \land \neg q$ |
| **Implication law (Luật kéo theo)** | $p \rightarrow q \Leftrightarrow \neg p \lor q$ |

---

## 4. Propositional Expressions (Biểu thức mệnh đề)

* **Hằng đúng (Tautology):** Biểu thức $E$ luôn nhận giá trị `1` với mọi bộ giá trị của các biến (Ví dụ: $p \lor \neg p \Leftrightarrow 1$).
* **Hằng sai / Mâu thuẫn (Contradiction):** Biểu thức $E$ luôn nhận giá trị `0` với mọi bộ giá trị của các biến (Ví dụ: $p \land \neg p \Leftrightarrow 0$).
* **Tương đương logic ($E \Leftrightarrow F$):** Hai biểu thức có cùng bảng chân trị trong mọi trường hợp.
* **Hệ quả logic ($E \Rightarrow F$):** Khi biểu thức $E \rightarrow F$ là một hằng đúng.
* **Quy tắc thay thế tương đương:** Nếu $F \Leftrightarrow F'$, ta có thể thay thế $F$ bằng $F'$ bên trong bất kỳ biểu thức $E$ nào chứa $F$. Khi rút gọn biểu thức, cần ghi rõ tên quy luật đã áp dụng ở mỗi bước.

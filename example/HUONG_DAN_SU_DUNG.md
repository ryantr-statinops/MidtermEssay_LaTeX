# HƯỚNG DẪN SỬ DỤNG TEMPLATE TIỂU LUẬN LATEX

## Giới thiệu
Template này được thiết kế để viết tiểu luận khoa học bằng LaTeX cho sinh viên Trường Đại học Tôn Đức Thắng. Template hỗ trợ định dạng cho các bài báo toán học và khoa học kỹ thuật.

## Cấu trúc file

```
template_tieu_luan.tex
├── Trang bìa
├── Lời cam kết
├── Nội dung chính
│   ├── Introduction
│   ├── Preliminaries
│   ├── Main Results
│   ├── Examples and Applications
│   └── Conclusion
└── Tài liệu tham khảo
```

## Hướng dẫn sử dụng

### 1. Thay đổi thông tin trang bìa

Tìm phần `TRANG BÌA` và thay đổi các thông tin sau:

```latex
Năm học: [Năm học]              → Ví dụ: 2025 - 2026
Học kỳ: [Số học kỳ]             → Ví dụ: 2
Môn học: [Tên môn học]          → Ví dụ: Soạn thảo tài liệu khoa học với LaTeX
Mã môn học: [Mã môn]            → Ví dụ: C02045
Họ và tên sinh viên: [Họ và tên] → Ví dụ: Nguyễn Văn A
MSSV: [Mã số sinh viên]         → Ví dụ: C2400001
Mã đề: [Mã đề]                  → Ví dụ: 102
Giảng viên: [Tên giảng viên]    → Ví dụ: TS. Nguyễn Văn B
```

### 2. Thay đổi thông tin lời cam kết

Tìm phần `LỜI CAM KẾT` và điền thông tin:

```latex
– Tiểu luận này được biên soạn bằng LaTeX dựa trên tài liệu sau:
\begin{itemize}
    \item Tiêu đề: [Tiêu đề bài báo gốc]
    \item Tác giả: [Tên các tác giả]
    \item Nguồn: [Tên tạp chí, năm xuất bản, số trang]
\end{itemize}
```

### 3. Thay đổi tiêu đề và tác giả bài báo

Tìm phần `TITLE FORMATTING`:

```latex
\title{[Tiêu đề bài báo của bạn]\textsuperscript{\ding{73}}}

\author{[Tên tác giả 1]\textsuperscript{\protect\hyperlink{aff:a}{a}}, 
    [Tên tác giả 2]\textsuperscript{\protect\hyperlink{aff:b}{b},\protect\hyperlink{cor:star}{*}}}
```

Và cập nhật thông tin affiliation:

```latex
\noindent {\footnotesize \textbf{\hypertarget{aff:a}{$^{a}$}} \textit{[Địa chỉ tổ chức 1]}}\\
\noindent {\footnotesize \textbf{\hypertarget{aff:b}{$^{b}$}} \textit{[Địa chỉ tổ chức 2]}}
```

### 4. Cập nhật header

Tìm phần `HEADER AND FOOTER SETUP` và thay đổi:

```latex
\fancyhead[CO]{\scriptsize\itshape [Tên tác giả] / [Tên tạp chí] [Số] ([Năm]) [Trang]}
```

Ví dụ:
```latex
\fancyhead[CO]{\scriptsize\itshape N. Van A, N. Van B / Applied Mathematics 24 (2025) 1--10}
```

### 5. Viết nội dung

#### 5.1. Công thức toán học

**Công thức inline (trong dòng):**
```latex
Theo định lý Pythagore: $a^2 + b^2 = c^2$
```

**Công thức display (độc lập):**
```latex
\begin{equation}\label{eq:pythagorean}
    a^2 + b^2 = c^2
\end{equation}
```

**Tham chiếu công thức:**
```latex
Từ công thức \eqref{eq:pythagorean}, ta có...
```

#### 5.2. Định nghĩa, định lý, bổ đề

**Định nghĩa:**
```latex
\begin{definition}\label{def:continuous}
    Hàm số $f$ được gọi là liên tục tại $x_0$ nếu...
\end{definition}
```

**Định lý:**
```latex
\begin{theorem}\label{thm:main}
    Với mọi $x, y \in \mathbb{R}$, ta có...
\end{theorem}
```

**Bổ đề:**
```latex
\begin{lemma}\label{lem:helper}
    Nếu $a > b$ thì...
\end{lemma}
```

**Chứng minh:**
```latex
\begin{proof}
    [Nội dung chứng minh]
\end{proof}
```

#### 5.3. Hệ thống phương trình

```latex
\begin{equation}\label{eq:system}
    \begin{cases}
        x + y = 5 \\
        2x - y = 1
    \end{cases}
\end{equation}
```

#### 5.4. Ma trận

```latex
\begin{equation}
    A = \begin{pmatrix}
        1 & 2 & 3 \\
        4 & 5 & 6 \\
        7 & 8 & 9
    \end{pmatrix}
\end{equation}
```

### 6. Tài liệu tham khảo

Thêm tài liệu tham khảo trong phần `thebibliography`:

```latex
\begin{thebibliography}{99}
    \small
    
    \bibitem{ref1} Tác giả A, Tác giả B, Tiêu đề bài báo, 
    Tên tạp chí \textbf{25} (3) (2024) 123--145. \doi{10.1234/example}
    
    \bibitem{ref2} Tác giả C, Tiêu đề sách, 
    Nhà xuất bản ABC, 2023.
    
\end{thebibliography}
```

**Tham chiếu trong văn bản:**
```latex
Theo nghiên cứu của Smith \cite{ref1}...
Nhiều tác giả đã nghiên cứu vấn đề này [1, 2, 3]...
```

## Các lệnh LaTeX hữu ích

### Ký hiệu toán học thường dùng

| Ký hiệu | Code LaTeX |
|---------|------------|
| ∀ | `\forall` |
| ∃ | `\exists` |
| ∈ | `\in` |
| ⊂ | `\subset` |
| ∪ | `\cup` |
| ∩ | `\cap` |
| ≤ | `\leq` |
| ≥ | `\geq` |
| ≠ | `\neq` |
| ∞ | `\infty` |
| → | `\to` hoặc `\rightarrow` |
| ⇒ | `\Rightarrow` |
| ± | `\pm` |

### Tập hợp số

| Tập hợp | Code LaTeX |
|---------|------------|
| ℕ | `\mathbb{N}` |
| ℤ | `\mathbb{Z}` |
| ℚ | `\mathbb{Q}` |
| ℝ | `\mathbb{R}` |
| ℂ | `\mathbb{C}` |

### Chữ Hy Lạp

| Chữ thường | Code | Chữ hoa | Code |
|------------|------|---------|------|
| α | `\alpha` | Γ | `\Gamma` |
| β | `\beta` | Δ | `\Delta` |
| γ | `\gamma` | Θ | `\Theta` |
| δ | `\delta` | Λ | `\Lambda` |
| ε | `\epsilon` | Π | `\Pi` |
| θ | `\theta` | Σ | `\Sigma` |
| λ | `\lambda` | Φ | `\Phi` |
| μ | `\mu` | Ω | `\Omega` |

## Biên dịch file LaTeX

### Sử dụng Overleaf (Khuyến nghị)
1. Truy cập https://www.overleaf.com
2. Tạo tài khoản miễn phí
3. Upload file `.tex` này
4. Nhấn nút "Recompile" để xem kết quả

### Sử dụng LaTeX cục bộ
```bash
# Cài đặt TeX Live (Linux/Mac)
# Hoặc MiKTeX (Windows)

# Biên dịch
pdflatex template_tieu_luan.tex
pdflatex template_tieu_luan.tex  # Chạy 2 lần để cập nhật tham chiếu
```

## Lưu ý quan trọng

1. **Luôn chạy pdflatex 2 lần** để cập nhật đúng các tham chiếu và số trang
2. **Sao lưu file thường xuyên** trong quá trình viết
3. **Kiểm tra lỗi biên dịch** trong phần log nếu file không compile được
4. **Sử dụng UTF-8 encoding** cho file `.tex` để hiển thị đúng tiếng Việt
5. **Đặt tên file và label có ý nghĩa** để dễ quản lý

## Xử lý lỗi thường gặp

### Lỗi: Không hiển thị được tiếng Việt
- Đảm bảo file được lưu với encoding UTF-8
- Kiểm tra đã có dòng `\usepackage[utf8]{vietnam}`

### Lỗi: Tham chiếu hiển thị dấu ??
- Chạy pdflatex 2 lần liên tiếp

### Lỗi: Công thức không biên dịch được
- Kiểm tra đã đóng mở ngoặc `$...$` đúng chưa
- Kiểm tra các ký hiệu đặc biệt cần escape: `\$`, `\%`, `\&`, `\_`

## Tài nguyên học LaTeX

- **Overleaf Documentation**: https://www.overleaf.com/learn
- **LaTeX Wikibook**: https://en.wikibooks.org/wiki/LaTeX
- **Detexify**: http://detexify.kirelabs.org/classify.html (tìm ký hiệu LaTeX bằng cách vẽ)
- **LaTeX Math Symbols**: https://oeis.org/wiki/List_of_LaTeX_mathematical_symbols

## Liên hệ và hỗ trợ

Nếu có thắc mắc về template, vui lòng liên hệ giảng viên hướng dẫn hoặc tham khảo tài liệu LaTeX online.

---

**Chúc bạn hoàn thành tốt tiểu luận!** 📚✨

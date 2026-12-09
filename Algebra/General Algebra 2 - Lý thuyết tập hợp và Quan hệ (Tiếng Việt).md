# General Algebra 2 — Lý thuyết tập hợp và Quan hệ

> **Đại số VGU · Ôn tập thi cuối kỳ · Bản dịch tiếng Việt**
>
> Nguồn: *General Algebra 2.pdf*, gồm 71 trang PDF (các slide gốc 232–302). Số trang được ghi bên dưới là số trang PDF. Các lời giải, ví dụ bổ sung, sơ đồ và phần chứng minh chi tiết là nội dung hỗ trợ học tập. Những điểm không nhất quán trong tài liệu gốc được chỉ rõ thay vì âm thầm sao chép.

**Cấu trúc:** 45 module · 45 ví dụ giải mẫu · 90 bài tập thực hành. Hãy đọc bảng lý thuyết, nghiên cứu ví dụ giải mẫu, tự làm hai bài tập rồi mới mở phần đáp án.

**Ký hiệu:** [101;010] biểu diễn ma trận có các hàng lần lượt là 1 0 1 và 0 1 0. Số mũ c biểu thị phần bù, ∖ biểu thị hiệu hai tập hợp, và ⊙ là phép nhân ma trận Boolean.

## Mục lục

- [01 — Tập hợp, quan hệ thuộc và tính bằng nhau](#module-01-tập-hợp-quan-hệ-thuộc-và-tính-bằng-nhau)
- [02 — Tập con và lực lượng](#module-02-tập-con-và-lực-lượng)
- [03 — Ký hiệu xây dựng tập hợp và tập vô hạn](#module-03-ký-hiệu-xây-dựng-tập-hợp-và-tập-vô-hạn)
- [04 — Phần bù](#module-04-phần-bù)
- [05 — Hợp](#module-05-hợp)
- [06 — Giao và các tập rời nhau](#module-06-giao-và-các-tập-rời-nhau)
- [07 — Hiệu và hiệu đối xứng](#module-07-hiệu-và-hiệu-đối-xứng)
- [08 — Tích Descartes](#module-08-tích-descartes)
- [09 — Biểu diễn tập hợp trong máy tính](#module-09-biểu-diễn-tập-hợp-trong-máy-tính)
- [10 — Tập lũy thừa và đếm nhị phân](#module-10-tập-lũy-thừa-và-đếm-nhị-phân)
- [11 — Quan hệ hai ngôi](#module-11-quan-hệ-hai-ngôi)
- [12 — Quan hệ phản xạ](#module-12-quan-hệ-phản-xạ)
- [13 — Quan hệ đối xứng](#module-13-quan-hệ-đối-xứng)
- [14 — Quan hệ phản đối xứng](#module-14-quan-hệ-phản-đối-xứng)
- [15 — Quan hệ bắc cầu](#module-15-quan-hệ-bắc-cầu)
- [16 — Quan hệ tương đương: kiểm tra tính chất](#module-16-quan-hệ-tương-đương-kiểm-tra-tính-chất)
- [17 — Biểu diễn bằng đồ thị có hướng](#module-17-biểu-diễn-bằng-đồ-thị-có-hướng)
- [18 — Các phép toán trên ma trận 0–1](#module-18-các-phép-toán-trên-ma-trận-0–1)
- [19 — Tích ma trận Boolean](#module-19-tích-ma-trận-boolean)
- [20 — Lũy thừa ma trận Boolean](#module-20-lũy-thừa-ma-trận-boolean)
- [21 — Kết hợp các quan hệ: phép toán tập hợp và quan hệ nghịch đảo](#module-21-kết-hợp-các-quan-hệ-phép-toán-tập-hợp-và-quan-hệ-nghịch-đảo)
- [22 — Hợp thành các quan hệ](#module-22-hợp-thành-các-quan-hệ)
- [23 — Ma trận biểu diễn quan hệ](#module-23-ma-trận-biểu-diễn-quan-hệ)
- [24 — Phép toán quan hệ thông qua ma trận Boolean](#module-24-phép-toán-quan-hệ-thông-qua-ma-trận-boolean)
- [25 — Kiểm tra tính chất quan hệ từ ma trận](#module-25-kiểm-tra-tính-chất-quan-hệ-từ-ma-trận)
- [26 — Đếm số quan hệ có các tính chất](#module-26-đếm-số-quan-hệ-có-các-tính-chất)
- [27 — Phân hoạch của một tập hợp](#module-27-phân-hoạch-của-một-tập-hợp)
- [28 — Tìm các lớp tương đương](#module-28-tìm-các-lớp-tương-đương)
- [29 — Xây dựng quan hệ tương đương từ một phân hoạch](#module-29-xây-dựng-quan-hệ-tương-đương-từ-một-phân-hoạch)
- [30 — Đếm số quan hệ tương đương](#module-30-đếm-số-quan-hệ-tương-đương)
- [31 — Bao đóng phản xạ](#module-31-bao-đóng-phản-xạ)
- [32 — Bao đóng đối xứng](#module-32-bao-đóng-đối-xứng)
- [33 — Tính phản đối xứng và lưu ý về bao đóng](#module-33-tính-phản-đối-xứng-và-lưu-ý-về-bao-đóng)
- [34 — Bao đóng bắc cầu và tính liên thông](#module-34-bao-đóng-bắc-cầu-và-tính-liên-thông)
- [35 — Bao đóng bắc cầu bằng lũy thừa Boolean](#module-35-bao-đóng-bắc-cầu-bằng-lũy-thừa-boolean)
- [36 — Thuật toán Warshall](#module-36-thuật-toán-warshall)
- [37 — Thứ tự bộ phận và tập có thứ tự bộ phận](#module-37-thứ-tự-bộ-phận-và-tập-có-thứ-tự-bộ-phận)
- [38 — Các phần tử so sánh được và thứ tự toàn phần](#module-38-các-phần-tử-so-sánh-được-và-thứ-tự-toàn-phần)
- [39 — Thứ tự từ điển trên tích Descartes](#module-39-thứ-tự-từ-điển-trên-tích-descartes)
- [40 — Biểu đồ Hasse và quan hệ phủ](#module-40-biểu-đồ-hasse-và-quan-hệ-phủ)
- [41 — Quan hệ n-ngôi và bản ghi cơ sở dữ liệu](#module-41-quan-hệ-n-ngôi-và-bản-ghi-cơ-sở-dữ-liệu)
- [42 — Khóa chính và khóa ghép](#module-42-khóa-chính-và-khóa-ghép)
- [43 — Toán tử chọn](#module-43-toán-tử-chọn)
- [44 — Toán tử chiếu](#module-44-toán-tử-chiếu)
- [45 — Toán tử kết nối](#module-45-toán-tử-kết-nối)

---

## Module 01: Tập hợp, quan hệ thuộc và tính bằng nhau

*Nguồn: PDF trang 2–4.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Tập hợp (Set)** | Một tập hợp các đối tượng (phần tử); viết bên trong dấu ngoặc nhọn { }. |
| **Quan hệ thuộc (Membership)** | x ∈ A nghĩa là x là một phần tử của A; x ∉ A nghĩa là x không thuộc A. |
| **Hai tập hợp bằng nhau (Equality)** | A = B khi và chỉ khi chúng có cùng các phần tử. Thứ tự và số lần lặp lại không quan trọng. |
| **Phần tử (Elements)** | Các đối tượng có thể thuộc nhiều kiểu khác nhau, bao gồm cả những tập hợp khác. |
| **Tập rỗng (Empty set)** | ∅ = {}; không có phần tử nào. Tập {∅} có một phần tử. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Cho A = {3,1,3,{2}}, B = {{2},1,3}. Hãy xác định hai tập hợp có bằng nhau không và kiểm tra 2 có thuộc tập hợp hay không.

**Lời giải:** Loại bỏ phần tử lặp và bỏ qua thứ tự: A = B = {1,3,{2}}. Tập {2} là một phần tử, nhưng số 2 không phải là phần tử. Do đó {2} ∈ A và 2 ∉ A.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Hai tập hợp {a,b,a} và {b,a} có bằng nhau không?

**Bài 2 — Trung bình:** Với C = {∅,4,{5}}, hãy xác định ∅, 5 và {5} có thuộc C hay không.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Có, cả hai đều chứa a và b.
2. ∅ ∈ C; 5 ∉ C; {5} ∈ C.

</details>

---

## Module 02: Tập con và lực lượng

*Nguồn: PDF trang 4–5.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Tập con (Subset)** | A ⊆ B khi và chỉ khi mọi phần tử của A đều thuộc B. |
| **Tập con thực sự (Proper subset)** | A ⊂ B (ký hiệu trong slide) khi và chỉ khi A ⊆ B và A ≠ B. |
| **Kiểm tra hai tập hợp bằng nhau** | A = B khi và chỉ khi A ⊆ B và B ⊆ A. |
| **Tập rỗng là tập con** | ∅ ⊆ A với mọi tập hợp A. |
| **Lực lượng (Cardinality)** | Với tập hữu hạn A, |A| đếm số phần tử khác nhau. Không nhầm ∈ với ⊆. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Cho A = {1,2}, B = {1,2,3}. Hãy tìm quan hệ tập con và lực lượng của hai tập hợp.

**Lời giải:** Mọi phần tử của A đều thuộc B, và 3 ∈ B nhưng 3 ∉ A. Vì vậy A ⊂ B, B ⊄ A, |A|=2 và |B|=3. Ngoài ra, ∅ ⊆ A.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Với A={1,1,2}, B={2,1}, hãy xác định A⊆B, A⊂B và |A|.

**Bài 2 — Trung bình:** Với C={1,{2},3}, hãy kiểm tra {2}⊆C, {2}∈C và |C|.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Đúng; sai; 2.
2. Sai; đúng; 3.

</details>

---

## Module 03: Ký hiệu xây dựng tập hợp và tập vô hạn

*Nguồn: PDF trang 6.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Dạng liệt kê (Roster form)** | Liệt kê các phần tử bên trong dấu ngoặc nhọn; dùng dấu ba chấm cho một quy luật vô hạn rõ ràng. |
| **Số tự nhiên (Natural numbers)** | Slide sử dụng ℕ = {0,1,2,…}. ℕ* ký hiệu các số tự nhiên dương. |
| **Dạng xây dựng tập hợp (Set-builder form)** | {x : x thuộc một miền xác định và thỏa mãn các điều kiện đã nêu}. |
| **Cách sử dụng** | Biểu diễn tập vô hạn hoặc tập được xác định bằng một quy tắc; phải bao gồm tất cả và chỉ những phần tử thỏa mãn quy tắc. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Viết tập hợp các số tự nhiên lẻ bằng cả hai dạng.

**Lời giải:** Số tự nhiên lẻ là số không chia hết cho 2. Dạng xây dựng tập hợp: {x ∈ ℕ : x không chia hết cho 2}; dạng liệt kê: {1,3,5,7,…}.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Liệt kê {x ∈ ℕ : x < 6 và x là số chẵn}.

**Bài 2 — Trung bình:** Viết {3,6,9,12,…} dưới dạng xây dựng tập hợp.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. {0,2,4}.
2. {3k : k ∈ ℕ*}.

</details>

---

## Module 04: Phần bù

*Nguồn: PDF trang 7, 11.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Tập vũ trụ (Universal set)** | U chứa tất cả đối tượng đang được xét; A ⊆ U. |
| **Phần bù (Complement)** | Aᶜ = U ∖ A = {x ∈ U : x ∉ A}. |
| **Biểu đồ Venn** | Tô toàn bộ phần của U nằm ngoài hình tròn A, bao gồm cả các phần của tập khác nhưng nằm ngoài A. |
| **Các phép kiểm tra (bổ sung)** | A ∪ Aᶜ = U; A ∩ Aᶜ = ∅; kết quả phụ thuộc vào U. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Cho U={1,2,3,4,5}, A={2,4}. Tính Aᶜ.

**Lời giải:** Kiểm tra từng phần tử của U. Loại bỏ 2 và 4, ta còn Aᶜ={1,3,5}.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** U={a,b,c,d}, A={b,c}. Tìm Aᶜ.

**Bài 2 — Trung bình:** U={0,1,2,3,4,5,6}, A={x∈U : x là số lẻ}. Tìm Aᶜ.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. {a,d}.
2. {0,2,4,6}.

</details>

---

## Module 05: Hợp

*Nguồn: PDF trang 8, 11.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Định nghĩa (Union)** | A ∪ B = {x : x ∈ A hoặc x ∈ B}. |
| **Phép HOẶC bao hàm (Inclusive OR)** | Lấy các phần tử thuộc một trong hai tập hoặc thuộc cả hai tập, nhưng chỉ ghi một lần. |
| **Biểu đồ Venn** | Tô cả hai hình tròn, bao gồm cả phần giao nhau. |
| **Cách sử dụng** | Kết hợp các nhóm phần tử được phép hoặc được chọn. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Tìm {1,2,3} ∪ {3,4,5}.

**Lời giải:** Kết hợp các phần tử và loại bỏ phần tử 3 bị lặp: {1,2,3,4,5}.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Tìm {a,b} ∪ {b,c}.

**Bài 2 — Trung bình:** Tìm {1,3,5} ∪ {2,3,4} ∪ {4,6}.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. {a,b,c}.
2. {1,2,3,4,5,6}.

</details>

---

## Module 06: Giao và các tập rời nhau

*Nguồn: PDF trang 9–11.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Giao (Intersection)** | A ∩ B = {x : x ∈ A và x ∈ B}. |
| **Rời nhau (Disjoint)** | A và B rời nhau khi và chỉ khi A ∩ B = ∅. |
| **Biểu đồ Venn** | Chỉ tô phần giao nhau của hai hình tròn. |
| **Cách sử dụng** | Tìm các phần tử chung thỏa mãn đồng thời cả hai điều kiện. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Tìm {1,2,3} ∩ {3,4,5} và xác định hai tập hợp có rời nhau không.

**Lời giải:** Chỉ có 3 xuất hiện trong cả hai tập hợp. A ∩ B={3} ≠ ∅, do đó chúng không rời nhau.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Tìm {2,4,6} ∩ {1,3,5} và kiểm tra hai tập có rời nhau không.

**Bài 2 — Trung bình:** Tìm {1,2,3,4} ∩ {2,4,6} ∩ {4,5,6}.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. ∅; hai tập rời nhau.
2. {4}.

</details>

---

## Module 07: Hiệu và hiệu đối xứng

*Nguồn: PDF trang 10–11, 16.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Hiệu (Difference)** | A − B = A ∖ B = {x : x ∈ A và x ∉ B}. |
| **Thứ tự** | Nói chung A ∖ B khác B ∖ A. |
| **Hiệu đối xứng (Symmetric difference, bài tập trên slide)** | A ⊕ B = (A ∖ B) ∪ (B ∖ A): x chỉ thuộc đúng một trong hai tập. |
| **Biểu đồ Venn** | A ∖ B tô phần chỉ thuộc A; A ⊕ B tô cả hai phần không giao nhau. |

**Bảng tham chiếu các vùng trong biểu đồ Venn** (PDF nguồn trang 11; trình bày lại bằng văn bản)

| Vùng | A ∪ B | A ∩ B | A ∖ B | A ⊕ B | Aᶜ |
|---|---|---|---|---|---|
| Chỉ thuộc A | ✓ | — | ✓ | ✓ | — |
| Thuộc cả hai | ✓ | ✓ | — | — | — |
| Chỉ thuộc B | ✓ | — | — | ✓ | ✓ |
| Nằm ngoài cả hai | — | — | — | — | ✓ |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Với A={1,2,3}, B={3,4,5}, tìm A∖B, B∖A và A⊕B.

**Lời giải:** Loại bỏ phần tử chung 3 khỏi mỗi phía: A∖B={1,2}, B∖A={4,5}. Hợp hai tập này ta được A⊕B={1,2,4,5}.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** A={1,2}, B={2,3}. Tìm A∖B.

**Bài 2 — Trung bình:** A={a,b,c}, B={b,c,d}. Tìm A⊕B.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. {1}.
2. {a,d}.

</details>

---

## Module 08: Tích Descartes

*Nguồn: PDF trang 12–14.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Định nghĩa (Cartesian product)** | A × B = {(a,b) : a ∈ A và b ∈ B}. |
| **Cặp có thứ tự (Ordered pair)** | Tọa độ thứ nhất lấy từ A; tọa độ thứ hai lấy từ B. Thứ tự rất quan trọng. |
| **Lực lượng (Cardinality)** | Với các tập hữu hạn, |A × B|=|A|·|B| theo nguyên lý nhân. |
| **Tích nhiều tập** | ℝ × ℝ = ℝ² (mặt phẳng); ℝ × ℝ × ℝ = ℝ³ (không gian). |
| **Trường hợp đặc biệt (làm rõ)** | Với A,B không rỗng và khác nhau, A×B ≠ B×A; nếu một trong hai tập rỗng thì cả hai tích đều rỗng. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Tìm A×B với A={1,2,3}, B={a,b}.

**Lời giải:** Với mỗi tọa độ thứ nhất, chọn cả hai tọa độ thứ hai: {(1,a),(1,b),(2,a),(2,b),(3,a),(3,b)}. Lực lượng = 3·2 = 6.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Liệt kê {x,y}×{0,1}.

**Bài 2 — Trung bình:** Tìm lực lượng của A×B×C nếu |A|=2, |B|=3, |C|=4.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. {(x,0),(x,1),(y,0),(y,1)}.
2. 24.

</details>

---

## Module 09: Biểu diễn tập hợp trong máy tính

*Nguồn: PDF trang 15–16.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Chuỗi bit (Bit string)** | Cố định thứ tự U=(u₁,…,uₙ); bit thứ i bằng 1 khi và chỉ khi uᵢ∈A. |
| **Các phép toán** | Giao: AND; hợp: OR; hiệu đối xứng: XOR; phần bù: NOT. |
| **Thuật toán** | Với i=1,…,n, áp dụng toán tử Boolean thích hợp cho hai bit tương ứng. |
| **Độ phức tạp** | Với chuỗi đầu vào n bit, duyệt một lần: thời gian Θ(n), đầu ra có n bit, bộ nhớ phụ O(1) nếu không tính phần đầu ra (lời giải bổ sung cho bài tập trên slide). |

### 2. Ví dụ giải mẫu

**Câu hỏi:** U=(1,2,3,4,5,6,7,8), A={1,3,4,6}, B={1,3,4,5}. Tính giao, hợp và XOR bằng chuỗi bit.

**Lời giải:** A=10110100, B=10111000. AND=10110000 → {1,3,4}; OR=10111100 → {1,3,4,5,6}; XOR=00001100 → {5,6}.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** U=(1,2,3,4), A={1,4}, B={2,4}. Hãy mã hóa thành chuỗi bit và tìm AND.

**Bài 2 — Trung bình:** Với hai chuỗi 110010 và 101100, hãy tìm OR, XOR và độ phức tạp thời gian khi duyệt chuỗi.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. 1001, 0101; AND=0001 → {4}.
2. OR=111110; XOR=011110; Θ(n).

</details>

---

## Module 10: Tập lũy thừa và đếm nhị phân

*Nguồn: PDF trang 16, 57.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Tập lũy thừa (Power set)** | P(A) hoặc 2ᴬ là tập hợp chứa tất cả các tập con của A. |
| **Số phần tử** | Nếu |A|=n thì |P(A)|=2ⁿ. |
| **Chứng minh** | Mỗi phần tử có thể độc lập thuộc hoặc không thuộc một tập con (một bit). Chính xác 2ⁿ chuỗi bit khác nhau tương ứng một-một với các tập con. |
| **Trường hợp đặc biệt** | P(∅)={∅}; số phần tử là 2⁰=1. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Liệt kê P({a,b}) và chứng minh số phần tử bằng cách dùng chuỗi bit.

**Lời giải:** 00→∅, 01→{b}, 10→{a}, 11→{a,b}. Mỗi tập con xuất hiện đúng một lần, do đó |P(A)|=4=2².

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Liệt kê P({x}).

**Bài 2 — Trung bình:** Một tập có 5 phần tử có bao nhiêu tập con? Có bao nhiêu tập con chứa một phần tử cố định?

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. {∅,{x}}.
2. Tổng cộng 32 tập con; có 16 tập con chứa phần tử cố định vì bốn bit còn lại có thể chọn tự do.

</details>

---

## Module 11: Quan hệ hai ngôi

*Nguồn: PDF trang 17–20.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Quan hệ từ A đến B** | Bất kỳ tập con nào R ⊆ A×B. |
| **Quan hệ trên A** | R ⊆ A²=A×A; viết a R b khi (a,b)∈R. |
| **Ví dụ** | Thứ tự ≤ trên số thực; quan hệ sinh viên–điểm; đồng dư modulo n trên ℤ; quan hệ chia hết a chia b. |
| **Đồng dư (Congruence)** | a≡b mod n nghĩa là n chia hết a−b (n là số nguyên dương). |
| **Tính chia hết (Divisibility)** | a chia hết b nếu b=ak với một số nguyên k (sử dụng ước dương khi được yêu cầu). |
| **Đếm số quan hệ (bổ sung)** | Nếu |A|=m, |B|=n thì có mn cặp có thứ tự; mỗi tập con của các cặp này là một quan hệ, nên có 2^(mn) lựa chọn. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** A={1,2,3}. Liệt kê quan hệ R={(a,b)∈A² : a≤b}.

**Lời giải:** Với a=1: (1,1),(1,2),(1,3); với a=2: (2,2),(2,3); với a=3: (3,3). Sáu cặp này thuộc R.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** A={1,2,3,4}. Liệt kê các cặp mà a chia hết b.

**Bài 2 — Trung bình:** A={0,1,2,3}, định nghĩa aRb khi và chỉ khi a≡b mod 2. Liệt kê các cặp.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. (1,1),(1,2),(1,3),(1,4),(2,2),(2,4),(3,3),(4,4).
2. (0,0),(0,2),(2,0),(2,2),(1,1),(1,3),(3,1),(3,3).

</details>

---

## Module 12: Quan hệ phản xạ

*Nguồn: PDF trang 21, 25.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Định nghĩa (Reflexive)** | Quan hệ R trên A là phản xạ khi và chỉ khi (a,a)∈R với mọi a∈A. |
| **Cách kiểm tra** | Liệt kê các cặp trên đường chéo; thiếu dù chỉ một cặp thì không phản xạ. |
| **Ví dụ** | ≤ có tính phản xạ vì a≤a. |
| **Cảnh báo** | Có một vài cặp tự liên hệ là chưa đủ; phải xét toàn bộ tập nền A. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** A={1,2,3}, R={(1,1),(2,2),(1,3)}. R có phản xạ không?

**Lời giải:** Có (1,1) và (2,2), nhưng thiếu (3,3). Vì vậy R không phản xạ.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** A={a,b}, R={(a,a),(b,b)}. Quan hệ này có phản xạ không?

**Bài 2 — Trung bình:** Trên ℝ, quan hệ xRy khi và chỉ khi x+y=0 có phản xạ không?

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Có.
2. Không: chọn x=1 thì 1+1≠0.

</details>

---

## Module 13: Quan hệ đối xứng

*Nguồn: PDF trang 21, 25.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Định nghĩa (Symmetric)** | R đối xứng khi và chỉ khi (a,b)∈R suy ra (b,a)∈R. |
| **Cách kiểm tra** | Với mỗi cặp, kiểm tra xem cặp đảo ngược có tồn tại không. Các cặp tự liên hệ tự động thỏa mãn tính đối xứng. |
| **Ví dụ** | Có cùng ngày sinh là một quan hệ đối xứng. |
| **Cảnh báo** | Việc cả hai chiều đều không xuất hiện là được phép. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Trên A={1,2,3}, R={(1,2),(2,1),(3,3)}. Quan hệ có đối xứng không?

**Lời giải:** Cặp đảo ngược của (1,2) là (2,1), và cặp này có trong R; cặp đảo ngược của (3,3) chính là nó. Mọi cặp đều có cặp đảo ngược, nên R đối xứng.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Quan hệ {(1,2),(2,3)} trên {1,2,3} có đối xứng không?

**Bài 2 — Trung bình:** Trên ℝ, quan hệ xRy khi và chỉ khi x+y=0 có đối xứng không?

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Không; thiếu (2,1).
2. Có, vì x+y=y+x.

</details>

---

## Module 14: Quan hệ phản đối xứng

*Nguồn: PDF trang 22, 25.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Định nghĩa (Antisymmetric)** | Nếu cả (a,b) và (b,a) cùng thuộc R thì a=b. |
| **Cách kiểm tra tương đương** | Với a,b khác nhau, không thể đồng thời có cả hai chiều. |
| **Ví dụ** | ≤ và quan hệ bao hàm tập con là phản đối xứng. |
| **Cảnh báo** | Các vòng lặp tại một phần tử vẫn được phép. Đối xứng và phản đối xứng không phải hai tính chất đối lập; quan hệ đồng nhất có cả hai. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** A={1,2,3}, R={(1,1),(1,2),(2,1),(3,3)}. R có phản đối xứng không?

**Lời giải:** Cả (1,2) và (2,1) đều xuất hiện trong khi 1≠2, nên tính phản đối xứng không được thỏa mãn.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Quan hệ {(1,1),(1,2),(2,2)} trên {1,2} có phản đối xứng không?

**Bài 2 — Trung bình:** Quan hệ chia hết trên ℤ∖{0} có phản đối xứng không?

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Có; không có cặp hai chiều nào giữa hai phần tử khác nhau.
2. Không: 1 chia hết −1 và −1 chia hết 1, nhưng 1≠−1.

</details>

---

## Module 15: Quan hệ bắc cầu

*Nguồn: PDF trang 22, 25–26.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Định nghĩa (Transitive)** | Nếu (a,b)∈R và (b,c)∈R thì (a,c)∈R. |
| **Cách kiểm tra** | Tìm mọi chuỗi hai bước a→b→c; cặp trực tiếp a→c bắt buộc phải tồn tại. |
| **Lũy thừa quan hệ** | R²=R∘R gồm tất cả các cặp tạo thành từ hai bước. R bắc cầu khi và chỉ khi R²⊆R. |
| **Ví dụ** | Quan hệ tổ tiên là quan hệ bắc cầu. |
| **Cảnh báo** | Một chuỗi quay về điểm bắt đầu đòi hỏi phải có vòng lặp tại điểm đó. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** A={1,2,3}, R={(1,2),(2,3)}. R có bắc cầu không?

**Lời giải:** Chuỗi 1→2→3 yêu cầu phải có (1,3). Cặp này bị thiếu. R²={(1,3)} không phải tập con của R, nên R không bắc cầu.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Kiểm tra tính bắc cầu của {(1,2),(2,3),(1,3)}.

**Bài 2 — Trung bình:** Trên các số thực âm, định nghĩa aRb khi và chỉ khi a>2b. Kiểm tra tính bắc cầu.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Có; chuỗi hai bước duy nhất có cặp nối tắt cần thiết.
2. Không: a=−3,b=−2,c=−1.5 cho a>2b và b>2c, nhưng a=2c nên a>2c là sai.

</details>

---

## Module 16: Quan hệ tương đương — kiểm tra tính chất

*Nguồn: PDF trang 23–25, 27, 43.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Định nghĩa (Equivalence relation)** | Có đủ ba tính chất: phản xạ + đối xứng + bắc cầu. Không yêu cầu phản đối xứng. |
| **Phương pháp** | Chứng minh cả ba tính chất với các phần tử tùy ý; chỉ cần một phản ví dụ là đủ bác bỏ một tính chất. |
| **Ví dụ** | Cùng tuổi, cùng ngày sinh, cùng loài, cùng nơi sinh, cùng công suất hoặc đồng dư modulo m. |
| **Các lớp tương đương** | Một quan hệ tương đương nhóm các phần tử có liên hệ với nhau thành những lớp tương đương rời nhau. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Chứng minh quan hệ có cùng loài là một quan hệ tương đương trên tập các động vật trang trại.

**Lời giải:** Phản xạ: mỗi con vật có cùng loài với chính nó. Đối xứng: nếu x và y cùng loài thì y và x cũng cùng loài. Bắc cầu: nếu x cùng loài với y và y cùng loài với z thì x cùng loài với z. Do đó, mỗi loài tạo thành một lớp.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Chứng minh quan hệ có cùng ngày sinh là một quan hệ tương đương.

**Bài 2 — Trung bình:** Trên ℝ, kiểm tra quan hệ xRy khi và chỉ khi x+y=0 đối với cả bốn tính chất quan hệ.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Cả ba tính chất đều suy ra từ tính bằng nhau của ngày sinh.
2. Không phản xạ (x=1); đối xứng; không phản đối xứng (1,−1 và chiều ngược lại); không bắc cầu (1→−1→1 nhưng 1↛1).

</details>

---

## Module 17: Biểu diễn bằng đồ thị có hướng

*Nguồn: PDF trang 28–29.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Đỉnh và cạnh (Vertices and edges)** | Mỗi phần tử của A là một đỉnh; (a,b)∈R tạo một cạnh có hướng a→b. |
| **Phản xạ** | Mỗi đỉnh có một vòng lặp. |
| **Đối xứng** | Mỗi mũi tên đều có mũi tên ngược chiều. |
| **Phản đối xứng** | Không có hai đỉnh khác nhau có mũi tên theo cả hai chiều. |
| **Bắc cầu** | Mọi đường đi hai bước đều phải có một mũi tên trực tiếp, kể cả vòng lặp bắt buộc khi đường đi quay lại điểm xuất phát. |
| **Phương pháp** | Phải bao gồm cả các đỉnh cô lập; phân biệt hướng mũi tên với cạnh không có hướng. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Vẽ đồ thị có hướng của R={(1,3),(2,2),(1,4),(2,1),(3,1)} trên A={1,2,3,4}, sau đó kiểm tra các tính chất.

**Lời giải:** Các mũi tên được thể hiện bên dưới. Thiếu vòng lặp tại 1 ⇒ không phản xạ; có 1→4 nhưng không có 4→1 ⇒ không đối xứng; có 1↔3 ⇒ không phản đối xứng; có 1→3→1 nhưng không có 1→1 ⇒ không bắc cầu.

~~~mermaid
graph LR
  a((1)) --> c((3))
  c --> a
  a --> d((4))
  b((2)) --> b
  b --> a
~~~

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Vẽ đồ thị có hướng của {(1,1),(1,2),(2,2)} trên {1,2}; kiểm tra cả bốn tính chất.

**Bài 2 — Trung bình:** Chuyển đồ thị có các đỉnh a,b,c và các mũi tên a→b, b→a, b→c thành tập các cặp. Quan hệ có bắc cầu không?

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Có vòng lặp tại 1 và 2; mũi tên 1→2. Phản xạ, không đối xứng, phản đối xứng, bắc cầu.
2. {(a,b),(b,a),(b,c)}; không bắc cầu (chẳng hạn thiếu (a,a)).

</details>

---

## Module 18: Các phép toán trên ma trận 0–1

*Nguồn: PDF trang 30–31.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Định nghĩa** | Ma trận m×n mà các phần tử chỉ có thể là 0 hoặc 1. |
| **Ứng dụng** | Đồ thị, quan hệ, mạng, luồng mạng và điểm ảnh đen-trắng. |
| **Phép AND (Meet)** | A ∧ B: thực hiện AND theo từng phần tử tương ứng. |
| **Phép OR (Join)** | A ∨ B: thực hiện OR theo từng phần tử tương ứng. |
| **Hiệu đối xứng** | A ⊕ B: thực hiện XOR theo từng phần tử tương ứng. |
| **Phần bù** | Aᶜ: thay mỗi số 0 bằng 1 và mỗi số 1 bằng 0. |
| **Điều kiện** | Các phép toán theo từng phần tử yêu cầu hai ma trận có cùng kích thước. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Cho A=[101;010], B=[010;110]. Tìm meet, join, XOR và phần bù.

**Lời giải:** Ở đây [101;010] nghĩa là các hàng 1 0 1 và 0 1 0. Áp dụng toán tử cho các phần tử tương ứng: A∧B=[000;010]; A∨B=[111;110]; A⊕B=[111;100]; Aᶜ=[010;101].

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Với A=[10;11], B=[01;10], tìm A∧B.

**Bài 2 — Trung bình:** Với hai ma trận trên, tìm A∨B, A⊕B và Bᶜ.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. [00;10].
2. [11;11], [11;01], [10;01].

</details>

---

## Module 19: Tích ma trận Boolean

*Nguồn: PDF trang 32–33.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Kích thước** | A là ma trận m×n, B là ma trận n×p; A⊙B là ma trận m×p. |
| **Công thức** | cᵢⱼ = (aᵢ₁∧b₁ⱼ)∨…∨(aᵢₙ∧bₙⱼ). |
| **Phương pháp** | Lấy một hàng của A và một cột của B. Thực hiện AND các phần tử tương ứng, sau đó OR tất cả kết quả. |
| **Khác với phép nhân thông thường** | Dùng OR thay cho phép cộng số học; kết quả không bao giờ lớn hơn 1. |
| **Ứng dụng** | Tính hợp thành và khả năng đạt tới (reachability) của các quan hệ. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Tính A⊙B với A=[010;110] và B=[11;01;10].

**Lời giải:** c11=(0∧1)∨(1∧0)∨(0∧1)=0; c12=(0∧1)∨(1∧1)∨(0∧0)=1; c21=1; c22=(1∧1)∨(1∧1)∨(0∧0)=1. Kết quả [01;11].

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Tính [1 1] ⊙ [1;1].

**Bài 2 — Trung bình:** Tính [10;11] ⊙ [01;11].

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. [1], không phải [2].
2. [01;11].

</details>

---

## Module 20: Lũy thừa ma trận Boolean

*Nguồn: PDF trang 34–35.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Định nghĩa** | A phải là ma trận vuông. A^[r] là tích Boolean của r bản sao ma trận A. |
| **Trường hợp cơ sở** | A^[0]=Iₙ, ma trận đơn vị. |
| **Công thức truy hồi** | A^[r+1]=A^[r]⊙A. |
| **Cách sử dụng** | Nếu A là ma trận của một quan hệ, lũy thừa bậc r biểu diễn các đường đi có chính xác r cạnh. |
| **Cảnh báo** | Không dùng tích số học thông thường hoặc lũy thừa theo từng phần tử. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Cho A=[001;100;110]. Tính A^[2] và A^[3].

**Lời giải:** Tích Boolean theo hàng và cột cho A^[2]=[110;001;101]. Nhân kết quả này với A: A^[3]=[101;110;111]. Slide tiếp tục với A^[4]=[111;101;111] và A^[5]=[111;111;111].

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Với A=[01;10], tìm A^[2] và A^[3].

**Bài 2 — Trung bình:** Với A=[01;11], tìm A^[2] và A^[3].

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. A^[2]=I₂=[10;01]; A^[3]=A.
2. Cả hai đều bằng [11;11].

</details>

---

## Module 21: Kết hợp các quan hệ — phép toán tập hợp và quan hệ nghịch đảo

*Nguồn: PDF trang 36.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Hợp và giao** | R∪S và R∩S kết hợp các tập cặp; R,S phải có cùng tập nguồn và tập đích. |
| **Quan hệ XOR** | R⊕S: các cặp chỉ thuộc đúng một trong hai quan hệ. |
| **Hiệu** | R−S: các cặp thuộc R nhưng không thuộc S. |
| **Phần bù** | Rᶜ=(A×B)∖R. |
| **Nghịch đảo (Inverse)** | R⁻¹={(b,a):(a,b)∈R}; đi từ B đến A, đảo ngược từng cặp. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** A={1,2}, R={(1,1),(1,2)}, S={(1,2),(2,1)}. Tìm tất cả các phép toán cơ bản.

**Lời giải:** R∪S={(1,1),(1,2),(2,1)}; R∩S={(1,2)}; R⊕S={(1,1),(2,1)}; R−S={(1,1)}; Rᶜ={(2,1),(2,2)}; R⁻¹={(1,1),(2,1)}.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Tìm quan hệ nghịch đảo của {(a,1),(b,2)}.

**Bài 2 — Trung bình:** Trên A={1,2}, R={(1,2)}, S={(2,1)}. Tìm R⊕S và Rᶜ.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. {(1,a),(2,b)}.
2. {(1,2),(2,1)}; {(1,1),(2,1),(2,2)}.

</details>

---

## Module 22: Hợp thành các quan hệ

*Nguồn: PDF trang 36, 38.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Đầu vào** | R⊆A×B và S⊆B×C. |
| **Định nghĩa (Composition)** | S∘R={(a,c): tồn tại b∈B sao cho (a,b)∈R và (b,c)∈S}. |
| **Thứ tự thực hiện** | Đi theo R trước, sau đó theo S. A→B→C. |
| **Phương pháp** | Ghép tọa độ thứ hai của một cặp thuộc R với tọa độ thứ nhất của một cặp thuộc S; giữ lại tọa độ ngoài cùng. |
| **Lũy thừa quan hệ** | R²=R∘R khi quan hệ được xác định trên cùng một tập. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** R={(1,a),(2,a),(2,b)}, S={(a,x),(b,y)}. Tìm S∘R.

**Lời giải:** 1→a→x tạo (1,x); 2→a→x tạo (2,x); 2→b→y tạo (2,y). Do đó S∘R={(1,x),(2,x),(2,y)}.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** R={(1,2),(2,3)} trên {1,2,3}. Tìm R².

**Bài 2 — Trung bình:** R={(a,1),(a,2),(b,2)}, S={(1,x),(2,x),(2,y)}. Tìm S∘R.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. {(1,3)}.
2. {(a,x),(a,y),(b,x),(b,y)}.

</details>

---

## Module 23: Ma trận biểu diễn quan hệ

*Nguồn: PDF trang 37.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Định nghĩa** | Với các tập có thứ tự A=(a₁,…,aₘ), B=(b₁,…,bₙ), M_R là ma trận m×n. |
| **Phần tử ma trận** | mᵢⱼ=1 khi và chỉ khi (aᵢ,bⱼ)∈R; ngược lại bằng 0. |
| **Giải mã** | Đọc nhãn hàng trước, nhãn cột sau; mỗi số 1 tương ứng với một cặp. |
| **Đính chính nguồn** | Slide 268 liệt kê (kiwi,sour), vì vậy hàng kiwi phải là 100, không phải 010 như bản in. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Biểu diễn {(apple,sour),(orange,sweet),(apple,sweet),(kiwi,sour)} bằng các hàng (apple,orange,kiwi), các cột (sour,sweet,bitter).

**Lời giải:** Đánh dấu 1 tại bốn vị trí được liệt kê.

| | sour | sweet | bitter |
|---|---|---|---|
| apple | 1 | 1 | 0 |
| orange | 0 | 1 | 0 |
| kiwi | 1 | 0 | 0 |

Cách biểu diễn này tuân theo các cặp đã nêu thay vì hàng cuối không nhất quán trong slide.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Trên A=(1,2), tìm ma trận của {(1,2),(2,2)}.

**Bài 2 — Trung bình:** Giải mã [101;010] với nhãn hàng (a,b), nhãn cột (x,y,z).

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. [01;01].
2. {(a,x),(a,z),(b,y)}.

</details>

---

## Module 24: Phép toán quan hệ thông qua ma trận Boolean

*Nguồn: PDF trang 38.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Hợp, giao, hiệu đối xứng** | M_(R∪S)=M_R∨M_S; M_(R∩S)=M_R∧M_S; M_(R⊕S)=M_R⊕M_S. |
| **Phần bù và hiệu** | M_(Rᶜ)=(M_R)ᶜ; M_(R−S)=M_R∧(M_S)ᶜ (phép hiệu là nội dung bổ sung). |
| **Nghịch đảo** | M_(R⁻¹)=(M_R)ᵀ; hoán đổi miền hàng và miền cột. |
| **Hợp thành** | M_(S∘R)=M_R⊙M_S, với điều kiện miền trung gian khớp nhau. |
| **Lũy thừa** | M_(Rⁿ)=M_R^[n] đối với quan hệ trên cùng một tập. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** M_R=[01;00], M_S=[00;10] trên A=(1,2). Tính M_(S∘R) và M_(R⁻¹).

**Lời giải:** M_R⊙M_S=[10;00], biểu diễn (1,1) thông qua đường đi 1→2→1. Chuyển vị M_R để được [00;10], biểu diễn (2,1).

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Tìm ma trận hợp và giao của [10;01] và [01;10].

**Bài 2 — Trung bình:** M_R=[01;11]. Tìm ma trận quan hệ nghịch đảo và ma trận của R².

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. [11;11]; [00;00].
2. [01;11] (đối xứng); [11;11].

</details>

---

## Module 25: Kiểm tra tính chất quan hệ từ ma trận

*Nguồn: PDF trang 39.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Phản xạ** | Mọi phần tử trên đường chéo đều bằng 1. |
| **Đối xứng** | M=Mᵀ. |
| **Phản đối xứng** | Với i≠j, mᵢⱼ và mⱼᵢ không thể đồng thời bằng 1. |
| **Bắc cầu** | M⊙M≤M theo từng phần tử; không được có số 1 trong M^[2] tại vị trí tương ứng với số 0 trong M. |
| **Điều kiện** | Các phép kiểm tra này dành cho ma trận vuông biểu diễn quan hệ trên cùng một tập có thứ tự. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Kiểm tra M=[110;110;001].

**Lời giải:** Các phần tử đường chéo đều bằng 1: phản xạ. M=Mᵀ: đối xứng. m12=m21=1: không phản đối xứng. Bình phương Boolean bằng M: bắc cầu. Đây là một quan hệ tương đương.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Kiểm tra [110;001;010].

**Bài 2 — Trung bình:** Kiểm tra [101;010;101].

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Không phản xạ, không đối xứng, không phản đối xứng (2↔3), không bắc cầu (1→2→3 nhưng không có 1→3).
2. Phản xạ, đối xứng, không phản đối xứng (1↔3), bắc cầu.

</details>

---

## Module 26: Đếm số quan hệ có các tính chất

*Nguồn: PDF trang 40.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Tất cả các quan hệ** | Một tập có n phần tử có n² cặp có thứ tự có thể có; số quan hệ là 2^(n²). |
| **Phản xạ** | n bit đường chéo được cố định bằng 1; có 2^(n²−n) lựa chọn. |
| **Đối xứng** | Có n bit đường chéo độc lập và n(n−1)/2 lựa chọn độc lập cho các cặp ngoài đường chéo: 2^[n(n+1)/2]. |
| **Vừa phản xạ vừa đối xứng** | Đường chéo được cố định; có 2^[n(n−1)/2] lựa chọn. |
| **Cơ sở** | Các công thức này giải bài đếm trên slide 271; mỗi bit độc lập có hai lựa chọn. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Với n=3, đếm số quan hệ phản xạ, đối xứng và vừa phản xạ vừa đối xứng.

**Lời giải:** Có 6 phần tử ngoài đường chéo và 3 cặp ngoài đường chéo không phân biệt thứ tự. Phản xạ: 2⁶=64. Đối xứng: 2^(3+3)=64. Cả hai tính chất: 2³=8.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Với n=2, đếm tất cả quan hệ và số quan hệ phản xạ.

**Bài 2 — Trung bình:** Với n=4, đếm số quan hệ đối xứng và số quan hệ vừa phản xạ vừa đối xứng.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. 16; 4.
2. 1024; 64.

</details>

---

## Module 27: Phân hoạch của một tập hợp

*Nguồn: PDF trang 41–42.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Định nghĩa (Partition)** | Một phân hoạch gồm các khối không rỗng A₁,…,Aₙ. |
| **Bao phủ** | A₁∪…∪Aₙ=A. |
| **Rời nhau** | Aᵢ∩Aⱼ=∅ khi i≠j. |
| **Diễn giải** | Mỗi phần tử thuộc chính xác một khối. |
| **Ví dụ từ nguồn** | Số hữu tỉ và số vô tỉ phân hoạch ℝ. Các số nguyên dương/âm bỏ sót số không và các số không nguyên; các số nguyên không dương/không âm giao nhau tại 0 và bỏ sót các số không nguyên; các khoảng [n,n+1] giao nhau tại điểm đầu mút; các khoảng (n,n+1) bỏ sót số nguyên. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** {{1,3},{2},{4,5}} có phải là một phân hoạch của {1,2,3,4,5} không?

**Lời giải:** Cả ba khối đều không rỗng, hợp của chúng là toàn bộ tập hợp và không có hai khối nào giao nhau. Vì vậy, đây là một phân hoạch.

~~~text
A = [ {1,3} | {2} | {4,5} ]
       khối 1   khối 2   khối 3
~~~

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** {{1,2},{2,3}} có phải là phân hoạch của {1,2,3} không?

**Bài 2 — Trung bình:** Các khoảng [n,n+1) với mọi n∈ℤ có phân hoạch ℝ không?

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Không; hai khối giao nhau tại 2.
2. Có; mỗi số thực thuộc chính xác một khoảng nửa kín như vậy.

</details>

---

## Module 28: Tìm các lớp tương đương

*Nguồn: PDF trang 43–45.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Lớp của a (Class of a)** | [a]={x∈A : aRx}. |
| **Định lý** | Với một quan hệ tương đương, các lớp tương đương phân hoạch A; các phần tử trong cùng một lớp có liên hệ với nhau, các lớp khác nhau không giao nhau. |
| **Quy trình hữu hạn** | Chọn một phần tử chưa được phân lớp, tập hợp tất cả phần tử có liên hệ với nó, sau đó lặp lại cho đến khi bao phủ A. |
| **Modulo m** | Các lớp là [0],…,[m−1], gồm những số nguyên có cùng số dư khi chia cho m. |
| **Góc nhìn ma trận** | Mỗi lớp tạo thành một khối toàn số 1 khi các hàng và cột được nhóm theo lớp. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Tìm các lớp của R={(1,1),(1,2),(2,1),(2,2),(3,3),(4,4)} trên {1,2,3,4}.

**Lời giải:** 1 và 2 có quan hệ hai chiều, nên [1]=[2]={1,2}. Chỉ có 3 liên hệ với 3 và chỉ có 4 liên hệ với 4. Các lớp khác nhau là: {1,2}, {3}, {4}.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Tìm các lớp của [110;110;001] trên (1,2,3).

**Bài 2 — Trung bình:** Mô tả tất cả các lớp đồng dư modulo 3 trên ℤ.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. {1,2}, {3}.
2. {3k:k∈ℤ}, {3k+1:k∈ℤ}, {3k+2:k∈ℤ}.

</details>

---

## Module 29: Xây dựng quan hệ tương đương từ một phân hoạch

*Nguồn: PDF trang 44, 46.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Định lý đảo (Converse theorem)** | Mỗi phân hoạch P xác định một quan hệ tương đương R theo quy tắc aRb khi và chỉ khi a,b thuộc cùng một khối. |
| **Công thức** | R là hợp của B×B trên tất cả các khối B∈P. |
| **Lý do** | Mỗi phần tử nằm trong một khối (phản xạ); cùng khối thì đối xứng; các khối rời nhau bảo đảm tính bắc cầu. |
| **Lực lượng (bổ sung)** | Với các khối hữu hạn, |R| bằng tổng bình phương kích thước các khối. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Xây dựng R từ phân hoạch {{1,3,5},{2},{4}} của {1,2,3,4,5}.

**Lời giải:** Lấy {1,3,5}² ∪ {(2,2),(4,4)}. Viết tường minh: (1,1),(1,3),(1,5),(3,1),(3,3),(3,5),(5,1),(5,3),(5,5),(2,2),(4,4). Tổng số cặp là 9+1+1=11.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Xây dựng R cho phân hoạch {{a,b},{c}}.

**Bài 2 — Trung bình:** Định nghĩa quan hệ cho phân hoạch của ℤ thành các số nguyên chẵn và số nguyên lẻ.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. {(a,a),(a,b),(b,a),(b,b),(c,c)}.
2. aRb khi và chỉ khi a,b có cùng tính chẵn lẻ, tương đương a≡b mod 2.

</details>

---

## Module 30: Đếm số quan hệ tương đương

*Nguồn: PDF trang 46.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Nguyên lý** | Các quan hệ tương đương tương ứng một-một với các phân hoạch. |
| **Phương pháp** | Đếm các phân hoạch theo kiểu kích thước khối; thứ tự của các khối không quan trọng. |
| **Với n=4** | Các kiểu: 4; 3+1; 2+2; 2+1+1; 1+1+1+1. |
| **Bổ sung** | Số lượng này là số Bell Bₙ; PDF yêu cầu bài toán với n=4. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Có bao nhiêu quan hệ tương đương trên {1,2,3,4}?

**Lời giải:** Một khối: 1. Một khối ba phần tử và một phần tử đơn: 4. Hai cặp: 3. Một cặp và hai phần tử đơn: 6. Bốn phần tử đơn: 1. Tổng là 1+4+3+6+1=15.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Có bao nhiêu quan hệ tương đương trên {a,b}?

**Bài 2 — Trung bình:** Có bao nhiêu quan hệ tương đương trên một tập có ba phần tử?

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. 2.
2. 5 (1 phân hoạch gồm một khối ba phần tử, 3 phân hoạch gồm một cặp và một phần tử đơn, 1 phân hoạch gồm toàn phần tử đơn).

</details>

---

## Module 31: Bao đóng phản xạ

*Nguồn: PDF trang 47–48.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Bao đóng (Closure)** | Quan hệ phản xạ nhỏ nhất chứa R. |
| **Công thức** | R_ref=R∪I_A, trong đó I_A={(a,a):a∈A}. |
| **Phương pháp** | Chỉ thêm những cặp đường chéo còn thiếu. |
| **Dạng ma trận (bổ sung)** | M_ref=M_R∨Iₙ. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** A={1,2,3}, R={(1,2),(2,3),(3,3)}. Tìm bao đóng phản xạ.

**Lời giải:** Thiếu (1,1),(2,2). Thêm chúng vào R; kết quả {(1,1),(1,2),(2,2),(2,3),(3,3)}.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Tìm bao đóng phản xạ của {(1,2)} trên {1,2}.

**Bài 2 — Trung bình:** Tìm bao đóng phản xạ của quan hệ ≠ trên ℝ.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. {(1,1),(1,2),(2,2)}.
2. ℝ×ℝ, vì thêm tất cả các cặp bằng nhau sẽ hoàn thiện quan hệ.

</details>

---

## Module 32: Bao đóng đối xứng

*Nguồn: PDF trang 47–48.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Định nghĩa** | Quan hệ đối xứng nhỏ nhất chứa R. |
| **Công thức** | R_sym=R∪R⁻¹. |
| **Phương pháp** | Với mỗi cặp ban đầu, thêm cặp đảo ngược nếu cặp đó còn thiếu. |
| **Dạng ma trận (bổ sung)** | M_sym=M_R∨M_Rᵀ. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Tìm bao đóng đối xứng của {(1,2),(2,3),(3,3)}.

**Lời giải:** Đảo ngược (1,2) và (2,3); vòng lặp (3,3) vốn đã là nghịch đảo của chính nó. Kết quả {(1,2),(2,1),(2,3),(3,2),(3,3)}.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Tìm bao đóng đối xứng của {(a,b)}.

**Bài 2 — Trung bình:** Tìm bao đóng đối xứng của quan hệ > trên ℝ.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. {(a,b),(b,a)}.
2. ≠, vì > và quan hệ nghịch đảo < bao phủ chính xác các cặp không bằng nhau.

</details>

---

## Module 33: Tính phản đối xứng và lưu ý về bao đóng

*Nguồn: PDF trang 47–48.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Vấn đề trong slide** | Slide nêu một bao đóng phản đối xứng được tạo bằng cách thêm các cặp, nhưng bao đóng như vậy không tồn tại đối với một R không phản đối xứng. |
| **Lý do** | Nếu các phần tử khác nhau a,b đã thỏa mãn cả (a,b) và (b,a), mọi tập lớn hơn chứa R vẫn giữ nguyên cặp vi phạm đó. |
| **Nếu đã phản đối xứng** | Bản thân R là tập cha phản đối xứng nhỏ nhất. |
| **Cách xử lý (bổ sung)** | Xóa ít nhất một chiều của mỗi cặp vi phạm có thể tạo ra một quan hệ con phản đối xứng; đây không phải bao đóng cộng thêm và kết quả không nhất thiết duy nhất. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** R={(1,2),(1,3),(2,2),(2,1)} trên {1,2,3}. Có tồn tại bao đóng phản đối xứng không?

**Lời giải:** Không. Cả (1,2) và (2,1) đều xuất hiện, vì vậy thêm cặp không thể giải quyết vấn đề. Xóa một trong hai cặp (1,2) hoặc (2,1) sẽ tạo ra một quan hệ con phản đối xứng, nhưng không quan hệ nào là bao đóng.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** {(1,1),(1,2)} có bao đóng phản đối xứng trên {1,2} không?

**Bài 2 — Trung bình:** Một quan hệ không phản đối xứng có thể trở thành phản đối xứng bằng cách thêm các cặp đường chéo không?

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Có, vì bản thân nó đã phản đối xứng, nên bao đóng chính là quan hệ đó.
2. Không; các cặp vi phạm đã tồn tại vẫn còn nguyên.

</details>

---

## Module 34: Bao đóng bắc cầu và tính liên thông

*Nguồn: PDF trang 49–50.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Định nghĩa** | Quan hệ bắc cầu nhỏ nhất chứa R; trong slide ký hiệu là R*. |
| **Công thức** | R*=R∪R²∪R³∪… (chỉ gồm các lũy thừa dương). |
| **Tính liên thông (Connectivity)** | Rⁿ chứa các cặp được nối bằng một đường đi có hướng chính xác n cạnh; hợp đến Rⁿ cho các cặp có đường đi không rỗng với độ dài tối đa n. |
| **Phương pháp** | Thêm một cặp cho mọi đỉnh có thể đạt tới thông qua một đường đi có hướng không rỗng. |
| **Cảnh báo** | Không tự động thêm tất cả vòng lặp: một vòng lặp chỉ xuất hiện nếu tồn tại đường đi quay về chính đỉnh đó với độ dài dương. Một số sách dùng R⁺ cho bao đóng này. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** R={(1,3),(1,4),(2,1),(3,2)} trên {1,2,3,4}. Tìm R*.

**Lời giải:** 1→3→2→1 là một chu trình; mỗi phần tử trong 1,2,3 có thể đi đến mọi phần tử của chu trình và đi đến 4 thông qua 1. Đỉnh 4 không có cạnh đi ra. Do đó R*={1,2,3}×{1,2,3,4}.

~~~mermaid
graph LR
  a((1)) --> c((3)) --> b((2)) --> a
  a --> d((4))
~~~

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Tìm R* cho {(1,2),(2,3)} trên {1,2,3}.

**Bài 2 — Trung bình:** Tìm R* cho {(a,b),(b,a)} trên {a,b,c}.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. {(1,2),(2,3),(1,3)}.
2. {(a,a),(a,b),(b,a),(b,b)}; không có cặp nào liên quan đến c.

</details>

---

## Module 35: Bao đóng bắc cầu bằng lũy thừa Boolean

*Nguồn: PDF trang 51–52.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Định lý hữu hạn** | Trên n đỉnh, R*=R∪R²∪…∪Rⁿ. |
| **Dạng ma trận** | M_(R*)=M_R∨M_R^[2]∨…∨M_R^[n]. |
| **Lý do (bổ sung)** | Một đường đi ngắn nhất không rỗng giữa hai đỉnh khác nhau có tối đa n−1 cạnh; một chu trình quay về ngắn nhất có tối đa n cạnh. |
| **Phương pháp** | Tính từng lũy thừa Boolean theo cách truy hồi và OR các ma trận theo từng phần tử. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Với quan hệ bốn đỉnh trên slide 280–283, hãy tính bao đóng bằng ma trận.

**Lời giải:** M=[0011;1000;0100;0000]. M^[2]=[0100;0011;1000;0000]. M^[3]=[1000;0100;0011;0000]. M^[4]=M. Lấy OR của cả bốn ma trận: [1111;1111;1111;0000].

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Với M=[01;10], tính bao đóng bắc cầu.

**Bài 2 — Trung bình:** Với M=[010;001;000], tính M^[2], M^[3] và bao đóng.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. M^[2]=I₂; bao đóng=[11;11].
2. [001;000;000]; ma trận 3×3 toàn số 0; bao đóng=[011;001;000].

</details>

---

## Module 36: Thuật toán Warshall

*Nguồn: PDF trang 53–55.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Khởi tạo** | M₀=M_R. |
| **Công thức cập nhật** | M_k[i,j]=M_(k−1)[i,j] ∨ (M_(k−1)[i,k] ∧ M_(k−1)[k,j]). |
| **Dạng tương đương** | OR ma trận trước đó với tích ngoài Boolean của cột k và hàng k. |
| **Kết thúc** | Sau các bước k=1,…,n, Mₙ là bao đóng bắc cầu. |
| **Ý tưởng chứng minh tính đúng đắn (bổ sung)** | Sau bước k, một số 1 có nghĩa là tồn tại đường đi không rỗng mà các đỉnh trung gian chỉ có thể dùng các đỉnh 1,…,k. Đường đi hoặc không đi qua k, hoặc đi qua k. |
| **Độ phức tạp (bổ sung)** | Ba vòng lặp lồng nhau: thời gian Θ(n³), không gian Θ(n²) cho ma trận; O(1) bộ nhớ phụ nếu cập nhật trực tiếp tại chỗ. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Dùng Warshall cho M₀=[0011;1000;0100;0000].

**Lời giải:** k=1: đỉnh 2 có thể đi đến 3 và 4 thông qua 1 → M₁=[0011;1011;0100;0000]. k=2: đỉnh 3 có thể đi đến 1,3,4 thông qua 2 → M₂=[0011;1011;1111;0000]. k=3: các hàng 1 và 2 có thể đi đến tất cả thông qua 3 → M₃=[1111;1111;1111;0000]. k=4 không thêm gì → M₄=M₃.

~~~text
M = ma_tran_quan_he
for k = 1 to n:
  for i = 1 to n:
    for j = 1 to n:
      M[i,j] = M[i,j] OR (M[i,k] AND M[k,j])
return M
~~~

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Áp dụng Warshall cho [01;10]. Trình bày cả hai bước.

**Bài 2 — Trung bình:** Áp dụng Warshall cho [010;001;000]. Trình bày các bước.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. M₁=[01;11], M₂=[11;11].
2. M₁=M₀; M₂=[011;001;000]; M₃=M₂.

</details>

---

## Module 37: Thứ tự bộ phận và tập có thứ tự bộ phận

*Nguồn: PDF trang 56–57.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Thứ tự bộ phận (Partial order)** | Phản xạ + phản đối xứng + bắc cầu. |
| **Tập có thứ tự bộ phận (Poset)** | (A,⪯) là một tập có thứ tự bộ phận. |
| **Ví dụ** | (ℝ,≤), (ℕ*, quan hệ chia hết), (P(A),⊆). |
| **Ứng dụng** | Sắp xếp tên theo thứ tự từ điển, quan hệ phụ thuộc giữa các nhiệm vụ (dùng thứ tự bộ phận phản xạ của chúng), luồng thông tin và chính sách bảo mật. |
| **Cảnh báo** | Đối xứng không phải tính chất bắt buộc; không nhầm quan hệ tương đương với thứ tự bộ phận. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Chứng minh quan hệ chia hết là một thứ tự bộ phận trên các số nguyên dương.

**Lời giải:** Phản xạ: a chia hết cho a. Phản đối xứng: nếu b=ak và a=bℓ với các số nguyên dương k,ℓ thì kℓ=1, suy ra a=b. Bắc cầu: b=ak,c=bℓ ⇒ c=a(kℓ). Do đó (ℕ*, quan hệ chia hết) là một poset.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Chứng minh ≤ trên ℝ là một thứ tự bộ phận.

**Bài 2 — Trung bình:** Quan hệ có cùng tuổi trên một tập có hai người khác nhau nhưng cùng tuổi có phải thứ tự bộ phận không?

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Phản xạ a≤a; phản đối xứng vì hai chiều ≤ suy ra bằng nhau; bắc cầu theo tính bắc cầu của bất đẳng thức.
2. Không; quan hệ hai chiều giữa hai người khác nhau vi phạm tính phản đối xứng.

</details>

---

## Module 38: Các phần tử so sánh được và thứ tự toàn phần

*Nguồn: PDF trang 58.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **So sánh được (Comparable)** | a,b so sánh được khi và chỉ khi a⪯b hoặc b⪯a. |
| **Không so sánh được (Incomparable)** | Cả hai quan hệ đều không đúng. |
| **Thứ tự toàn phần / tuyến tính (Total/linear order)** | Một poset trong đó mọi cặp phần tử đều so sánh được. |
| **Ví dụ** | ℝ với ≤ là thứ tự toàn phần; số nguyên dương với quan hệ chia hết và tập lũy thừa với quan hệ bao hàm nói chung không phải thứ tự toàn phần. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Trong P({a,b,c}) với quan hệ ⊆, hãy so sánh {a} với {a,c}, và {a} với {b,c}.

**Lời giải:** {a}⊆{a,c}, nên hai tập so sánh được. Không có {a}⊆{b,c} cũng không có {b,c}⊆{a}, nên chúng không so sánh được. Poset này không phải thứ tự toàn phần.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Theo quan hệ chia hết, hãy so sánh 8 và 24.

**Bài 2 — Trung bình:** {1,2,4,8} với quan hệ chia hết có phải thứ tự toàn phần không? Còn {1,2,3,6} thì sao?

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. So sánh được, vì 8 chia hết 24.
2. Tập thứ nhất có, vì nó tạo thành một chuỗi; tập thứ hai không, vì 2 và 3 không so sánh được.

</details>

---

## Module 39: Thứ tự từ điển trên tích Descartes

*Nguồn: PDF trang 59–61.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Phần nghiêm ngặt (Strict part)** | a≺b nghĩa là a⪯b và a≠b. |
| **Định nghĩa (đã đính chính)** | (a₁,b₁)⪯(a₂,b₂) khi và chỉ khi a₁≺_A a₂, hoặc a₁=a₂ và b₁⪯_B b₂. |
| **n tọa độ** | Hai bộ bằng nhau thì so sánh được; nếu không, so sánh tại tọa độ khác nhau đầu tiên theo thứ tự nghiêm ngặt của tọa độ đó. Nếu tọa độ này không so sánh được thì hai bộ không so sánh được. |
| **Định lý** | Tích từ điển của các poset là một poset; nếu mọi thừa số đều có thứ tự toàn phần thì tích cũng có thứ tự toàn phần. |
| **Chuỗi ký tự** | So sánh chữ cái khác nhau đầu tiên; một tiền tố thực sự đứng trước chuỗi dài hơn (bổ sung tiêu chuẩn). |
| **Đính chính nguồn** | Slide 290 và 292 dùng thứ tự không nghiêm ngặt ở nhánh so sánh tọa độ khác nhau đầu tiên, khiến các tọa độ phía sau bị bỏ qua khi các tọa độ trước bằng nhau. Hãy dùng phiên bản nghiêm ngặt ở trên. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** So sánh (2,4), (3,1) và (2,7) trong ℝ² theo thứ tự từ điển.

**Lời giải:** (2,4)≺(3,1) vì 2<3; (2,4)≺(2,7) vì tọa độ đầu bằng nhau và 4<7. Do đó (2,4)≺(2,7)≺(3,1).

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** So sánh (1,2,3,5) và (1,2,4,3).

**Bài 2 — Trung bình:** Sắp xếp (2,1),(1,9),(2,0),(1,3) theo thứ tự từ điển.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Bộ thứ nhất nhỏ hơn; tọa độ thứ ba là tọa độ khác nhau đầu tiên.
2. (1,3),(1,9),(2,0),(2,1).

</details>

---

## Module 40: Biểu đồ Hasse và quan hệ phủ

*Nguồn: PDF trang 62–65.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Quan hệ phủ (Cover)** | b phủ a khi và chỉ khi a≺b và không tồn tại c sao cho a≺c≺b. |
| **Cách xây dựng** | Bắt đầu từ đồ thị có hướng của poset; xóa tất cả vòng lặp; xóa các cạnh bắc cầu khi tồn tại một phần tử trung gian nghiêm ngặt; đặt phần tử nhỏ hơn ở dưới phần tử lớn hơn; bỏ đầu mũi tên. |
| **Ý nghĩa cạnh** | Một cạnh tương ứng chính xác với một cặp phủ. |
| **Đọc thứ tự** | a⪯b khi và chỉ khi a=b hoặc có một đường đi hướng lên nối a với b. |
| **Đính chính nguồn** | Slide 293 và 295 bỏ sót các bất đẳng thức nghiêm ngặt trong điều kiện kiểm tra phần tử trung gian; hai đầu mút không được tính là phần tử trung gian. Slide 294 và 296 tham chiếu các hình vẽ trên bảng; sơ đồ bên dưới được dựng lại từ poset đã cho. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Vẽ biểu đồ Hasse của {1,2,3,4,6,8,12} với quan hệ chia hết.

**Lời giải:** Các cặp phủ (dưới,trên): (1,2),(1,3),(2,4),(2,6),(3,6),(4,8),(4,12),(6,12). Không vẽ 1→4 vì chẳng hạn 1 chia hết 2 và 2 chia hết 4.

~~~mermaid
graph BT
  a[1] --- b[2]
  a --- c[3]
  b --- d[4]
  b --- e[6]
  c --- e
  d --- f[8]
  d --- g[12]
  e --- g
~~~

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Vẽ biểu đồ Hasse của {1,2,4,8} với quan hệ chia hết.

**Bài 2 — Trung bình:** Tìm tất cả các cặp phủ trong P({a,b,c}) với quan hệ bao hàm.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Chuỗi: 1–2–4–8, từ dưới lên trên.
2. ∅ phủ từng tập đơn; mỗi tập đơn phủ hai tập có hai phần tử chứa nó; mỗi tập có hai phần tử phủ {a,b,c}. Tổng cộng 12 cạnh.

</details>

---

## Module 41: Quan hệ n-ngôi và bản ghi cơ sở dữ liệu

*Nguồn: PDF trang 66–67.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Định nghĩa** | Quan hệ n-ngôi là một tập con của A₁×…×Aₙ. |
| **Miền (Domain)** | Aᵢ là tập các giá trị được phép cho trường thứ i (cột). |
| **Bản ghi (Record)** | Một bộ n phần tử có thứ tự thuộc R (một hàng); gồm n trường. |
| **Ví dụ** | Cơ sở dữ liệu sinh viên có thể có bốn miền: Tên, Mã, Môn học, Điểm. |
| **Cảnh báo** | Bậc của quan hệ đếm số cột, không phải số bản ghi. Mã có số 0 ở đầu là nhãn, không phải số. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Với R={(Lan,001,Math,8),(Minh,002,CS,7)}, hãy xác định bậc, các miền và các bản ghi.

**Lời giải:** R là quan hệ 4-ngôi. Các miền là Tên, Mã, Môn học, Điểm. Có hai bản ghi, mỗi bản ghi gồm bốn trường.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** R={(a,1),(b,2),(c,3)}. Tìm bậc và số lượng bản ghi.

**Bài 2 — Trung bình:** Với R={(Lan,CS,8),(Lan,Math,9)}, xác định các giá trị quan sát được của từng trường trong ba trường.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Nhị phân (2); 3 bản ghi.
2. Tên={Lan}; Môn học={CS,Math}; Điểm={8,9}.

</details>

---

## Module 42: Khóa chính và khóa ghép

*Nguồn: PDF trang 68.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Khóa chính (Primary key, theo thuật ngữ slide)** | Một miền mà giá trị của nó xác định duy nhất một bản ghi; trong thiết kế cơ sở dữ liệu, một khóa ứng viên được chọn làm khóa chính. |
| **Khóa ghép (Composite key)** | Một tập các miền mà các giá trị kết hợp của chúng xác định duy nhất mỗi bản ghi. |
| **Cách kiểm tra** | Kiểm tra xem hai bản ghi khác nhau có thể có cùng giá trị khóa hay không. |
| **Lưu ý (bổ sung)** | Tính duy nhất trong dữ liệu đang hiển thị không bảo đảm tính duy nhất trong tương lai; một khóa ứng viên phải tối thiểu và các ràng buộc phải được thực thi. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Cho các bản ghi (Lan,001,CS,8), (Minh,002,CS,7), (An,003,Math,8). Hãy xác định các khóa đơn và khóa ghép trong dữ liệu được hiển thị.

**Lời giải:** Tên và Mã đều duy nhất. Môn học bị lặp (CS), và Điểm cũng bị lặp (8), nên riêng từng trường này không phải khóa. Kết hợp (Môn học,Điểm) cho (CS,8),(CS,7),(Math,8), các cặp này khác nhau. Đây là một khóa ứng viên ghép đối với các bản ghi này.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Trong {(A,01,CS),(B,02,CS)}, Mã có duy nhất không? Môn học có duy nhất không?

**Bài 2 — Trung bình:** Trong {(01,CS,8),(01,Math,9),(02,CS,7)}, hãy kiểm tra Mã, Môn học và (Mã,Môn học) có phải khóa không.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Mã: có; Môn học: không.
2. Hai trường riêng lẻ đều không duy nhất; (Mã,Môn học) là duy nhất.

</details>

---

## Module 43: Toán tử chọn

*Nguồn: PDF trang 69.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Ký hiệu** | S_C(R) chọn các bản ghi của R thỏa mãn điều kiện C (cũng được viết là σ_C). |
| **Tác động** | Lọc các hàng; giữ lại tất cả các cột (bậc không thay đổi). |
| **Điều kiện kết hợp** | Dùng AND, OR hoặc NOT logic để kết hợp các phép kiểm tra. |
| **Phương pháp** | Kiểm tra C trên từng bản ghi; chỉ giữ lại các hàng cho kết quả đúng. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Cho ba bản ghi (Lan,001,CS,8), (Minh,002,CS,3.5), (An,003,Math,8), chọn Subject=CS AND Grade>5.

**Lời giải:** Lan thỏa mãn cả hai điều kiện. Minh không đạt điều kiện điểm; An không đạt điều kiện môn học. Kết quả {(Lan,001,CS,8)}, là quan hệ 4-ngôi có một bản ghi.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Dùng quan hệ ví dụ trên, chọn Subject=CS.

**Bài 2 — Trung bình:** Chọn Grade≥8 OR Subject=Math.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. Các bản ghi của Lan và Minh; 2 hàng, 4 cột.
2. Các bản ghi của Lan và An; 2 hàng, 4 cột.

</details>

---

## Module 44: Toán tử chiếu

*Nguồn: PDF trang 70.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Ký hiệu** | P_(i₁,…,iₖ)(R) giữ lại các miền được liệt kê theo đúng thứ tự đó (cũng ký hiệu là π). |
| **Tác động** | Chọn các cột; bậc mới bằng k. |
| **Ngữ nghĩa tập hợp** | Nếu các bộ sau khi chiếu trở nên giống hệt nhau thì chỉ giữ lại một bộ (làm rõ bổ sung). |
| **Phương pháp** | Sao chép các trường được chọn từ mỗi bản ghi, sau đó loại bỏ các bộ trùng lặp. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** R={(Lan,001,CS,8),(Minh,002,CS,7),(An,003,Math,8)}. Tính P_(2,4).

**Lời giải:** Giữ lại Mã và Điểm. Kết quả {(001,8),(002,7),(003,8)}: 2 miền và 3 bản ghi.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Chiếu quan hệ ví dụ lên trường Môn học.

**Bài 2 — Trung bình:** Chiếu {(a,CS,8),(b,CS,8),(c,Math,9)} lên (Môn học,Điểm).

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. {(CS),(Math)}; 1 miền, 2 bản ghi.
2. {(CS,8),(Math,9)}; 2 miền, 2 bản ghi.

</details>

---

## Module 45: Toán tử kết nối

*Nguồn: PDF trang 71.*

### 1. Bảng lý thuyết và kiến thức

| Khái niệm / quy tắc | Định nghĩa, công thức hoặc cách sử dụng |
|---|---|
| **Kết nối (Join)** | Kết hợp các hàng của hai quan hệ khi chúng khớp nhau trên các miền chung. |
| **Ký hiệu trong slide** | J₂ khớp hai trường chung là Mã và Môn học trong ví dụ; chỉ giữ các trường chung một lần. |
| **Tác động** | Thêm các trường không chung từ hàng khớp. Các hàng không khớp bị loại trong phép kết nối trong (inner join) này. |
| **Phương pháp** | Khớp tất cả các trường kết nối, ghép các trường còn lại, loại bỏ các bộ trùng lặp. |
| **Cảnh báo** | Chỉ khớp Mã là chưa đủ nếu Môn học cũng là một trường kết nối. |

### 2. Ví dụ giải mẫu

**Câu hỏi:** Kết nối R(Tên,Mã,Môn học)={(Lan,001,CS),(Minh,002,Math),(An,003,CS)} với S(Mã,Môn học,Điểm)={(001,CS,8),(002,CS,7),(003,CS,9)}.

**Lời giải:** Kết nối trên cả Mã và Môn học. Lan khớp 001/CS; An khớp 003/CS. Minh có 002/Math nhưng không có bản ghi khớp. Kết quả {(Lan,001,CS,8),(An,003,CS,9)}; 4 miền, 2 bản ghi.

### 3. Bài tập thực hành

**Bài 1 — Cơ bản:** Kết nối {(A,01,CS),(B,02,Math)} với {(01,CS,9),(02,Math,7)} trên Mã và Môn học.

**Bài 2 — Trung bình:** Kết nối {(A,01,CS),(A,01,Math)} với {(01,CS,8),(01,Math,9),(01,Physics,7)} trên Mã và Môn học.

<details>
<summary>Kiểm tra đáp án (chỉ mở sau khi làm bài)</summary>

1. {(A,01,CS,9),(B,02,Math,7)}.
2. {(A,01,CS,8),(A,01,Math,9)}.

</details>

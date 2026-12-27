# DT06 – Phân tích danh mục phim và chương trình truyền hình trên Netflix

Báo cáo cuối kỳ môn **Chuyên đề chuyên sâu Công nghệ thông tin**
Khoa Công nghệ thông tin – Trường Đại học Nguyễn Tất Thành

## Thành viên nhóm

| Họ và tên | MSSV | Lớp | Phần thuyết trình |
|---|---|---|---|
| Đặng Ngọc Phú | 2400007121 | 24DTH1B | [Slide __–__] |
| [Họ và tên] | [MSSV] | [Lớp] | [Slide __–__] |
| [Họ và tên] | [MSSV] | [Lớp] | [Slide __–__] |

Giảng viên hướng dẫn: [__________]

## Mục tiêu

Dùng Python và Pandas để xử lý một bộ dữ liệu thực tế theo đúng quy trình: đọc, khám phá, làm sạch, thao tác (explode, groupby, pivot_table) và trực quan hóa. Từ đó rút ra nhận xét có số liệu về danh mục nội dung của Netflix. Đề tài chỉ phân tích mô tả, không xây dựng mô hình học máy hay dự báo.

## Dữ liệu

| | |
|---|---|
| Tên | Netflix Movies and TV Shows |
| Nguồn | Kaggle – https://www.kaggle.com/datasets/shivamb/netflix-shows |
| Người công bố | Shivam Bansal |
| Tệp | `netflix_titles.csv` – 8.807 dòng × 12 cột |
| Phạm vi | Nội dung có trên Netflix đến khoảng tháng 9/2021 |
| Ngày tải | [dd/mm/2026] |

## Cấu trúc thư mục

```
DT06_Netflix_Analysis/
├── README.md
├── requirements.txt          # các thư viện cần cài
├── notebook/
│   └── DT06_Netflix.ipynb    # toàn bộ quy trình, đã chạy sẵn kết quả
├── data/
│   ├── netflix_titles.csv    # dữ liệu gốc
│   └── netflix_clean.csv     # dữ liệu đã làm sạch
├── hinh/                     # 7 biểu đồ (PNG)
└── baocao/
    ├── TieuLuan_DT06.pdf     # bài tiểu luận
    └── DT06_Netflix_ThuyetTrinh.pptx
```

## Cách chạy

**Cách nhanh nhất: Google Colab**
1. Mở https://colab.research.google.com và chọn **File → Upload notebook**, rồi chọn `notebook/DT06_Netflix.ipynb`.
2. Chọn **Runtime → Run all**.
3. Notebook tự tải dữ liệu từ Kaggle bằng `kagglehub`, không cần upload file CSV.

**Chạy trên máy cá nhân**
```bash
pip install -r requirements.txt
jupyter notebook notebook/DT06_Netflix.ipynb
```

Chạy xong, notebook tạo ra `netflix_clean.csv`, thư mục `hinh/` và tệp nén `ket_qua_DT06.zip`.

## Quy trình 7 bước

| Bước | Nội dung | Kỹ thuật chính |
|---|---|---|
| 1 | Đọc dữ liệu | `kagglehub`, `read_csv` |
| 2 | Khám phá | `info()`, `isna()`, `duplicated()`, `value_counts()` |
| 3 | Làm sạch | sửa 3 dòng lệch cột, `fillna("Unknown")`, `to_datetime`, tách `duration` |
| 4 | Tách nhiều giá trị trong một ô | `str.split`, `explode()`, đếm bằng `nunique("show_id")` |
| 5 | Phân tích | `groupby()`, `pivot_table()`, `describe()` |
| 6 | Trực quan hóa | 7 biểu đồ bằng Matplotlib và Seaborn |
| 7 | Đóng gói kết quả | `shutil` |

## Kết quả làm sạch

| | Trước | Sau |
|---|---|---|
| Số dòng | 8.807 | 8.797 (bỏ 10 dòng thiếu `date_added`) |
| Số cột | 12 | 16 (thêm `year_added`, `month_added`, `duration_num`, `duration_unit`) |
| Ô thiếu | director 2.634 · country 831 · cast 825 · date_added 10 · rating 4 · duration 3 | 0 |
| Dòng lệch cột | 3 (thời lượng ghi nhầm vào `rating`) | đã sửa |

## Phát hiện chính

1. Phim lẻ chiếm **69,7%** danh mục (6.131 nội dung). Phim bộ chiếm 30,3% (2.666), nhưng tỷ trọng phim bộ trong nội dung mới tăng từ 29,4% (2017) lên 33,7% (2021).
2. Netflix bổ sung nội dung nhiều nhất năm **2019, với 2.016 nội dung**. Giai đoạn tăng mạnh là 2016–2019.
3. **Mỹ** dẫn đầu với 3.684 nội dung, gấp khoảng 3,5 lần Ấn Độ (1.046).
4. Thể loại phổ biến nhất là **International Movies** (2.752), tiếp theo là Dramas (2.427).
5. Tháng 7 (827) và tháng 12 (813) được bổ sung nhiều nhất. Tháng 2 ít nhất (563).
6. Thời lượng trung vị của phim lẻ là **98 phút**. 67,3% phim bộ chỉ có 1 mùa. 55% nội dung được đưa lên Netflix trong vòng 1 năm sau khi phát hành.

## Danh sách biểu đồ

| Tệp | Nội dung |
|---|---|
| `h1_ty_trong_movie_tvshow.png` | Tỷ trọng Movie và TV Show |
| `h2_bo_sung_theo_nam.png` | Số nội dung bổ sung mỗi năm (2014–2021) |
| `h3_top10_quoc_gia.png` | Top 10 quốc gia |
| `h4_top10_the_loai.png` | Top 10 thể loại |
| `h5_heatmap_nam_thang.png` | Heatmap năm × tháng bổ sung |
| `h6_thoi_luong_phim_le.png` | Phân bố thời lượng phim lẻ |
| `h7_nam_phat_hanh.png` | Phân bố năm phát hành |

## Hạn chế

- Dữ liệu chỉ đến khoảng tháng 9/2021, không phản ánh danh mục Netflix hiện nay.
- Không có lượt xem hay điểm đánh giá, nên không đo được mức độ yêu thích.
- Khoảng 30% nội dung thiếu thông tin đạo diễn và khoảng 9% thiếu quốc gia, có thể làm lệch kết quả xếp hạng.

# Phòng Lab R–SEM

**Người phát triển: Nguyễn Bình Phương Duy**

Nền tảng tự học phân tích dữ liệu khảo sát bằng R cho sinh viên, từ cài đặt R đến bản thảo nộp tạp chí quốc tế, trọng tâm mô hình cấu trúc tuyến tính (SEM).

**Mở Phòng Lab:** trang web của kho này (GitHub Pages), hoặc tải `index.html` về và mở bằng Chrome/Edge.

## Nội dung: 25 bài

| Giai đoạn | Bài |
|---|---|
| 1. Nền tảng R | 1. Cài R, RStudio · 2. Ngôn ngữ R · 3. Nhập dữ liệu |
| 2. Pilot, làm sạch và mô tả | 4. Pilot test bảng hỏi (CVI, khảo sát thử) · 5. Làm sạch · 6. Mô tả, ggplot2 · 7. Kiểm định, hồi quy |
| 3. Thang đo | 8. Cronbach's alpha, omega · 9. EFA |
| 4. Nhánh A: CB-SEM (lavaan) | 10. CFA, WLSMV, CMB · 11. SEM · 12. Trung gian bootstrap · 13. Đa nhóm, bất biến, điều tiết |
| 5. Nhánh B: PLS-SEM (seminr) | 14. Đo lường kết quả · 15. Đo lường cấu tạo · 16. Cấu trúc, PLSpredict · 17. Trung gian, điều tiết · 18. Bậc cao, MICOM, MGA, IPMA · 19. Kiểm tra độ vững |
| 6. Báo cáo | 20. PLSc (cSEM), so sánh ba cách ước lượng, viết chương kết quả |
| 7. Từ kết quả đến công bố | 21. Báo cáo tái lập bằng Quarto (bảng APA, hình 300 dpi, trích dẫn, renv) · 22. Bản thảo SEM nộp tạp chí quốc tế · 23. Slide bảo vệ, GitHub Pages, trả lời phản biện |
| 8. Phương pháp mở rộng | 24. fsQCA (QCA) · 25. Meta-analysis và MASEM (metafor, metaSEM) |

Bài tập: 14 bài có chấm tự động ngay trên trang (pilot test, làm sạch, độ tin cậy, EFA, CFA, CB-SEM, trung gian, đa nhóm, PLS-SEM đo lường, cấu tạo, cấu trúc và điều tiết, fsQCA, meta-analysis), dùng bộ dữ liệu riêng.

Công cụ: nạp tệp CSV hoặc Excel của riêng mình (xử lý trong trình duyệt) và xuất báo cáo Word, dựng mô hình sinh mã lavaan/seminr/cSEM, đọc kết quả lavaan và seminr, cỡ mẫu (căn bậc hai nghịch đảo, công suất RMSEA), bảng ngưỡng có nguồn, từ điển lỗi, sổ tay gói, thuật ngữ Anh–Việt, R chạy trực tiếp trên trình duyệt (webR).

## Dữ liệu

Mười một tệp CSV trong kho là **dữ liệu mô phỏng** bằng R (bài học: khảo sát ý định mua hàng qua livestream; bài tập: khảo sát nhân viên văn phòng và 24 nghiên cứu giả định; Bài 25: bảng tương quan của 20 nghiên cứu giả định), có cài sẵn lỗi để luyện làm sạch. Không phải dữ liệu thật, chỉ dùng để học.

| Tệp | Nội dung |
|---|---|
| `khao_sat_tho.csv` | 438 phiếu chưa làm sạch (Bài 5) |
| `khao_sat_sach.csv` | 411 phiếu đã làm sạch (từ Bài 6) |
| `pilot_chuyen_gia.csv` | 6 chuyên gia chấm 19 câu nháp (Bài 4) |
| `pilot_khao_sat.csv` | 40 phiếu khảo sát thử (Bài 4) |
| `nhan_vien_tho.csv` | 366 phiếu chưa làm sạch (Bài tập 1) |
| `nhan_vien_sach.csv` | 347 phiếu đã làm sạch (Bài tập 2–8) |
| `nv_chuyen_gia.csv` | 8 chuyên gia chấm câu hỏi nháp (Bài tập 9) |
| `nv_pilot.csv` | 36 phiếu khảo sát thử (Bài tập 9) |
| `nhan_vien_dot2.csv` | 420 phiếu, hai hình thức làm việc (Bài tập 10–13) |
| `meta_nghi_viec.csv` | 24 nghiên cứu mô phỏng (Bài tập 14) |
| `meta_tuong_quan.csv` | 20 nghiên cứu mô phỏng cho MASEM (Bài 25) |
| `du_an_mau_r_sem.zip` | Bộ khung dự án mẫu (Bài 21–23): .Rproj, script phân tích, bản thảo Quarto tiếng Anh, khuôn Word, `.bib`, APA 7 CSL, slide revealjs, thư trả lời phản biện |

Kết quả mẫu trong các bài chạy bằng R 4.6.0 với lavaan 0.7-3, semTools 0.5-9, seminr 2.4.2, cSEM 0.6.1, psych 2.6.3, QCA 3.25, metafor 5.2-1, metaSEM 1.5.0; bản thảo và slide render bằng Quarto 1.11.9 với flextable.

## Giấy phép

CC BY-NC 4.0: được chia sẻ, chỉnh sửa cho mục đích phi thương mại, ghi tên tác giả Nguyễn Bình Phương Duy. Xem `LICENSE`.

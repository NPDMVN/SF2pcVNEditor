# SF2pcVNEditor v1.0.0

**Công cụ chỉnh sửa Save miễn phí dành cho Shadow Fight 2 bản PC (Windows Microsoft Store)**  
**Tác giả:** Nguyễn Phan Đức Mạnh • **GitHub:** [NPDMVN](https://github.com/NPDMVN) • **YouTube:** [youtube.com/@2ndofSeptember](https://www.youtube.com/@2ndofSeptember)

> **Tải bản hoàn chỉnh mới nhất:** [SF2pcVNEditor v1.0.0 (Releases)](https://github.com/NPDMVN/SF2pcVNEditor/releases/tag/v1.0.0)

---

## Điểm nổi bật
- **Miễn phí 100%, an toàn tuyệt đối:** Không virus, không mã độc, không quảng cáo, hoạt động hoàn toàn offline trên máy tính và **không thu thập bất kỳ dữ liệu cá nhân nào**.
- **Song ngữ Tiếng Việt & English:** Chuyển đổi ngôn ngữ tức thì bằng nút **VI | EN** ngay trên thanh trên cùng hoặc trong phần Cài đặt.
- **Sửa nhanh 1 chạm:** Có sẵn 3 gói cấu hình an toàn (*Gói Cân Bằng*, *Max Lv.52 & Tài Nguyên*, *Mở Khóa Toàn Bộ*) hoặc tự chọn từng hạng mục: Tiền xu, Ngọc đỏ, Ngọc Phù Phép (Xanh/Đỏ/Tím), Cấp độ (Lv.1–52), Năng lượng, Kỹ năng, Bản đồ Act 1–7 và Thành tựu.
- **Kho đồ trực quan kèm ảnh sắc nét:** Xem, mở khóa, nâng cấp trang bị và gắn bùa phép dễ dàng; tích hợp kiểm tra an toàn giúp tránh lỗi đứng game khi vào Cửa hàng.
- **Tự động sao lưu & Hoàn tác 1 chạm:** Trước mỗi lần lưu, ứng dụng đều tự chụp lại bản save gốc để bạn có thể khôi phục bất kỳ lúc nào.

## Hướng dẫn sử dụng nhanh
1. Tải tệp `SF2pcVNEditor_v1.0.0_Portable.zip` tại mục **[Releases](https://github.com/NPDMVN/SF2pcVNEditor/releases/tag/v1.0.0)**.
2. **Giải nén toàn bộ thư mục** (giữ `SF2pcVNEditor.exe` cùng `WebView2Loader.dll` trong cùng một thư mục) rồi bấm đúp `SF2pcVNEditor.exe` để mở.
3. Đóng trò chơi Shadow Fight 2 trước khi bấm **Lưu thay đổi** (hoặc giữ bật chế độ tự dừng game) để game không ghi đè lại bản save cũ.
4. Mở lại Shadow Fight 2 và trải nghiệm.

---

## Bản quyền & Điều khoản sử dụng (License)
Phần mềm **SF2pcVNEditor** được phát hành theo giấy phép **[PolyForm Noncommercial License 1.0.0](./LICENSE)** (xem thêm thông báo ghi công bắt buộc tại **[NOTICE](./NOTICE)**):

- **Được phép:** Tải về, sử dụng và chia sẻ miễn phí cho mục đích cá nhân, **phi thương mại** kèm ghi rõ nguồn tác giả (**Nguyễn Phan Đức Mạnh** — `NPDMVN`).
- **Nghiêm cấm:** Mọi hành vi mua bán, thu phí, sử dụng vì mục đích thương mại, đóng gói lại (repack) chèn quảng cáo/mã độc hoặc xóa bỏ/mạo danh tên tác giả.

## Miễn trừ trách nhiệm (Disclaimer)
- Chỉ tải ứng dụng từ các kênh chính thức của tác giả (**GitHub [NPDMVN](https://github.com/NPDMVN)** và **YouTube [@2ndofSeptember](https://www.youtube.com/@2ndofSeptember)**).
- Tác giả **không chịu trách nhiệm** nếu người dùng bị khóa tài khoản, gặp sự cố do vượt ngưỡng an toàn, hoặc tải phải các bản chỉnh sửa/repack không rõ nguồn gốc từ bên thứ ba.
- *Shadow Fight 2* là tài sản và thương hiệu của Nekki / Banzai Games. Dự án này là công cụ cộng đồng độc lập, không liên kết hay đại diện cho nhà phát hành trò chơi.

---

## English Summary
**SF2pcVNEditor v1.0.0** — Free, offline, bilingual (**Vietnamese / English**) Save Editor for **Shadow Fight 2 PC (Windows Microsoft Store)**, created by **Nguyễn Phan Đức Mạnh** ([GitHub: NPDMVN](https://github.com/NPDMVN) | [YouTube: @2ndofSeptember](https://www.youtube.com/@2ndofSeptember)).

- **100% Free & Clean:** No virus, no malware, no ads, runs completely offline with zero data collection.
- **How to use:** Download `SF2pcVNEditor_v1.0.0_Portable.zip` from [Releases](https://github.com/NPDMVN/SF2pcVNEditor/releases/tag/v1.0.0), extract the entire folder (keep `SF2pcVNEditor.exe` and `WebView2Loader.dll` together), close the game before saving, and run `SF2pcVNEditor.exe`.
- **License & Disclaimer:** Licensed under **[PolyForm Noncommercial License 1.0.0](./LICENSE)** (see **[NOTICE](./NOTICE)** for the Required Notice). Free for personal, noncommercial use only — commercial use, resale, or third-party repacks are prohibited. The author is not responsible for account bans or unofficial third-party repacks.

<details>
<summary>Thông tin kỹ thuật dành cho lập trình viên / Technical details</summary>

- **Nền tảng mục tiêu:** Windows 10/11 (64-bit) — Shadow Fight 2 bản Microsoft Store (`Famobi.ShadowFight2`).
- **Ngăn xếp công nghệ:** Tauri v2 (Rust backend) + React 19 + TypeScript + Tailwind CSS v4.
- **Kiểm chứng an toàn dữ liệu:** Kiểm tra giải nén ngược (Round-Trip), sao lưu xác thực SHA-256 trước khi ghi, kiểm tra giới hạn `AntiCheatSettings`, giới hạn Int32 và lọc tự động vật phẩm thiếu khung ảnh/model để tránh treo Cửa hàng trang bị.

</details>

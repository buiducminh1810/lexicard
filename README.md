# LexiCard – Flashcard, phát âm, OCR và sao lưu

## Chức năng
- Thêm, sửa, xóa từ tiếng Anh, nghĩa tiếng Việt và câu ví dụ.
- Flashcard lật thẻ, đánh dấu đã nhớ/cần ôn.
- Đọc từ tiếng Anh và nghĩa bằng giọng nói có sẵn trên trình duyệt (Web Speech API).
- Kiểm tra bằng cách nhập nghĩa, chấm điểm và thống kê.
- Quét ảnh bằng Tesseract.js OCR, rà soát/sửa các cặp từ-nghĩa trước khi nhập.
- Lưu cục bộ; xuất/nhập JSON để sao lưu/khôi phục.
- Tùy chọn Firebase Google sign-in + Firestore để đồng bộ nhiều thiết bị.

## Dùng ngay
Mở `index.html` trên trình duyệt. Dữ liệu sẽ lưu ở trình duyệt hiện tại. OCR cần Internet để tải Tesseract.js và dữ liệu ngôn ngữ. Dùng tab Sao lưu để xuất JSON nếu muốn chuyển thiết bị.

## Bật đồng bộ máy tính – điện thoại bằng Firebase
1. Mở https://console.firebase.google.com/ → Add project.
2. Project Overview → biểu tượng Web `</>` → đăng ký app web và sao chép `firebaseConfig`.
3. Trong `index.html`, tìm `const firebaseConfig={...}` và thay các giá trị mẫu bằng config thật.
4. Firebase Console → Authentication → Get started → Sign-in method → Google → Enable → Save.
5. Authentication → Settings → Authorized domains → thêm domain GitHub Pages, ví dụ `TEN-GITHUB.github.io` (không có https hoặc đường dẫn).
6. Firestore Database → Create database → Production mode → chọn location gần bạn.
7. Firestore → Rules, dán và Publish:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/words/{wordId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

8. Tải `index.html` lên thư mục gốc GitHub repository → Commit.
9. GitHub → Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save.
10. Truy cập `https://TEN-GITHUB.github.io/TEN-REPOSITORY/`, đăng nhập cùng tài khoản Google trên các thiết bị.

## Lưu ý
- Firestore Security Rules đảm bảo người dùng chỉ truy cập kho từ của UID của mình. Không dùng rules mở công khai.
- Bản hiện tại đồng bộ kho từ và trạng thái đã nhớ; thống kê kiểm tra lưu cục bộ theo thiết bị.
- OCR có thể nhận sai bố cục bảng, chữ viết tay hoặc ảnh mờ. Luôn kiểm tra trước khi nhập.
- Phát âm phụ thuộc trình duyệt/giọng cài trên thiết bị.
- Local Storage chỉ thuộc trình duyệt đó. Sao lưu JSON hoặc cấu hình Firebase để bảo vệ dữ liệu.
- Firebase Spark có hạn mức miễn phí; sử dụng vượt hạn mức có thể cần nâng cấp.

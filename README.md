# IP Desktop – Releases

Kho **public** này chỉ dùng để phát hành bản cài đặt và metadata cập nhật cho ứng dụng **IP Desktop**.
Mã nguồn nằm ở kho private `kaiyo102/ip-dashboard` (thư mục `ip-desktop`).

Ứng dụng dùng [electron-updater](https://www.electron.build/auto-update): khi mở, app đọc `latest.yml` trong
bản Release mới nhất của kho này để biết có phiên bản mới hay không, rồi tải bộ cài `.exe` về.
Vì kho này public nên app **không cần token** để kiểm tra/tải cập nhật.

## Mỗi Release cần có các tệp

| Tệp | Vai trò |
| --- | --- |
| `latest.yml` | Metadata: phiên bản, tên tệp, SHA-512, kích thước. App đọc tệp này để phát hiện bản mới. |
| `IP-Desktop-Setup-x.y.z.exe` | Bộ cài NSIS cho Windows. |
| `IP-Desktop-Setup-x.y.z.exe.blockmap` | Cho phép tải chênh lệch (differential download). |

Ba tệp này do `electron-builder` tự tạo và tự tải lên – **không đổi tên, không sửa nội dung**.
Tag của Release phải là `v` + version trong `package.json` (ví dụ `v1.0.5`).

## Cấu hình trong kho mã nguồn

Trong `ip-desktop/package.json`, phần `build.publish` phải trỏ về kho này:

```json
"publish": {
  "provider": "github",
  "owner": "kaiyo102",
  "repo": "ip-desktop-releases",
  "releaseType": "release"
}
```

> Nếu để `"releaseType": "draft"`, Release sẽ ở dạng nháp và người dùng **chưa** nhận được cập nhật
> cho đến khi bạn bấm *Publish release* trên GitHub.

## Quy trình phát hành

1. Tăng `version` trong `ip-desktop/package.json`.
2. Tạo GitHub token (fine-grained) chỉ cấp quyền **Contents: Read and write** cho kho `ip-desktop-releases`.
   Không commit token vào mã nguồn.
3. Trong PowerShell, tại thư mục `ip-desktop`:

   ```powershell
   $env:GH_TOKEN = "github_pat_..."
   npm run release
   ```

4. Kiểm tra trang Releases của kho này: có đủ `latest.yml`, `.exe`, `.blockmap` và Release không ở trạng thái Draft.

## Lưu ý

- Chỉ áp dụng cho bộ cài NSIS; bản portable không tự cập nhật.
- Các bản app build trước khi đổi `publish` sang kho này vẫn trỏ về `ip-dashboard` (private) nên **không** thấy
  cập nhật mới. Người dùng các bản đó cần cài thủ công bản đầu tiên build với cấu hình mới; từ đó trở đi sẽ tự cập nhật.
- Không đưa mã nguồn hay dữ liệu nhạy cảm vào kho này – mọi thứ ở đây đều công khai.

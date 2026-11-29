# Backlog TqkLibrary.Gologin.Api

Mục `[Cao]` xếp trước. Xem việc nặng: grep `^### \[Cao\]`.

### [Cao] Constructor mặc định dispose `HttpClientHandler` dùng chung của `NetSingleton`

- **Vấn đề**: `GologinApi(string access_token, string localEndPoint)` gọi `this(access_token, NetSingleton.HttpClientHandler, true, ...)`, tức `disposeHandle = true` với handler singleton. `BaseApi` tạo `HttpClient(handler, disposeHandler)` nên dispose một `GologinApi` là dispose luôn handler dùng chung.
- **Vị trí**: `TqkLibrary.Gologin.Api/GologinApi.cs:46-50`.
- **Vì sao**: sau khi một instance bị dispose, mọi `GologinApi` (và API khác dùng `NetSingleton.HttpClientHandler`) ném `ObjectDisposedException` ở request kế tiếp. Nên truyền `false` cho handler singleton.
- **Ngày ghi**: 2026-11-30

### [Vừa] `Random` static dùng chung không an toàn đa luồng

- **Vấn đề**: `static readonly Random random` được gọi qua `RandomNum`/`GetRandomNum`/`GetRandomParams` không khoá.
- **Vị trí**: `TqkLibrary.Gologin.Api/Extensions.cs:13-24`.
- **Vì sao**: `System.Random` gọi đồng thời từ nhiều thread có thể hỏng trạng thái và từ đó chỉ trả 0, làm fingerprint/profile sinh ra trùng nhau. Nên dùng `[ThreadStatic]`, khoá, hoặc `Random.Shared` (net6+).
- **Ngày ghi**: 2026-11-30

### [Vừa] `GeneratePreferences` là API public chưa làm xong, luôn trả chuỗi rỗng

- **Vấn đề**: hàm đọc preferences gốc, tính `isDiffOs`, `switch` proxy rỗng rồi `return string.Empty`. Biến `isDiffOs` còn đặt ngược nghĩa (`RuntimeInformation.IsOSPlatform(...)` trả true khi CÙNG OS), nhánh .NET Framework so sánh với `"win"` không giống nhánh kia; `"android"` không phân biệt hoa thường còn các OS khác thì ném `NotSupportedException`.
- **Vị trí**: `TqkLibrary.Gologin.Api/Utils/PreferencesUtils.cs:15-57`.
- **Vì sao**: người dùng gọi API public nhận kết quả rỗng mà không có báo lỗi. Nên làm xong, hoặc ẩn/đánh dấu `[Obsolete]`/ném `NotImplementedException`.
- **Ngày ghi**: 2026-11-30

### [Vừa] `ExtractTo` không chặn zip-slip

- **Vấn đề**: `Path.Combine(directory, entry.FullName)` rồi `ExtractToFile` không kiểm đường dẫn kết quả còn nằm trong `directory`.
- **Vị trí**: `TqkLibrary.Gologin.Api/Utils/PreferencesUtils.cs:70-82`.
- **Vì sao**: hiện chưa có chỗ gọi (internal), nhưng nếu dùng cho zip profile tải về từ server thì entry chứa `..\` ghi được file ra ngoài thư mục đích. Nên so `Path.GetFullPath` với gốc trước khi giải nén (hoặc xoá hàm nếu không dùng).
- **Ngày ghi**: 2026-11-30

### [Thấp] `HandleError` chỉ đọc chi tiết lỗi với 400

- **Vấn đề**: mã lỗi khác 400 (401, 403, 404, 429, 5xx) đi thẳng `EnsureSuccessStatusCode()`, mất nội dung body Gologin trả về.
- **Vị trí**: `TqkLibrary.Gologin.Api/GologinApi.cs:108-138`.
- **Vì sao**: token hết hạn hoặc bị giới hạn tần suất chỉ thấy `HttpRequestException` chung, khó xử lý theo loại lỗi.
- **Ngày ghi**: 2026-11-30

### [Thấp] `ConvertToProfileConfig` gán `Plugins` hai lần

- **Vấn đề**: `profileConfig.Plugins` được gán `EnableFlash = false` rồi vài dòng sau gán đè `EnableFlash = true`.
- **Vị trí**: `TqkLibrary.Gologin.Api/Extensions.cs:88-104`.
- **Vì sao**: không rõ giá trị nào là ý định; bỏ một lần gán.
- **Ngày ghi**: 2026-11-30

### [Thấp] Không có project unit test

- **Vấn đề**: repo chỉ có `ConsoleTest` (chạy tay, cần token thật); không có test cho `ParseGologinErrorData`, `ConvertToProfileConfig`, (de)serialize `DataClasses`.
- **Vị trí**: `ConsoleTest/`, `.github/workflows/test.yml`.
- **Vì sao**: phần parse lỗi/serialize thay đổi theo API Gologin, không có test chặn hồi quy.
- **Ngày ghi**: 2026-11-30

### [Thấp] `Proxy.ToString()` in mật khẩu proxy dạng rõ

- **Vấn đề**: `ToString()` trả `Mode: ..., Proxy: {Username}:{Password}@{Host}:{Port}`.
- **Vị trí**: `TqkLibrary.Gologin.Api/DataClasses/Proxy.cs:49-52`.
- **Vì sao**: log hoặc debugger hiển thị object là lộ credential proxy. Nên che mật khẩu (vd `***`).
- **Ngày ghi**: 2026-11-30

### [Thấp] Lỗi 400 có body không phải JSON làm mất thông tin lỗi

- **Vấn đề**: `HandleError` gọi `JsonConvert.DeserializeObject<GologinErrorResponse>(data)` không bắt lỗi; body 400 là HTML/text (proxy, gateway) thì ném `JsonReaderException` thay cho `GologinException`.
- **Vị trí**: `TqkLibrary.Gologin.Api/GologinApi.cs:114-115`.
- **Vì sao**: người gọi bắt `GologinException` sẽ lọt lỗi, và mất status code/body gốc. Nên bọc try/catch, fallback `GologinException` chứa body thô.
- **Ngày ghi**: 2026-11-30

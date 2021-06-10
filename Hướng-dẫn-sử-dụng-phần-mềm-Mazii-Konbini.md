# Tổng quan
Tên phần mềm: Mazii Konbini(Mazii convenient)  
Trong quá trình làm việc tại Kaopiz, tác giả đã nhận thấy một vấn đề chung phát sinh khi comtor nói riêng và những người làm việc liên quan đến tiếng Nhật nói chung là thao tác khi muốn dịch từ tiếng Nhật sang tiếng Việt còn mất nhiều thời gian.
Cụ thể là comtor thường tham khảo từ ở từ điển online https://mazii.net/.
Những thao tác để có được nghĩa dịch thường gồm các bước sau:
1. Mở trang web https://mazii.net/
2. Mở tài liệu có từ cần dịch
3. Copy(CTRL + C hoặc chọn copy từ context menu) từ cần dịch
4. Di chuyển đến/mở lại browser tab ở bước 1
5. Paste từ cần dịch vào ô tìm kiếm
6. Ấn Enter/bấm nút tìm kiếm và đợi kết quả trả về  

Như vậy là mất khoảng 6 bước mới có kết quả của từ cần dịch và trang web cũng hiện ra những thông tin không cần thiết như banner quảng cáo hay mục từ gợi ý vv...
Do nhận thấy sự bất tiện đó nên tác giả đã tạo ra phần mềm này với 2 mục đích chính là:
1. Giảm tối đa thao tác để có được từ cần dịch.
2. Tăng tốc độ tối đa từ khi copy từ cần dịch đến khi có kết quả, bỏ qua những nội dung không cần thiết như banner quảng cáo, mục từ gợi ý... như ở trang web chính.

# Hướng dẫn cài đặt
## Môi trường cài đặt
OS: Windows 10  
.Net Framework version 5.0(v5.0.0) trở lên  
Microsoft Edge WebView2 Runtime  
## Cấu trúc folder kiểm thử
Do vẫn đang trong quá trình phát triển và lưu hành nội bộ, nên người dùng có thể chạy luôn phần mềm từ folder debug của project.
Quyền truy cập sẽ được tác giả cung cấp đến từng người cụ thể.
Folder này có cấu trúc như sau:

> * MaziiKonbiniFB.xlsx //File chứa feedback của người dùng  
> * Applications //Folder chứa các phiên bản phần mềm  
>     * 20210601 //Folder chứa phiên bản phần mềm theo ngày   
>         \- MaziiKonbini_1200.zip //File zip chứa folder debug của phần mềm  
>         \- MaziiKonbini_1500.zip //Tên file zip có dạng [Tên phần mềm]_[Thời gian up lên].zip  
          
## Các bước cài đặt môi trường
### 1. Cài đặt .Net 5.0 Runtime  
* Vào trang web dưới đây:  
https://dotnet.microsoft.com/download/dotnet/5.0/runtime
* Chọn tab Windows, ở phần **Run desktop apps**, chọn mục download phù hợp với phiên bản Windows của người dùng rồi cài đặt  
![.Net install web](https://github.com/nhlong1204/MaziiKonbiniDocs/blob/main/DotNet_Install_Web.PNG)
* Cũng có thể cài đặt .Net Runtime bằng cách click trực tiếp vào file chạy của phần mềm(MaziiKonbiniWV.exe).  
Nếu máy tính của người dùng chưa cài đặt .Net Runtime thì một dialog như bên dưới sẽ hiển thị, chọn Yes để tự động cài đặt  
![.Net install](https://github.com/nhlong1204/MaziiKonbiniDocs/blob/main/DotNet_Install.png)  

### 2. Cài đặt Microsoft Edge WebView2 Runtime
* Vào trang web dưới đây:  
https://developer.microsoft.com/en-us/microsoft-edge/webview2/
* Ở phần **Evergreen Standalone Installer**, chọn mục download phù hợp với phiên bản Windows của người dùng rồi cài đặt  
![Webview2 runtime install](https://github.com/nhlong1204/MaziiKonbiniDocs/blob/main/Webview2__Runtime_Install.PNG)
### 3. Xác nhận cài đặt môi trường
* Click vào file chạy của phần mềm(MaziiKonbiniWV.exe)  
* Sau khi giao diện phần mềm hiện lên, chọn một từ tiếng Nhật rồi ấn tổ hợp phím CTRL + C  
Nếu kết quả dịch hiện lên như hình bên dưới là môi trường đã cài đặt thành công và phần mềm đã sẵn sàng để hoạt động.  
Từ ví dụ: 価値  
![App running confirm](https://github.com/nhlong1204/MaziiKonbiniDocs/blob/main/AppRunning_Confirm.PNG)

# Hướng dẫn sử dụng  
## 1. Danh sách chức năng  
* Dịch nhanh Nhật - Việt  
* Khởi động cùng Windows  
* Vô hiệu hóa tạm thời chức năng dịch nhanh Nhật - Việt  
## 2. Chi tiết thao tác với chức năng  
### 2.1 Dịch nhanh Nhật - Việt  
Với những từ cần dịch, chỉ cần bôi đen rồi ấn tổ hợp phím CTRL + C, phần mềm sẽ tự động hiển thị nội dung lấy từ trang web mazii.net lên giao diện.  
Người dùng cũng có thể copy trực tiếp text đang hiển thị trên giao diện của phần mềm.  
    ![Usage copy flow](https://github.com/nhlong1204/MaziiKonbiniDocs/blob/main/Usage_Translate_Flow.PNG)

### 2.2 Khởi động cùng Windows  
Trên giao diện chính, bấm chọn dropdown **Option** , ở dropdown sổ xuống chọn **Start with Windows**.  
Khi option này được chọn(tick xanh) thì mỗi lần khởi động Windows, phần mềm cũng sẽ tự động khởi động theo.  
Bấm chọn lại một lần nữa(không tick xanh) để phần mềm không khởi động cùng Window nữa.  
    ![Start with win dows](https://github.com/nhlong1204/MaziiKonbiniDocs/blob/main/Usage_StartWithWindows.PNG)  

### 2.3 Vô hiệu hóa tạm thời chức năng dịch nhanh Nhật - Việt  
Trên giao diện chính, bấm chọn dropdown **Option** , ở dropdown sổ xuống chọn **Temporarily disable**.   
Khi option này được chọn(tick xanh) thì phần mềm tạm thời sẽ không thực hiện tự động dịch khi người dùng ấn copy text(CTRL + C).  
Bấm chọn lại một lần nữa(không tick xanh) để phần mềm hoạt động trở lại bình thường.  
    ![Temporarily disable](https://github.com/nhlong1204/MaziiKonbiniDocs/blob/main/Usage_TemporarilyDisable.PNG)
    
# Các lỗi thường gặp  
## 1. Lỗi Timeout  
Mỗi lần copy, phần mềm sẽ thực hiện request đến server của Mazii.
Nhưng để tránh trường hợp server này phản hồi quá lâu dẫn đến treo phần mềm thì mỗi request được set thời gian timeout là 5 giây.
Nếu sau 5 giây tính từ lúc copy text mà không có phản hồi thì phần mềm sẽ hiển thị thông báo như hình dưới đây:  
![Error timeout](https://github.com/nhlong1204/MaziiKonbiniDocs/blob/main/ErrorMess_Timeout.PNG)

## 2. Các lỗi ngoại lệ(exception)
Do data của từ điển Mazii này chưa được chuẩn hóa, nên đôi lúc phần mềm sẽ không xử lý được và phát sinh lỗi.  
Nếu có ngoại lệ phát sinh thì phần mềm sẽ hiển thị thông báo như hình dưới đây:  
![Error exception](https://github.com/nhlong1204/MaziiKonbiniDocs/blob/main/ErrorMess_Exception.PNG)
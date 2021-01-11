
iOS's Sandbox

Sandbox là một môi trường mà Apple cung cấp cho từng ứng dụng. Sandbox sẽ tạo ra 1 tường rào xung quanh ứng dụng, để cách ly nó với phần còn lại của hệ thống, gồm những ứng dụng khác, dữ liệu của người dùng, danh bạ... Mỗi ứng dụng sẽ lưu trữ file ở nhưng sandbox khác nhau, để đảm bảo không xảy ra conflict.

![](https://github.com/thanhpn91/til/blob/master/Resources/ios_sandbox.png)

Có thể chia các files trong hệ thống iOS thành 2 dạng chính:

* Bundles: các files ở dạng resources, sẽ có sẵn khi cài ứng dụng, các files này thường sẽ chỉ là read-only.
* Data files: các files được tạo ra trong quá trình users sử dụng app. Có thể là video/images, app data, những file này có thể được users edit lại trong quá trình sử dụng.

![](https://github.com/thanhpn91/til/blob/master/Resources/ios_app_layout.png)

Bundles: đây là nơi lưu trữ ứng dụng và resource cần khi chạy ứng dụng. Bundle sẽ được sign một lần duy nhất khi cài ứng dụng. Nếu bundle bị thay đổi sau đó, sẽ làm thay đổi sign, ứng dụng có thể không mở được lần kế tiếp.

Data files:

* Document Directory:

* Application Support Directory:

* Cache Directory:

* Temporary Directory:






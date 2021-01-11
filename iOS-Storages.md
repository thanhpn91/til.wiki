
iOS's Sandbox

Sandbox là một môi trường mà Apple cung cấp cho từng ứng dụng để thực hiện cái thao tác trên đó. Sandbox sẽ tạo ra 1 tường rào xung quanh ứng dụng, để cách ly nó với phần còn lại của hệ thống, gồm những ứng dụng khác, dữ liệu của người dùng, danh bạ... 
 
Bài này sẽ viết về cách iOS quản lý việc lưu trữ các files. Có thể chia các files trong hệ thống iOS thành 2 dạng chính:
* File resources: các files ở dạng resources, sẽ có sẵn khi cài ứng dụng, các files này thường sẽ chỉ là read-only.
* User generated files: các files được tạo ra trong quá trình users sử dụng app. Có thể là video/images, app data, những file này có thể được users edit lại trong quá trình sử dụng.
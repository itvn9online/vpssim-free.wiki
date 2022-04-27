VPSSIM là tên gọi tắt của VPS SIMPLE – một tiện ích tự động cài đặt và tối ưu Nginx – PHP – MariaDB (LEMP) cho Centos VPS. Còn `ECHBAY-VPSSIM` là phiên bản được tiếp tục phát triển bởi `echbay.com` kể từ khi VPSSIM ngừng phát triển không rõ nguyên nhân.

Không như những control panel được biết bằng ngôn ngữ PHP chạy trên trình duyệt, ECHBAY-VPSSIM chỉ chạy trên SSH và không chạy ngầm nên không hề tiêu thụ tài nguyên VPS khi không sử dụng. Chính điều này giúp VPS của bạn có thể dành hết công suất để phục vụ các service liên quan tới việc vận hành website.

ECHBAY-VPSSIM được tích hợp rất nhiều chức năng thể hiện bằng những menu thân thiện và dễ hiểu, giúp bạn tiết kiệm rất nhiều thời gian và công sức khi sử dụng VPS. Với số lượng chức năng đủ để bạn không cần biết một dòng lệnh nào cũng có thể làm chủ VPS một cách dễ dàng nhất. Có thể nói chỉ cần sử dụng thành thạo ECHBAY-VPSSIM, bạn đã là một “pro” về quản lý server.

Hiện tại ECHBAY-VPSSIM được nhiều công ty liên quan tới các dịch vụ website, hosting và VPS tại Việt Nam tin dùng cũng như giới thiệu nó tới các khách hàng.  Nếu chưa biết ECHBAY-VPSSIM sử dụng như thế nào, bạn hãy build 1 VPS, cài đăt và dùng thử. Mình tin là sau khi trải nghiệm xong, bạn sẽ muốn sử dụng ECHBAY-VPSSIM làm trình quản lý VPS của mình.

### Lệnh Cài Đặt ECHBAY-VPSSIM Trên Centos 6 & 7 & 8:

`bash <( curl -k https://raw.githubusercontent.com/itvn9online/vpssim-free/master/install )`

#### Chức Năng, Tiện Ích Và Tối Ưu VPS Của ECHBAY-VPSSIM:
+ Cho bạn lựa chọn cài đặt Nginx stable hoặc mainline version .  Nếu bạn chọn mainline version, trong quá trình cài đặt nếu gặp lỗi ECHBAY-VPSSIM sẽ tự động chuyển về cài đặt Nginx stable version cho server. Nếu server cài đặt Nginx mainline version, ECHBAY-VPSSIM sẽ thông báo khi nginx có update và bạn có thể dùng chức năng update Nginx để cập nhật Nginx dễ dàng nhất.

+ Hỗ trợ cài đặt Nginx với module Google PageSpeed để tăng tốc website và Bật/Tắt Google PageSpeed cho website hoàn toàn tự động.

+ Cho bạn lựa chọn MariaDB phiên bản 10.0, 10.1; 10.2 & 10.3 và tự động config phù hợp với cấu hình server.

+ Có chức năng update ECHBAY-VPSSIM tự động rất đơn giản. XEM UPDATE log tại: https://github.com/itvn9online/vpssim-free/commits/master

+ Tích hợp chức năng update: System, Nginx, Change PHP Version, MariaDB, phpMyAdmin.

+ Lựa chọn nhiều phiên bản PHP 7++. ECHBAY-VPSSIM tự động config tối ưu PHP tùy theo cấu hình VPS và thay bạn có thể thay đổi PHP version thoải mái trong quá trình sử dụng .

+ Tích hợp chức năng update hệ thống và phục hồi lại config sau khi update.

+ Hỗ trợ thêm website và tạo Vhost tự động cho website thêm vào. Có tùy chọn tự động tạo database khi thêm website vào VPS. Nếu website bạn thêm vào sử dụng code wordpress, ECHBAY-VPSSIM có tùy chọn Thêm website + cài đặt code wordpress tự động với config vhost cho Redis Cache, WP Super Cache, WP-rocket, WP-Fastest và W3 Total Cache . Hoặc chỉ thêm website và wordpress code để bạn tự cài.

+ Hỗ trợ thêm website + forum code + config vhost để bạn sẵn sàng cài đặt sau khi thêm vào VPS xong. Các code forum hỗ trợ auto download: PHPBB, MyBB and SMF forum.

+ Tích hợp chức năng tự động giám sát hệ thống. Khi bạn enable chức năng này, ECHBAY-VPSSIM sẽ tự động email thông báo khi một trong 3 dịch vụ: MySQL, Nginx hoặc PHP bị dừng trên VPS. Chức năng này giúp bạn chủ động fix lỗi VPS khi các dịch vụ bị lỗi hoặc dừng hoạt động.

+ Tích hợp chức năng cài đặt SSL miễn phí Let’s Encrypt cho website  hoàn toàn tự động.

+ Tích hợp chức năng Cài Đặt PaidSSL (Comodo, Thawte, Symantec, GeoTrust … ). Hỗ trợ config Vhost tự động. Bạn có thể hoàn thành cài đặt Paid SSL cho website sau vài phút.

+ Hỗ trợ WordPress Blog Tools – Tích hợp các chức năng, công cụ cực mạnh để quản lý website wordpress như: Đặt mật khẩu bảo vệ Wp-login.php, tối ưu sữa chữa lỗi database, Update wordpress 1 site hoặc tất cả các site chạy wordpress một lúc một cách an toàn – Sao lưu database trước khi update, cài đặt WordPress Multisite tự động, sao lưu và phục hồi database wordpress website, enable/Disable redis cache, tắt bật wp-cron.php, tắt/bật auto update, update themes & Plugins tất cả các site,

+ Tích hợp các chức năng bảo mật: Cấu hình chặn không cho chạy các script trong upload folder,  cấu hình chặn các bad bots, spider scan website, Đặt mật khẩu bảo vệ website, bảo vệ folder,  Block exploits SQL ịnections,

+ Tích hợp chức năng cài đặt và tạo tài khoản FTP cho từng Website trên VPS. Hỗ trợ cấu hình giới hạn số file được phép upload và dung lượng disc cho từng tài khoản FTP như share hosting.

+ Tích hợp sẵn chức năng Cài đặt Và Quản Lý File Manage, Net2FTP, MonstraFTP, Netdata, Sypex Dumper (Data Backup), YourLS (URL Shortener), MySQLDumper.

+ Chức năng quản lý Database hiệu quả: Tạo, xóa, backup, phục hồi database. Tất cả chức năng đều thực hiện tự động. ECHBAY-VPSSIM hỗ trợ phục hồi database từ file backup định dạng: SQL, ZIP, TAR.GZ và SQL.GZ.

+ Tích hợp sẵn chức năng sao lưu full website + database. Khi cần phục hồi, ECHBAY-VPSSIM sẽ tự động tạo database và phục hồi toàn bộ website từ file backup.

+ Tích hợp chức năng Chặn các quốc gia truy cập website cũng như giới hạn các quốc truy cập vào website.

+ Tích hợp chức năng config PHP.INI, www.conf , config PHP timezone , Enable/Disable các hàm PHP

Ngoài ra tích hợp chức năng tự động khởi động lại MySQL nếu dịch vụ này bị stop khi VPS cấu hình yếu, bị quá tải dẫn đến MySQL die

+ Cài đặt Zend Opcache, Memcached , Redis Cache nâng cao hiệu suất VPS . Tích hợp sẵn chức năng tắt bật và cấu hình các loại cache này.

+ Tích hợp chức năng Quản Lý Log File giúp xem dung lượng hiện tại các file log, download và clear các file log. Khi server gặp lỗi, sử dụng chức năng này để xem nguyên nhân và tìm cách khắc phục.

+ Tích hợp chức năng quản lý CSF Firewall và Iptable Firewall giúp bạn chặn , block IP hay Open hoặc Close port VPS rất nhanh. Các chức năng CSF Firewall: BlocK 1 hoặc dải IP, block IP list, Thêm vào CSF ALLOW

+ Tích hợp chức năng Scan Malware cho VPS.

+ Tích hợp chức năng Tạo và xóa swap

+ Tích hợp chức năng cài đặt và quản lý Resilio Sync

+ Tích hợp chức năng Quản Lý VPS Backup, dễ dàng sao lưu VPS hiện tại sang VPS khác hoàn toàn tự động.

+ Tích hợp chức năng Quản Lý Cronjob:  Thêm, xóa, sao lưu và phục hồi.

+ Tích hợp chức năng  Cài đặt Server timezone,

+ Tích hợp chức năng cảnh bảo Full Disc VPS

+ Tự động sao lưu Database, tự động sao code của từng website.

Và còn rất nhiều chức năng khác. . .

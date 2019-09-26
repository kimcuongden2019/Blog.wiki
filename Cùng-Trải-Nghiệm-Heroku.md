Việc là hôm nay mình viết bài liên quan đến vấn đề _Kiểm tra IP public_ của chính bản thân mình ở bài viết số 2. 

Mình thật sự đã rất bói rối không biết upload cái file hay có thể nói là 1 function của PHP lên đâu. Nó ít quá mà... chỉ có 1 function mà mua cả VPS thì thật là quá đáng... Còn Upload lên Host thì nó không ổn định, rồi tốn phí các thứ. 

Nên mình quyết định chọn Heroku.

# Khám Phá Heroku

Mình nghĩ thay vì mỗi lần cứ chỉnh sửa thông qua GitHub rồi deploy lên Heroku... Giờ mình thử dùng 4 hàm quan trọng của PHP để khám phá xem Heroku có gì.

Đó chính các hàm như: `exec, system, shell_exec` OK, không nói nhiều. Giờ hãy thử từng file lên nào.

Nãy có upload 1 file quản lý file [tại đây](https://github.com/kimcuongden2019/phpfm) nó không chạy được... lỗi 500. Nên giờ mình chỉ dám thử với function nhỏ như trên thôi. Từng function một.

### Thử hàm system
> <?php system('uname -a');?>

Rồi, thử cái này trước xem... Ahhh... Nó chạy được nè: [Xem tại đây](https://kimcuongden2019.herokuapp.com/fileone.php)

> Linux 2e0fdd59-106e-42ed-9bbf-1be609137fe0 4.4.0-1048-aws #52-Ubuntu SMP Wed Jun 26 08:47:35 UTC 2019 x86_64 x86_64 x86_64 GNU/Linux

Hmmm... dựa vào đây mình có thể phán đoán được là Heroku thuê dịch vụ của AWS, làm một số công cụ hỗ trợ develop và nhiều chức năng tự động hóa thú vị khác rồi cho KH thuê dịch vụ lại. Wow!

Bước tiếp theo, mình hãy thử khai thác thằng exec này bằng một vũ khí hết sức lợi hại đó chính là [Weevely](https://github.com/kimcuongden2019/weevely3), nếu bạn sử dụng Kali Linux và Pentest với PHP thì bạn sẽ biết cái này dùng để làm gì 😄 Tuy nhiên nếu không biết thì cứ đọc document thôi.

_Trong bài viết này mình sẽ không đề cấp đến vấn đề setup Weevely như thế nào vì cơ bản, bạn không nhất thiết phải dùng Weevely. Bạn có thể làm bất cứ thứ gì để tương tác với máy chủ Heroku với các hàm thông thường của PHP_

### Khám phá Heroku bằng Weevely

Mình sẽ upload con shell này lên github [tại đây](https://github.com/kimcuongden2019/heroku_test/blob/master/shell.php) được tạo bởi Weevely. Có mật khẩu... nên các bạn không thể dùng shell của mình. Tuy nhiên các bạn có thể tự tạo theo hướng dẫn của mình.

OK, chúng ta hãy cùng nhau deploy.

![kết quả như hình](https://raw.githubusercontent.com/kimcuongden2019/heroku_test/master/Capture.PNG)

### Chúng ta đang ở đâu?

> pwd

`/app`

À... chúng ta đang đứng ở Folder `/app`

> ls -lia

`u42197@d5c4c930-e9ce-47c8-ab41-ae72887ae9be:/app $ ls -lia`

`total 44`

`4338934 drwx------  6 u42197 dyno 4096 Sep 26 07:48 .`

      `2 drwxr-xr-x 15 root   root 4096 Sep 23 08:55 ..`

`4340883 drwx------  3 u42197 dyno 4096 Sep 26 07:48 .composer`

`4339458 drwx------  3 u42197 dyno 4096 Sep 26 07:48 .heroku`

`4340875 drwx------  2 u42197 dyno 4096 Sep 26 07:48 .profile.d`

`4340881 -rw-------  1 u42197 dyno   24 Sep 26 07:48 Procfile`

`4340873 -rw-------  1 u42197 dyno    3 Sep 26 07:48 composer.json`

`4338935 -rw-------  1 u42197 dyno   28 Sep 26 07:47 fileone.php`

`4340874 -rw-------  1 u42197 dyno  671 Sep 26 07:47 index.php`

`4338936 -rw-------  1 u42197 dyno  782 Sep 26 07:47 shell.php`

`4338937 drwx------  4 u42197 dyno 4096 Sep 26 07:48 vendor`

Nói chung là mình gõ lệnh và đi vòng vòng được rồi... Giờ xem có gì hot nè...

### RAM của container này bao nhiêu?

> free -h 

Oh my god... con VPS này 60GB RAM nhé các bạn.

`u42197@d5c4c930-e9ce-47c8-ab41-ae72887ae9be:/ $ free -h`

              `total        used        free      shared  buff/cache   available`

`Mem:            60G         28G        7.1G         57M         24G         31G`

`Swap:           60G        110M         60G`

Dư hẵn 31GB RAM. Tiếp đến thử xem partition xem

### Ổ cứng như thế nào?

> lsblk
`lsblk: failed to access sysfs directory: /sys/dev/block: No such file or directory`

Hmmm... Chắc chắn là ảo hóa, máy ảo rồi! Chẵng cần điều tra nữa. Xem tiếp ổ cứng xem

> df -lTh

`u42197@d5c4c930-e9ce-47c8-ab41-ae72887ae9be:/ $ df -lTh`

`Filesystem             Type      Size  Used Avail Use% Mounted on`

`/dev/loop7             ext3      2.3G  506M  1.8G  23% /`

`/dev/mapper/evg0-evol0 ext4      376G   73G  284G  21% /app`

`none                   tmpfs     1.0M     0  1.0M   0% /dev`

`udev                   devtmpfs   30G   12K   30G   1% /proc/kcore`

`none                   tmpfs      64M     0   64M   0% /dev/shm`

`tmpfs                  tmpfs     6.1G  396K  6.0G   1% /etc/resolv.conf`

Ổ cứng của chúng là 400GB... Ghê đấy! Mình xài chỉ có 80MB thôi. Sau khi xem luôn hẵn /etc/passwd rồi, mình thấy chỉ có 1 user của mình và các user system thôi. Tuy nhiên dựa vào các số liệu, mình biết rằng ở folder `/app` (đối chiếu dung lượng), sẽ có thể có lỗ hỏng bảo mật. Có thể thôi, mình không chắc. 

### Kết bài

Mình sẽ dừng bài viết tại đây, vì mình chưa có mục đích gì ngoài việc giới thiệu sơ qua Weevely và Heroku. Nên mình không muốn nghiêm cứu đào sâu hơn lý do tại sao folder `/app` đã sử dụng 73GB trong khi thật chất project mình, các file system của Heroku chỉ có 80MB. Chắc chắn là sẽ có những user khác cùng level. 

Cảm ơn các bạn đã quan tâm và theo dỗi bài viết.
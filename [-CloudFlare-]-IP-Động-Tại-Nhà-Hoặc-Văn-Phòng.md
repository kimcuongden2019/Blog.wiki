Giả sử bạn cần sử dụng địa chỉ IP WAN tại nhà. Mà trong khi đó, IP tại nhà của bạn liên tục thay đỗi, thậm chí bạn không đụng chạm đến con Gateway của nhà mạng, IP vẫn thay đỗi.

Dẫn đến tình trạng website của bạn DNS cả rồi, mà nó lại đỗi IP khác... tất cả đều Downtime. Đúng vậy, tất cả các projects đều sập hết...

Vậy thì làm thế nào?

# Chuẩn Bị Nguyên Liệu

Chúng ta cần phải có các thứ sau:
1. Một domain bất kỳ (1)
2. Một cón PC hoặc mini PC đều ổn.
3. Một cái URL để check IP hiện tại
4. Một cái API của Cloudflare thông qua tên miền trên.
5. Viết một tool để nó check IP DNS và IP hiện tại.

Mình sẽ nói rõ hơn về cơ chế của nó sau đây

# Cơ Chế và Hướng Dẫn Thực Hiện

Đầu tiên xem xem địa chỉ IP WAN hiện tại của bạn là gì [ở đây](https://kimcuongden2019.herokuapp.com/)

Tiếp đó mình sẽ tạo subdomain ở CloudFlare trỏ đúng đến địa chỉ IP này. Type là A nhé. Ok mọi thứ đã vào hoạt động ngon lành. 

Nhưng chúng ta phải làm thêm một bước nữa là khi cái IP WAN này thay đỗi... thì cái DNS này cũng phải thay đỗi theo thì mới được. Vậy chúng ta sẽ cùng đi tiếp.

Đọc qua Document của CloudFlare về vấn đề update record DNS [tại đây](https://api.cloudflare.com/#dns-records-for-a-zone-update-dns-record)
...
Updating...

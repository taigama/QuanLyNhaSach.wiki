# Kế hoạch trước mắt

## thay template
https://w3layouts.com/chronicle-education-category-bootstrap-responsive-web-template/

***
1 số lưu ý của template này
### bỏ smoothscroll
### thanh tầm giá (trong shop.html)
cách lấy giá tiền <br>
- $('#amount').val().replace(/\$/g,'').replace(/\ /g, '').split('-') <br>
trả về array 2 số min, max.

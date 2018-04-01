# Kế hoạch trước mắt

## thay template
https://w3layouts.com/chronicle-education-category-bootstrap-responsive-web-template/

***
1 số lưu ý của template này
### bỏ smoothscroll
### thanh tầm giá (trong shop.html)

    // xem gia tien cua slider
    $( "#slider-range" ).slider({
      stop: function( event, ui ) {
        // lay gia tri cua slider
        var values = $("#slider-range").slider("values");
        // su dung gia tri
        alert('min: ' + values[0] + ' - max: ' + values[1]);
      }
    });

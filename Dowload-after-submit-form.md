# Cài các Plugin sau

### Contact form 
Link : http://localhost:8080/lengkeng/wp-admin/plugin-install.php?tab=plugin-information&plugin=cf7-file-download&TB_iframe=true&width=600&height=550
- Tạo form contact 
- Chú ý: 
  + Nếu form gửi không thành công. Sửa mail config sửa From => [_site_title] <[your-email]>

### Download Monitor
Link : http://localhost:8080/lengkeng/wp-admin/plugin-install.php?tab=plugin-information&plugin=download-monitor&TB_iframe=true&width=600&height=550
+ Upload 1 file bất kì
+ Vào edit file đã upload => chú ý phần URL, ID, Shortcode
Vd [download id="63"]

### Header and Footer Scripts
Link http://localhost:8080/lengkeng/wp-admin/plugin-install.php?tab=plugin-information&plugin=header-and-footer-scripts&TB_iframe=true&width=600&height=550

```
Download 1
<script src="http://code.jquery.com/jquery-1.11.3.min.js"></script>
<script >
document.addEventListener('wpcf7mailsent', function(event) {
	const downloadBtns = $(".download-link");
	downloadBtns[0].click();
	console.log( downloadBtn );
}, false);

</script>
```
Download many
```
<script src="http://code.jquery.com/jquery-1.11.3.min.js"></script>
<script>
    document.addEventListener('wpcf7mailsent', function(event) {
        const downloadBtns = $(".download-link");

        if(downloadBtns && downloadBtns.length){
            for(let index = 0; index < downloadBtns.length; index++){
                if(index == 0){
                    let download = downloadBtns[index];
                    download.click();
                } else {
                    setTimeout(function() {
                        let download = downloadBtns[index];
                        download.click();
                    }, 2000);
                }
            }
        }
    }, false);
</script>
```
### Tạo 1 post mới
Add form đã tạo + Add short code đã tạo


### Ý tưởng
+ Mỗi post sẽ có 1 form kèm link download file
+ Ẩn link download file khi chưa submit form dựa vào class download-link
```
[download id="63"] tương đương
<a class="download-link" title="" href="http://localhost:8080/lengkeng/download/63/" rel="nofollow">
	demo1	(3 downloads)
</a>
```
+ Sau khi submit form thì click vào link download


### 1. Skip send mail & redirect after submit

https://wbcomdesigns.com/snippet/contact-form-7-hooks-use/


### 2. Base hook

**Cách 1: **
```
wpcf7:invalid
wpcf7:spam
wpcf7:mailsent
wpcf7:mailfailed
wpcf7:submit

$(".wpcf7").on('wpcf7:invalid', function(event){
  // Your code here
});
```


**Cách 2:**
```
document.addEventListener( 'wpcf7mailsent', function( event ) {
  alert( "Fire!" );
}, false );
```
![image](https://user-images.githubusercontent.com/38683698/206947028-0020fb93-ec23-4448-bec4-da48767e8dd1.png)


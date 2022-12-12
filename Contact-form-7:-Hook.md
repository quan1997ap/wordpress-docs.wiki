### 1. Skip send mail & redirect after submit

https://wbcomdesigns.com/snippet/contact-form-7-hooks-use/


### 2. Base hook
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
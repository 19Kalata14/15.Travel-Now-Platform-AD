# DNS и поща: работен лист

**Ученик:** Калоян Тодоров, 12 Г клас, № 15

**Фирма от курсовата работа:** №15 — TravelNow Platform AD (онлайн туристическа агенция: резервации и плащания)

**Реална фирма за част 2:** Почивка.бг, домейн **pochivka.bg**. Почивка.бг е българска онлайн платформа за търсене, сравнение и резервиране на хотели и почивки, т.е. същият сектор като TravelNow (цифров доставчик / онлайн туристическа платформа).

Всяко твърдение в този лист има доказателство: ред от заглавията (`pismo-A.txt`, `pismo-B.txt`) или изход от команда (`domein-izhodi.txt`). Проверките за pochivka.bg са само пасивни: DNS заявки и internet.nl, без сканиране и без връзка с фирмата.

## Част 1. Истинско ли е това писмо?

Писмо A: от външен подател, на когото вярвам. Писмо B: от папката Спам. Заглавията (без тялото) са в `pismo-A.txt` и `pismo-B.txt`, адресът на ученика е заменен с `<ученик>`. Изходите от командите за двете писма (DKIM ключ, SPF, DMARC, whois) са в `pismo-proverki.txt`.

### 1.1 Обобщението на Gmail

| | Писмо A | Писмо B |
|---|---|---|
| Тема | Промяна в общи условия/ Change to the General Terms and Conditions || Остани. Следващата зима – в собствен дом в Баня. |
| From: (име и адрес) | UniCredit Bulbank <communication@unicreditbulbank.info> || Pulse Homes <info@pulsehomes.bg> |
| SPF (от обобщението) | PASS, IP 109.160.9.38 („изпратено от: unicreditbulbank.info“) || PASS, IP 167.89.55.148 (домейн info.pulsehomes.bg) |
| DKIM (от обобщението) | PASS, домейн unicreditbulbank.info („подписано от: unicreditbulbank.info“) || PASS, домейн pulsehomes.bg |
| DMARC (от обобщението) | PASS || PASS |

### 1.2 Веригата Received

Чете се отдолу нагоре. Вярвам само на редовете, добавени от сървърите на Google.

| | Писмо A | Писмо B |
|---|---|---|
| Изпращащ сървър (името и IP в квадратните скоби от реда „from ... by mx.google.com“) | mx.unicreditbulbank.info [109.160.9.38] (обратният запис на IP-то също е mx.unicreditbulbank.info; мрежата е на Marketing communications ltd., България) || o1297.shared.klaviyomail.com [167.89.55.148] (обратният запис съвпада; споделен сървър на Klaviyo/SendGrid, американски услуги за масови писма) |
| Колко Received реда има общо | 3 (cp.f2fnetwork.net → mx.google.com → вътрешен сървър на Google); плюс 1 X-Received || 4 (SendGrid по HTTP API → вътрешен сървър на SendGrid → mx.google.com → вътрешен сървър на Google); плюс 1 X-Received |
| Време между първия и последния ред | 2 секунди (19:20:16 +0200 = 17:20:16 UTC → 09:20:18 −0800 = 17:20:18 UTC) || ≈ 2 секунди (15:05:31.359 UTC → 07:05:33 −0800 = 15:05:33 UTC) |

### 1.3 Authentication-Results, ред по ред

| | Писмо A | Писмо B |
|---|---|---|
| spf= и за кой домейн (smtp.mailfrom=) | spf=pass, smtp.mailfrom=communication@unicreditbulbank.info || spf=pass, smtp.mailfrom=bounces+47229475-5f77-<ученик>@info.pulsehomes.bg |
| dkim= и за кой домейн (header.i= или header.d=) | dkim=pass два пъти, header.i=@unicreditbulbank.info (s=default) || dkim=pass header.i=@pulsehomes.bg (s=kl2) и dkim=pass header.i=@sendgrid.info (s=smtpapi) |
| dmarc=, политиката p= и header.from= | dmarc=pass, p=REJECT sp=REJECT, header.from=unicreditbulbank.info || dmarc=pass, p=NONE sp=NONE, header.from=pulsehomes.bg |
| Изравнен ли е SPF с домейна в From: (да/не, защо) | Да: домейнът в плика (unicreditbulbank.info) е същият като в From: || Да, при отпуснато (relaxed) изравняване: info.pulsehomes.bg е поддомейн на pulsehomes.bg. Точно съвпадение няма. |
| Изравнен ли е DKIM с домейна в From: (да/не, защо) | Да: d=unicreditbulbank.info е същият като в From: || Да за подписа d=pulsehomes.bg. Вторият подпис (d=sendgrid.info) не е изравнен, но DMARC стига един изравнен. |

### 1.4 От подписа до ключа в DNS

| | Писмо A | Писмо B |
|---|---|---|
| d= и s= от DKIM-Signature | d=unicreditbulbank.info, s=default (два подписа, и двата с този ключ) || d=pulsehomes.bg, s=kl2 (и d=sendgrid.info, s=smtpapi) |
| Командата, която пуснах | `dig TXT default._domainkey.unicreditbulbank.info +short` || `dig TXT kl2._domainkey.pulsehomes.bg +short` |
| Има ли ключ (p=...)? | Да: `v=DKIM1; k=rsa; p=MIGfMA0GCSq…` (RSA 1024 бита, днес се препоръчват 2048) || Да: CNAME към kl2.domainkey.u161779.wl030.sendgrid.net, `k=rsa; t=s; p=MIIBIjANBgkq…` (RSA 2048 бита) |

### 1.5 Подателят

| | Писмо A | Писмо B |
|---|---|---|
| SPF записът на домейна от плика (изход) | `v=spf1 ip4:109.160.9.0/24 include:_spf.marketing-communications.info include:_netblocks.whiteimage.eu ip4:195.68.201.23/24 ip4:195.68.201.24/24 -all`: 109.160.9.38 е в първия блок || `info.pulsehomes.bg` е CNAME към `u161779.wl030.sendgrid.net`: `v=spf1 include:sendgrid.net ~all` |
| DMARC записът на домейна в From: (изход) | `v=DMARC1; p=reject; rua=mailto:dmarc-aggr@unicreditbulbank.info; pct=100; ruf=mailto:dmarc-forensic@unicreditbulbank.info; fo=0:d:s; aspf=r; adkim=r;` || `v=DMARC1; p=none`: само наблюдение и без rua=, т.е. никой не получава отчети |
| Дата на регистрация на домейна (whois) | 08.07.2014 (регистратор PDR Ltd.; DNS сървъри при Akamai) || 19.12.2023 (активиран 20.12.2023; регистрант Balkan Asset Management EAD, София, на същия адрес като Pulse Homes; DNSSEC неактивен) |
| Прилича ли на позната марка? На коя и по какво се различава? | Да, на UniCredit Bulbank, чийто основен домейн е unicreditbulbank**.bg**, а тук е **.info**. Не е двойник: на официалния сайт банката изрежда @unicreditbulbank.info сред адресите, от които праща писма. || Не: не имитира друга марка. Pulse Homes е български строителен предприемач (адрес в София), а домейнът си е собствен. В DNS има `klaviyo-site-verification=V2BKeB`, същият номер като `X-Kmail-Account: V2BKeB` в писмото. |

### 1.6 Присъдата

Писмо A: **истинско**, защото SPF, DKIM и DMARC минават и са изравнени с unicreditbulbank.info, домейнът е регистриран от 2014 г., политиката му е `p=reject`, а банката сама посочва @unicreditbulbank.info на официалния си сайт като свой адрес за писма.

Писмо B: **истинско, но нежелано (реклама)**, защото SPF, DKIM и DMARC минават и са изравнени с pulsehomes.bg през официално настроените записи за Klaviyo/SendGrid, т.е. наистина е пратено от Pulse Homes; в Спам е заради съдържанието и масовото изпращане, не заради подправяне. Слабото място е `p=none` на pulsehomes.bg: подправено писмо от info@pulsehomes.bg също не би било спряно.

## Част 2. Може ли някой да прати писмо от името на pochivka.bg?

Изходите от командите са в `domein-izhodi.txt` (заявки на 10.12.2026, 03:40–03:42 UTC, през публичния резолвер на Google), резултатът от internet.nl е в `internet-nl.png`.

### 2.1 Записите

| # | Какво | Резултат (запис или „няма“) | Оценка |
|---|---|---|---|
| 1 | MX: пощенските сървъри | `pochivka.bg. MX 0 mx.pochivka.bg.` → 83.222.185.155 | Един собствен пощенски сървър, без резервен. Само IPv4 (internet.nl: няма IPv6 за MX). |
| 2 | SPF: записът и окончанието му | `v=spf1 +ip4:78.128.2.5 +ip4:78.128.2.17 +ip4:91.230.194.82 +ip4:83.222.185.155 a:bgstay.com a:node01.bgstay.com a:node03.bgstay.com a mx -all` | Добре: окончание `-all`, т.е. никой извън списъка няма право да праща. 5 DNS заявки при проверка (под лимита от 10). Разрешени са и сървъри на bgstay.com, т.е. и те могат да пращат от името на pochivka.bg. |
| 3 | DMARC: политиката p= и има ли rua= | `v=DMARC1;p=quarantine;pct=100;rua=mailto:dkim_report@pochivka.bg;ruf=mailto:dkim_fail@pochivka.bg;` | Добре, но не най-строго: `p=quarantine` за 100% от писмата, неминалите отиват в Спам. Има `rua=` (обобщени отчети) и `ruf=` (отчети за всеки неуспех). Следващата стъпка е `p=reject`. |
| 4 | DNSSEC: има ли DS запис | няма DS (отговорът „няма“ е подписан от bg., AD=true); няма DNSKEY | Липсва. Домейнът не е подписан, отговорите за pochivka.bg (вкл. MX) могат да бъдат подменени в кеша на резолвер. internet.nl: DNSSEC existence – failed. |
| 5 | MTA-STS: има ли _mta-sts и файла с политиката | `_mta-sts.pochivka.bg` TXT: няма; `https://mta-sts.pochivka.bg/.well-known/mta-sts.txt` пренасочва към началната страница; `_smtp._tls` (TLS-RPT): няма | Липсва. Изпращащите сървъри не са задължени да ползват TLS към mx.pochivka.bg. |
| 6 | DANE: има ли TLSA за MX (от internet.nl или dig) | `_25._tcp.mx.pochivka.bg TLSA`: NXDOMAIN; internet.nl: DANE existence – failed | Липсва (и не може да има без DNSSEC). STARTTLS има, но нападател по пътя може да го махне. |
| 7 | internet.nl: резултатът за поща в проценти | **70%**: IPv6 ✗, DNSSEC ✗, DMARC/DKIM/SPF ✓, STARTTLS и DANE ✗, RPKI ✓ | Защитата срещу подправяне на подателя е наред; транспортът и подписването на DNS не са. |

### 2.2 Присъдата

По таблицата от слайда „Присъдата: може ли From: да се подправи?“:

Подправено писмо с From: от pochivka.bg: **стига до Спам**, защото DMARC политиката е `p=quarantine` с `pct=100`: писмо от чужд сървър не минава SPF (окончание `-all`, сървърът не е в списъка) и няма валиден DKIM подпис на pochivka.bg, значи DMARC не минава и получателят го слага в Спам. Не се отказва още при SMTP, защото политиката не е `p=reject`.

Какво остава дори при най-добрата политика (двойници, подправено име): DMARC пази само точния домейн. Двойник като `pochivka-bg.com` или `poch1vka.bg` е напълно законен и минава всички проверки; подправено име („Почивка.бг“ <…@gmail.com>) също минава, защото DMARC проверява домейна, не името. Освен това пробит истински акаунт на служител праща писма, които наистина са от pochivka.bg. Без DNSSEC и MTA-STS/DANE нападател по пътя може и да отклони или прочете входящата поща към фирмата.

### 2.3 Препоръката към управителя

Днес измамник може да прати писмо, което изглежда като от адрес на Почивка.бг, и пощенските услуги ще го сложат в папка Спам, но все пак ще го доставят; клиент, който провери Спама, може да плати по фалшиво „потвърждение на резервация“. Предлагам защитата срещу фалшиви писма да се затегне от „в Спам“ до „отказ“, след като две до четири седмици се прегледат отчетите, които фирмата вече получава, за да не се спре истинска поща от някоя наша услуга. Също така да се включи цифровият подпис на домейна при регистратора и при Cloudflare (DNSSEC), за да не може някой да подмени адреса на пощенския ни сървър, и да се публикува правило „приемам поща само по защитена връзка“ (MTA-STS). Трите промени са настройки, без нов софтуер: около един ден работа на ИТ администратора и няколко дни наблюдение. Отделно е добре да се проверява веднъж месечно кой е регистрирал домейни, които приличат на нашия.

## Задача по желание: двойниците на домейна

Не е изпълнена: `dnstwist --registered --mxcheck pochivka.bg` прави стотици DNS заявки и в тази сесия нямах среда, от която да го пусна.

| Колко двойника са регистрирани | Колко имат MX | Най-новият (име и дата) |
|---|---|---|
| — | — | — |

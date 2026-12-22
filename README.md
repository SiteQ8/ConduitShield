<!-- logo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/about/logo-dark.svg">
    <img src="docs/about/logo.svg" height="84" alt="ConduitShield">
  </picture>
</p>
<!-- /logo -->

# ConduitShield

A model of a security console for an industrial network: nine views of an invented plant, built on the zones and conduits of IEC 62443. Use it to study how such a console should read, to teach with, or to show a supplier what you expect from one.

[![The overview: the plant drawn from level 5 down to level 0, with the conduits between its zones, the alerts of the day and the usual pattern of traffic](docs/screenshots/overview.webp)](https://siteq8.github.io/ConduitShield/)

Nothing here is connected to a plant. There is no collector and no database behind the page, and every figure on it is a sample.

## Open it

The console is at [siteq8.github.io/ConduitShield](https://siteq8.github.io/ConduitShield/). It is one page, so a copy on your machine works as well:

```bash
git clone https://github.com/SiteQ8/ConduitShield.git
cd ConduitShield/docs
python3 -m http.server 8000      # then open http://localhost:8000
```

## The nine views

| View | The question it answers | Address |
|---|---|---|
| Overview | Which conduit was broken today, and what else happened | `#overview` |
| Assets | What is on the network, and which version does it run | `#assets` |
| Conduits | What may pass between two zones, and what passed against the rule | `#segment` |
| Access | Who is connected from outside, who approved it, and is it recorded | `#access` |
| Vulnerabilities | Which published weaknesses apply here, and what is being done | `#vuln` |
| IoT devices | Has a sensor earned its place on the network | `#iot` |
| Detection | Which techniques in ATT&CK for ICS have a rule, and which have none | `#detect` |
| Incidents | What to do next, and who holds the evidence | `#incident` |
| Standards | Where the plant stands against six references | `#comply` |

![The incidents view: six steps after an unauthorised write to a controller, the active incidents and the evidence](docs/screenshots/incidents.webp)

## The rules behind it

- **Listen, do not scan.** The inventory is built from a copy of the traffic, because a scan can stop a controller.
- **A zone and a conduit come first.** Every alert, session and incident names the level it belongs to.
- **The process before the network.** No step in an incident stops a machine before the operations team has said that the plant is safe.
- **A vendor is a visitor.** Remote access has a purpose, an approval and a recording.

## The first move

| Case | First move |
|---|---|
| Unauthorised write to a controller | Isolate the source, then confirm that the process is safe before touching the controller |
| Ransomware near the plant | Cut the conduit to the office network, then check the DMZ |
| A change in controller logic | Freeze engineering access and compare the program with the approved copy |
| Unsafe traffic between zones | Check the effect on the process, then block at the conduit |
| A vendor session taken over | End the session and list every change it made |
| An unknown device | Close its switch port and find out what it reached |

## The protocols it names

| Protocol | Port | Reference | Where it is found |
|---|---|---|---|
| Modbus/TCP | 502 | IEC 61158 | Controllers, RTUs, sensors |
| DNP3 | 20000 | IEEE 1815 | Substations, water |
| S7comm | 102 | Siemens | S7 controllers |
| EtherNet/IP | 44818 | IEC 61158 | Rockwell controllers |
| OPC UA | 4840 | IEC 62541 | Operator stations, SCADA, historians |
| BACnet/IP | 47808 | ISO 16484-5 | Buildings |
| IEC 60870-5-104 | 2404 | IEC 60870 | Power grids |
| MQTT | 1883 | ISO/IEC 20922 | Sensors |
| CoAP | 5683 | RFC 7252 | Small IoT devices |
| TriStation | 1502 | Schneider Electric | Safety systems |
| PROFINET | | IEC 61158 | Siemens automation |
| Foundation Fieldbus | | IEC 61158 | Process instruments |

## What is real in it

The CVE numbers and the products they belong to, the technique numbers of ATT&CK for ICS (version 20) and the names of the standards are real. The plant, its devices, its scores and its incidents are invented, and vendor names only describe the kind of device.

<!-- about -->
## The author and the book

<a href="https://cyberingulf.3li.info/"><img src="docs/about/books-en.webp" width="360" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

ConduitShield is by [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait who leads security architecture at one of the largest financial institutions in the country and chairs cybersecurity risk committees in the financial sector in Kuwait and the Arabian Gulf.

Its information is used to update his textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/). The plant in Figure 14.1, from which readers draw zones and conduits, is compared with this screen whenever IEC 62443 or the OT controls of a Gulf state change. It adds:

- A vendor’s remote session, with who approved it and whether it was recorded (chapter 11, Security Architecture in Practice)
- A plant drawn by its zones and conduits, with what each conduit allows and what broke the rule (chapter 14, Critical Infrastructure and Operational Technology)
- The steps after an unauthorised write to a controller, in which the safety of the process comes first (chapter 19, Security Operations, Threat Intelligence and Incident Response)

The [About page](https://siteq8.github.io/ConduitShield/about/) shows where each of these lands in the book.

<br clear="both">

<div dir="rtl">

## عن الأداة والكتاب

<a href="https://gulfcyber.3li.info/"><img src="docs/about/books-ar.webp" width="360" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

&rlm;ConduitShield نموذج لشاشة تراقب أمن مصنع افتراضي، بنيت على المناطق والقنوات في معيار IEC 62443، وهو لمن يدرس أمن الأنظمة الصناعية أو يكتب متطلبات شاشة مثلها.

الأداة من إعداد [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات يقود هندسة الأمن في إحدى كبرى المؤسسات المالية في الكويت، ويرأس لجانا لمخاطر الأمن السيبراني في القطاع المالي في الكويت والخليج العربي.

تستخدم معلومات الأداة في تحديث كتابه [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/).

يقابل رسم مستويات المصنع ومناطقه في الكتاب بهذه الشاشة كلما تغير معيار IEC 62443 أو ضوابط الأنظمة التشغيلية في إحدى دول الخليج العربي.

- جلسة مورد يتصل عن بعد، ومن وافق عليها وهل سجلت (الفصل 6، الهوية والمصادقة وإدارة الصلاحيات)
- مصنع مرسوم بمناطقه وقنواته، ومع كل قناة ما يسمح بمروره وما خالفه (الفصل 12، أمن الأنظمة الصناعية وإنترنت الأشياء)
- خطوات التعامل مع أمر كتابة غير مصرح به إلى وحدة تحكم، وأولها سلامة العملية (الفصل 15، الاستجابة للحوادث والتحقيق الرقمي)

في [صفحة عن الأداة](https://siteq8.github.io/ConduitShield/about/ar/) موضع كل إضافة من فصول الكتاب.

<br clear="both">

</div>
<!-- /about -->

## License

MIT. See [LICENSE](LICENSE).

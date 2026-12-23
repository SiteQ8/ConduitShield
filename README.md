# <img src="docs/about/mark.svg" width="36" height="36" alt="" align="center"> ConduitShield

<!-- film -->
![Ten seconds of ConduitShield: conduit C-05 with its five violations and the alert of 14:23 about a write from an unknown address, then the rule of the conduit, the technique in ATT&CK and the six steps that follow](docs/about/flow.gif)

A model of the console that watches the security of a plant. Follow one write from an unknown address to the rule that stopped it and the six steps after it.

**[Open it](https://siteq8.github.io/ConduitShield/)** | [How it works](https://siteq8.github.io/ConduitShield/about/) | [بالعربية](#بالعربية)
<!-- /film -->

Nine views of an invented plant, built on the zones and conduits of IEC 62443. Use it to study how such a console should read, to teach with, or to show a supplier what you expect from one.

Nothing here is connected to a plant. There is no collector and no database behind the page, and every figure on it is a sample.

## Keep a copy

The console is one page, so a copy on your machine works as well:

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
## In my textbook

<a href="https://cyberingulf.3li.info/"><img src="docs/about/books-en.webp" width="280" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

The zones and conduits of a plant are in the chapter on operational technology of my textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/), and the six steps are in the one on security operations. When IEC 62443 changes, I check the figure in the book against this console.

ConduitShield is the work of [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait. [My other tools](https://github.3li.info/)

<br clear="both">

<div dir="rtl">

## بالعربية

<!-- film-ar -->
نموذج لشاشة تراقب أمن مصنع، تتبع فيه أمر كتابة من عنوان مجهول حتى القاعدة التي أوقفته والخطوات الست بعده.

**[افتحها](https://siteq8.github.io/ConduitShield/)** | [شرحها](https://siteq8.github.io/ConduitShield/about/ar/)
<!-- /film-ar -->

<a href="https://gulfcyber.3li.info/"><img src="docs/about/books-ar.webp" width="280" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

مناطق المصنع وقنواته في فصل أمن الأنظمة الصناعية من كتابي [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/)، والخطوات الست في فصل الاستجابة للحوادث، وإذا تغير معيار IEC 62443 راجعت رسم الكتاب على هذه الشاشة.

&rlm;ConduitShield من عمل [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات في الكويت، و[هذه بقية أدواتي](https://github.3li.info/ar/).

<br clear="both">

</div>
<!-- /about -->

## License

MIT. See [LICENSE](LICENSE).

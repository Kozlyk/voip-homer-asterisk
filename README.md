# Homer a Asterisk (HEP) – diagnostika SIP

**Autor:** Ladislav Kozel  
**Předmět:** VoIP I, VŠB–TU Ostrava  
**Téma:** 4 – Homer a Asterisk (HEP)

**[Webová dokumentace projektu](https://koz0384-voip.netlify.app/)** · **[Záložní videoukázka](https://youtu.be/4BVSde7JF94)**

## Cíl a výsledky

Propojil jsem Asterisk s Homerem přes HEP a zkoušel, podle čeho se v zachycené SIP komunikaci dají rozlišit tři poruchy. Při pokusech jsem používal PhonerLite jako linku `6001` a MicroSIP jako linku `6002`.

| Scénář | Co se ukázalo | Důkaz |
| --- | --- | --- |
| Selhání registrace | Při chybném hesle se opakovalo `401`. Po vrácení správného hesla nová registrace skončila `200 OK`. | [Zápis z registrací](docs/dukazy/registrace.txt) · [Registrace po opravě](docs/dukazy/registrace-po-oprave.png) |
| Nesoulad kodeků | PhonerLite nabídl PCMU, G.722 a G.729. Asterisk měl pro linku 6001 povolený jen PCMA a hovor na 7000 odmítl odpovědí `488`. | [Nabídka SDP](docs/dukazy/kodeky-nabidka-sdp.png) · [Odpověď 488](docs/dukazy/kodeky-nesoulad.png) · [Export SIP komunikace z Homeru (PCAP)](docs/dukazy/kodeky-nesoulad-sip.pcap) |
| Jednosměrné audio | Hovor na 7602 se spojil. Poslechem jsem ověřil, že PhonerLite slyšel MicroSIP, zatímco MicroSIP neslyšel PhonerLite. | [SIP záznam](docs/dukazy/audio-demo.png) · [Zápis z poslechu](docs/dukazy/audio.txt) |

U jednosměrného audia dokládá Homer sestavení hovoru a poslech dokládá směr zvuku. Při pokusu jsem tlumil zvuk v Asterisku pomocí `MUTEAUDIO(in)`.

## Spuštění na Windows

Laboratoř běží v Docker Desktopu s WSL 2. Asterisk a Homer jsou dva projekty Docker Compose. Při prvním nastavení je potřeba připravit [Homer 7](https://github.com/sipcapture/homer7-docker/tree/master/heplify-server/hom7-prom-all), připojit službu `heplify-server` do společné Docker sítě `voip-hep` a podle [vzoru HEP konfigurace](lab/asterisk/hep.conf.example) vytvořit lokální `lab/asterisk/hep.conf` s adresou příjemce HEP. [Konfigurace laboratoře na webu](https://koz0384-voip.netlify.app/#konfigurace)

Po přípravě obou projektů a spuštění Homeru otevři PowerShell v kořeni tohoto repozitáře:

```powershell
docker compose up -d --build
docker compose exec asterisk asterisk -rx "core show version"
docker compose exec asterisk asterisk -rx "pjsip show contacts"
docker compose exec asterisk asterisk -rx "module show like res_hep"
```

Oba SIP klienty připoj přes UDP k `127.0.0.1:15060`. Homer otevři na [localhost:9080](http://localhost:9080). Údaje pro klienty jsou v [návodu pro Windows](START-WINDOWS.md).

## Ruční SIP ukázka

| Vytočené číslo z linky 6001 | Co ověřit |
| --- | --- |
| `6002` | Přijmi hovor v MicroSIPu a ověř zvuk oběma směry. |
| `7000` | Promluv do mikrofonu. Asterisk vrátí hlas jako ozvěnu. |
| `7602` | Přijmi hovor v MicroSIPu a zkus oba směry. Z linky 6001 do 6002 hlas neprojde. |

Pro hovor vyber v Homeru **SIP - call** a hledej podle času a volaného čísla. Pro registraci použij **SIP - registration**. Po ukázce zastav každý projekt příkazem `docker compose stop` z jeho složky.

## Podklady v repozitáři

- [Prostředí laboratoře](lab/prostredi.md)
- [Ověření přenosu SIP zpráv přes HEP](lab/homer.md)
- [Zápis z prvního hovoru](lab/baseline.md)
- [Konfigurace Asterisku a dialplan](lab/asterisk/)
- [Snímky a textové důkazy](docs/dukazy/)

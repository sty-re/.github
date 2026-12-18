<p align="center">
  <a href="https://github.com/sty-re/styr" title="Styr"><img src="grafik/symbol-styr.svg" width="80" alt="Styr"></a>
  &nbsp;&nbsp;
  <a href="https://github.com/sty-re/styr-homeassistant" title="Styr für Home Assistant"><img src="grafik/symbol-homeassistant.svg" width="80" alt="Styr für Home Assistant"></a>
  &nbsp;&nbsp;
  <a href="https://github.com/sty-re/styr-waage" title="Styr-Waage"><img src="grafik/symbol-waage.svg" width="80" alt="Styr-Waage"></a>
</p>

<h1 align="center">Styr</h1>

<p align="center"><b>Der Haushalt im Griff.</b><br>
Einkaufsliste, Vorrat, Essensplan und Rezepte für alle im Haushalt,<br>
in Home Assistant oder auf dem eigenen Server.</p>

<p align="center">
  <a href="https://sty.re">sty.re</a> ·
  <a href="https://docs.sty.re">Doku</a> ·
  <a href="https://github.com/sty-re/styr">Quellcode</a>
</p>

<table align="center">
  <tr>
    <td align="center" width="25%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="grafik/heute-dunkel.png">
        <img src="grafik/heute-hell.png" width="170" alt="Heute: das Essen des Tages und was dafür fehlt">
      </picture><br><b>Heute</b>
    </td>
    <td align="center" width="25%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="grafik/liste-dunkel.png">
        <img src="grafik/liste-hell.png" width="170" alt="Einkaufsliste nach Abteilungen des Ladens">
      </picture><br><b>Einkaufsliste</b>
    </td>
    <td align="center" width="25%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="grafik/vorrat-dunkel.png">
        <img src="grafik/vorrat-hell.png" width="170" alt="Vorrat nach Orten mit Mindestmengen">
      </picture><br><b>Vorrat</b>
    </td>
    <td align="center" width="25%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="grafik/essen-dunkel.png">
        <img src="grafik/essen-hell.png" width="170" alt="Essensplan der Woche mit dem, was noch fehlt">
      </picture><br><b>Essensplan</b>
    </td>
  </tr>
</table>

Styr ist eine selbst gehostete Web-App für den Haushalt. Eine Einkaufsliste
für alle, ein Vorrat, der mitzählt, ein Essensplan, der die Woche gegen den
Vorrat rechnet, und Rezepte mit Kochmodus. Styr läuft als App auf dem
Home-Bildschirm von iPhone und iPad, ohne App Store und ohne Cloud.

## Die Teile

| Repo | Was | Stand |
|:---:|---|---|
| <a href="https://github.com/sty-re/styr"><img src="grafik/symbol-styr.svg" width="48" height="48" alt=""></a><br>[**styr**](https://github.com/sty-re/styr) | Die App selbst: SvelteKit und PostgreSQL, als Docker-Abbild `ghcr.io/sty-re/styr`. Dazu die Website [sty.re](https://sty.re) und die Doku [docs.sty.re](https://docs.sty.re) | im Einsatz |
| <a href="https://github.com/sty-re/styr-homeassistant"><img src="grafik/symbol-homeassistant.svg" width="48" height="48" alt=""></a><br>[**styr-homeassistant**](https://github.com/sty-re/styr-homeassistant) | Styr als App in Home Assistant OS mit eigener Datenbank, dazu die Integration: Einkaufsliste als To-do-Liste, Essensplan als Kalender, Vorrat als Sensoren, Aktionen und Assist | im Einsatz |
| <a href="https://github.com/sty-re/styr-waage"><img src="grafik/symbol-waage.svg" width="48" height="48" alt=""></a><br>[**styr-waage**](https://github.com/sty-re/styr-waage) | Eine Küchenwaage mit Display, die über WLAN mit Styr spricht: Platinen, Gehäuse und Firmware für den ESP32 | Entwurf |

## Installieren

**In Home Assistant:** Die App bringt ihre Datenbank mit, steht in der
Seitenleiste, und die Integration richtet sich von selbst ein.

[![Styr in Home Assistant hinzufügen](https://my.home-assistant.io/badges/supervisor_addon.svg)](https://my.home-assistant.io/redirect/supervisor_addon/?addon=caed59fb_styr&repository_url=https%3A%2F%2Fgithub.com%2Fsty-re%2Fstyr-homeassistant)

**Mit Docker:**

```sh
curl -O https://raw.githubusercontent.com/sty-re/styr/main/docker/docker-compose.yml
docker compose up -d
```

Danach läuft Styr auf Port 3000. Alles Weitere, von HTTPS über die Anmeldung
mit OpenID Connect bis zur Sicherung, steht in der
[Anleitung](https://docs.sty.re/installation/).

## Rund um Styr

- [**Scanstation**](https://docs.sty.re/scanstation/): Ein Tablet oder Raspberry Pi mit Handscanner am Vorratsregal bucht, was herausgenommen und eingeräumt wird.
- [**Siri und Kurzbefehle**](https://docs.sty.re/kurzbefehle-und-api/): „Auf die Liste“ trägt ein, ohne die App zu öffnen. Dahinter steht eine offene API.
- [**Styr-Waage**](https://sty.re/waage/): Beim Kochen zeigt sie, was abzuwiegen ist, im Vorrat wiegt sie nach, wie viel noch da ist.

<p align="center">
  <a href="https://sty.re/waage/"><img src="grafik/waage.jpg" width="600" alt="Zwei Styr-Waagen auf einer Arbeitsplatte, Rendering"></a>
</p>

## Mitmachen

Fehler und Wünsche als Issue im jeweiligen Repo, Änderungen als Pull Request.
Wie man Styr lokal ohne Postgres und ohne Anmeldedienst startet, steht unter
[Mitwirken](https://docs.sty.re/mitwirken/).

Software unter AGPL-3.0, die Hardware der Waage unter CERN-OHL-S-2.0.

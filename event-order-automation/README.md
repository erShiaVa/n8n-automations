<h1>Event Order-Automation</h1>

<p>Ein n8n-Workflow, der aus Event-Anfragen automatisch Angebotsentwürfe macht: Anfrage auslesen, Preis berechnen, Kunden anlegen, Angebot vorbereiten. Der Mensch prüft und entscheidet.</p>

<p align="center">
  <img src="docs/screenshots/01-workflow.png" width="800" alt="Workflow in n8n">
</p>

<h2>Auf einen Blick</h2>

<table>
  <tr>
    <td><strong>Ziel</strong></td>
    <td>Aus jeder Event-Anfrage automatisch einen geprüften Angebotsentwurf machen</td>
  </tr>
  <tr>
    <td><strong>Technik</strong></td>
    <td>n8n · Gmail · sevDesk</td>
  </tr>
  <tr>
    <td><strong>Ablauf</strong></td>
    <td>Läuft täglich um 13:00 und 14:00 Uhr</td>
  </tr>
  <tr>
    <td><strong>Sicherheit</strong></td>
    <td>Nichts geht automatisch an den Kunden, jedes Angebot wird vorher geprüft</td>
  </tr>
  <tr>
    <td><strong>Status</strong></td>
    <td>Im Einsatz</td>
  </tr>
</table>

<h2>Ausgangslage</h2>

<p>Kunden fragen Events über ein Formular auf der Website an. Bisher musste ich jede Anfrage von Hand bearbeiten: lesen, Preis ausrechnen, Kunden in sevDesk suchen oder anlegen, Angebot schreiben. Das war zeitaufwendig und fehleranfällig:</p>

<ul>
  <li>Tippfehler beim Übertragen der Daten.</li>
  <li>Zuschläge wie Wochenende oder Feiertag wurden leicht vergessen.</li>
  <li>Jede Anfrage kostete erneut Zeit.</li>
</ul>

<h2>Lösung</h2>

<p>Ein Workflow übernimmt die Vorarbeit:</p>

<ul>
  <li><strong>Anfrage auslesen:</strong> Name, Datum, Gästezahl, Dauer und Ort aus der Gmail-Nachricht.</li>
  <li><strong>Preis berechnen:</strong> nach festen Regeln für Becher, Personal, Transport sowie Wochenend- und Feiertagszuschlag. Ohne KI, dadurch jedes Mal gleich und nachvollziehbar.</li>
  <li><strong>Kunden abgleichen:</strong> in sevDesk finden oder neu anlegen. sevDesk wird nur bei neuen Anfragen abgefragt.</li>
  <li><strong>Angebot vorbereiten:</strong> als Entwurf in sevDesk, dazu eine Mail an mich mit Link zum Prüfen.</li>
  <li><strong>Fehler melden:</strong> Problemfälle bekommen ein Gmail-Label und werden per Mail gemeldet.</li>
</ul>

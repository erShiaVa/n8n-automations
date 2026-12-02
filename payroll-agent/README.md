<h1>Payroll Agent</h1>

<p>Ein n8n-Workflow, der Lohnabrechnungen automatisch aufteilt, einzeln verschlüsselt und an die richtigen Mitarbeitenden verschickt. Datenschutz steht an erster Stelle.</p>

<p align="center">
  <img src="docs/screenshots/01-workflow.png" width="800" alt="Workflow in n8n">
</p>

<h2>Auf einen Blick</h2>

<table>
  <tr>
    <td><strong>Ziel</strong></td>
    <td>Lohnabrechnungen jeden Monat sicher und automatisch an die richtigen Personen verschicken</td>
  </tr>
  <tr>
    <td><strong>Technik</strong></td>
    <td>n8n · Google Sheets · Gmail · eigener Docker-Dienst (qpdf) zum Teilen und Verschlüsseln</td>
  </tr>
  <tr>
    <td><strong>Datenschutz</strong></td>
    <td>Teilen und Verschlüsseln laufen lokal, jede Abrechnung ist mit einem persönlichen Passwort geschützt</td>
  </tr>
  <tr>
    <td><strong>Ablauf</strong></td>
    <td>Startet, sobald die ZIP-Datei vom Steuerbüro im Ordner liegt</td>
  </tr>
  <tr>
    <td><strong>Status</strong></td>
    <td>Mit Testdaten erfolgreich getestet</td>
  </tr>
</table>

<h2>Ausgangslage</h2>

<p>Das Steuerbüro schickt alle Lohnabrechnungen als eine große PDF in einer ZIP-Datei. Jede Person soll nur ihre eigene Abrechnung bekommen, und zwar geschützt. Von Hand hieß das jeden Monat, für jede Person:</p>

<ul>
  <li>PDF aufteilen und Dateien umbenennen.</li>
  <li>Jede Datei mit einem Passwort versehen.</li>
  <li>Mail schreiben und verschicken.</li>
</ul>

<h2>Lösung</h2>

<p>Ich lege die ZIP-Datei in einen Ordner, den Rest erledigt der Workflow:</p>

<ul>
  <li><strong>Auslesen:</strong> ZIP im Arbeitsspeicher entpacken, Personalnummer, Name und Monat aus jeder Seite lesen.</li>
  <li><strong>Zuordnen:</strong> über eine Google-Tabelle zu den Mitarbeitenden. Wer nicht in der Liste steht, bekommt nichts.</li>
  <li><strong>Verschlüsseln und versenden:</strong> jede Abrechnung mit persönlichem Passwort. Das Passwort steht nie in der Mail.</li>
  <li><strong>Kontrollieren:</strong> Ein Versandprotokoll verhindert doppelten Versand. Zum Schluss gibt es eine Zusammenfassung (versendet, ignoriert, Fehler).</li>
  <li><strong>Aufräumen:</strong> Alte Dateien werden nach 5 Tagen automatisch gelöscht.</li>
</ul>

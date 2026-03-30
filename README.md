# ads-
Ads-Kampagne richtig einstellen

## Landingpage – Lead-Formular

`index.html` enthält die Landingpage mit einem vollständig funktionierenden Lead-Formular.

### Problem (behoben)
Die Ads-Anzeige erzielte über einen Monat hinweg keine Leads, obwohl Klicks registriert wurden.  
Ursache: Die Landingpage verfügte über **kein funktionsfähiges Kontaktformular**, sodass Besucher keine Anfrage hinterlassen konnten.

### Lösung
- Responsives HTML-Formular mit clientseitiger Validierung erstellt
- Pflichtfelder: Name, E-Mail, Thema, Datenschutz-Zustimmung
- Nach erfolgreichem Absenden: Bestätigungshinweis statt leerem Formular
- Fehlerbehandlung mit verständlichen deutschen Fehlermeldungen

### Formular-Endpunkt konfigurieren
Setzen Sie das `data-endpoint`-Attribut am `<form>`-Tag auf Ihre Formular-URL  
(z. B. Formspree, Netlify Forms oder eigene API):

```html
<form id="leadForm" data-endpoint="https://formspree.io/f/IHRE_ID" novalidate>
```

Ohne gesetzten Endpunkt zeigt das Formular nach dem Absenden nur die Erfolgsmeldung  
(geeignet für Tests).

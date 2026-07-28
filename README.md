# padio-sign-done

Statische Abschlussseite für den Signaturablauf von **PADio** (Prototyp).

Nach einer qualifizierten Signatur (ID Austria) leitet der Signaturanbieter das Smartphone der
unterschreibenden Person hierher weiter. Die Seite liegt bewusst **außerhalb** von PADio: so muss
der PADio-Server nicht öffentlich erreichbar sein — den Abschluss holt er sich per Polling beim
Anbieter, es gibt keinen Rückkanal von außen.

**Live:** https://martinmader.github.io/padio-sign-done/

## Inhalt anpassen

Optionale URL-Parameter überschreiben die Standardtexte:

| Parameter | Wirkung |
|---|---|
| `titel`  | Überschrift (auch Seitentitel im Tab) |
| `text`   | Haupttext |
| `detail` | Zusatzzeile in Monospace (z.B. Vorgangsnummer) |

Beispiel:

```
https://martinmader.github.io/padio-sign-done/?titel=Niederschrift%20signiert&detail=GZ%20PAD/26/0815
```

Parameter werden ausschließlich als **Text** gesetzt (`textContent`, nie `innerHTML`) — Markup in
der URL wird angezeigt, nicht ausgeführt.

## Eigenschaften

Eine einzige Datei, keine externen Ressourcen, kein Tracking, Hell-/Dunkelmodus, mobil-tauglich,
`noindex`.

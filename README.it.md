# WinRust in italiano

Questa edizione indipendente di [WinRust](https://github.com/HuhDept/WinRust) aggiunge l’italiano all’installazione, alla barra delle applicazioni, alla ricerca file, alle impostazioni e agli altri componenti.

**[Scarica WinRust 0.8.8 per Windows 10 e 11 x64](https://github.com/iomars1983/WinRust-it/raw/17e6bc6f70c101ba46ced38975f162f6a82a813a/dist/WinRust-0.8.8-IT-x64.7z)** · [Guida completa alla 0.8.8](https://github.com/iomars1983/WinRust-it/blob/0bc2587b5a4de3acc76392af12f11dd178bb6790/ITALIANO.md)

## Primo avvio

1. Estrai l’archivio `.7z` con 7-Zip o un programma compatibile e leggi `LEGGIMI.txt`.
2. Apri `WinRust.exe`. Se manca una preferenza salvata, il programma riconosce l’italiano di Windows per Italia e Svizzera.
3. Per cambiare lingua, seleziona **Italiano** dal menu in alto a destra. Puoi controllare i testi dell’installatore prima di confermare l’installazione dei componenti.

> [!WARNING]
> L’eseguibile richiede i privilegi di amministratore ed è privo di firma digitale. L’installazione della 0.8.8 non è stata provata su Windows. Alcuni plugin sostituiscono parti dell’interfaccia o disattivano servizi di sistema. Prova prima in una macchina virtuale. Un aggiornamento ufficiale potrebbe sovrascrivere i file tradotti.

## Versioni disponibili

| Versione | Contenuto | Verifiche |
| --- | --- | --- |
| [0.8.8 italiana](https://github.com/iomars1983/WinRust-it/tree/0bc2587b5a4de3acc76392af12f11dd178bb6790) | Pacchetto x64 con eseguibile, guida e licenze | I 12 file estratti dall’archivio corrispondono byte per byte al pacchetto ZIP di partenza. |
| [0.8.9 italiana](https://github.com/iomars1983/WinRust-it/tree/39521827b2034e1e0c92864ddb70ea6bd8033d28) | Sorgenti nel ramo principale | [Compilazione e test su Windows x64 e ARM64](https://github.com/HuhDept/WinRust/actions/runs/51706100344) superati. |

## Verifica del download

Nella cartella del download, apri PowerShell ed esegui il comando seguente.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\WinRust-0.8.8-IT-x64.7z'
```

Confronta il risultato con il valore dell’archivio. Dopo l’estrazione puoi ripetere il controllo per `WinRust.exe` oppure usare `SHA256.txt` incluso nel pacchetto.

| File | SHA-256 |
| --- | --- |
| `WinRust-0.8.8-IT-x64.7z` | `866700bb6d1612b417e3ca86f39d313185ff53f93254580dd97ea4c202eeb065` |
| `WinRust.exe` | `bf0cc47ff37001bf2cc5fbad63dc4d3a45d2227159599d3b9e6fba85e6b38b3b` |

## Compilazione della 0.8.9

Su Windows, prepara Rust e gli strumenti di compilazione indicati in [CONTRIBUTING.md](CONTRIBUTING.md). Dalla cartella principale del progetto esegui questi comandi in PowerShell.

```powershell
python -X utf8 scripts\check-it.py
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\build-all.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\check.ps1
```

Il programma di installazione compilato si trova in `target\release\plugin-launcher.exe`.

[Documentazione del progetto](README.md) · [Licenza MIT](LICENSE-MIT) · [Licenza Apache 2.0](LICENSE-APACHE) · [Licenza dei dati Unicode italiani](plugins/topbar/LICENSE-UNICODE-IT)

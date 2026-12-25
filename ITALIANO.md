# WinRust 0.8.8 in italiano

Edizione personalizzata per Windows 10 e 11 x64, basata sui sorgenti WinRust 0.8.8. Le altre dodici lingue restano disponibili.

## Primo avvio

Apri WinRust.exe dal pacchetto per Windows. Il programma di installazione richiede i diritti di amministratore. Questa compilazione non è firmata digitalmente.

Se non hai già scelto una lingua, WinRust usa la lingua di visualizzazione di Windows. Riconosce l’italiano di Italia e Svizzera. Per cambiarla, apri il menu in alto a destra e scegli **Italiano**. Puoi anche usare **Impostazioni barra → Lingua** oppure **Impostazioni → Personalizzazione → Lingua dell’interfaccia**.

Il programma salva la scelta in %ProgramData%\WinRust\lang.txt con il codice it. I componenti aggiornati leggono il file durante l’esecuzione. Riapri eventuali menu o finestre che mostrano ancora la vecchia lingua.

## Se WinRust è già installato

Apri l’eseguibile di questa edizione, scegli **Italiano** e usa **Aggiorna…** per i componenti già presenti. Controlla la selezione prima di confermare. I vecchi eseguibili non contengono le nuove traduzioni. La pagina **Scelta personalizzata** consente anche di disinstallare componenti togliendo il segno di spunta.

Una futura versione ufficiale potrebbe sostituire i file di questa edizione e perdere la traduzione. Le impostazioni degli aggiornamenti automatici sono quelle originali del progetto.

## Prima di confermare

Per vedere l’interfaccia dell’installatore basta aprirlo e scegliere la lingua. Non occorre installare alcun componente. Alcuni plugin sostituiscono parti di Windows o disattivano servizi. La funzione **Rimuovi app** è irreversibile. Leggi gli avvisi del programma e prova le sostituzioni di sistema in una macchina virtuale prima di usarle sul PC principale.

## Verifiche

Sono stati controllati i testi, i segnaposto, i tasti di scelta rapida, il cambio di lingua, le ricerche in italiano e la struttura dei file eseguibili. L’interfaccia e l’installazione non sono state provate su un PC Windows.

## Ricompilazione dai sorgenti

Il progetto originale prevede Windows x64, Rust stabile con toolchain MSVC, strumenti di compilazione C++ e Windows SDK. Per verificare la traduzione con Python 3 e generare il programma dalla cartella del progetto, usa questi comandi in PowerShell.

~~~powershell
python -X utf8 scripts\check-it.py
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\build-all.ps1
~~~

Lo script originale crea target\release\plugin-launcher.exe con i componenti incorporati. Puoi rinominarlo WinRust.exe. Per verificare il progetto su Windows puoi eseguire scripts\check.ps1.

L’eseguibile distribuito con questa edizione è stato compilato da Linux con Rust e LLVM-MinGW per x86_64-pc-windows-gnullvm. Le opzioni di caricamento differito delle DLL sono state adattate al linker LLVM in fase di compilazione. Le istruzioni qui sopra seguono la procedura nativa del progetto per Windows.

Le etichette italiane di emoji e simboli derivano dai dati Unicode CLDR 48.0.0 con integrazioni per le voci mancanti. Vedi plugins/topbar/LICENSE-UNICODE-IT.

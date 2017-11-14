# Notes for future self (and maybe someone else)

## English version

Soon

## Italian version
Più che una wiki, è una collezione di appunti sul progetto e sull'idea, che saranno utili al me stesso del futuro e forse a qualcun altro.

Ho realizzato questo software per poter controllare automaticamente il bilanciamento delle parentesi in query molto grandi.

La reale necessità era questa, però mi è sembrato subito interessante poter aggiungere, oltre al controllo sulle parentesi tonde (le uniche possibile nelle query) anche le quadre, le graffe e le angolari.

Successivamente, ho aggiunto la possibilità di parametrizzare per quali tipologie di parentesi controllare il bilanciamento.

Quello che ho fatto è stato aggiungere la voce di menù:

`string checkRoundBrackets = "Check round brackets";`

`PluginBase.SetCommand(3, checkRoundBrackets, toggleCheckRoundBrackets, true);`

`toggleCheckRoundBrackets` è la funzione di toggle del controllo delle parantesi tonde e quello che fa è semplicemente invertire il valore di verità della proprietà `checkRoundBrackets`.

Così facendo, è stato possibile decidere per quali tipi di parentesi controllare.
Ogni volta che notepad++ veniva aperto, però, bisognava impostare i flag dal menù.

Ovviamente, ho risolto il problema salvando le impostazioni dell'utente.

Per fare questo, a ogni chiamata alle funzioni toggle, chiamo anche 
`PluginBase.toggleCheckMenuItem(3, checkRoundBrackets);`

Questo metodo fa 2 cose:
* cambiare il valore del flag nel menù con la chiamata `Win32.CheckMenuItem(menu, _funcItems.Items[funcItemID]._cmdID, Win32.MF_BYCOMMAND | (isChecked ? Win32.MF_CHECKED : Win32.MF_UNCHECKED));`
* salvare tutti i valori del menù nel file ini facendo `Win32.WritePrivateProfileString(Main.PluginName, item._itemName, item._init2Check ? "1" : "0", IniFilePath);`

A questo punto rimaneva solo da cambiare la costruzione del menù all'avvio, andando a recuperare i valori dal file ini: `PluginBase.SetCommand(3, checkRound, toggleCheckRoundBrackets, Win32.GetPrivateProfileInt(PluginName, checkRound, 1, PluginBase.IniFilePath) > 0);`
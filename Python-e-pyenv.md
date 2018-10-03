## Installazione di pyenv
### macOS
_pyenv_ è un semplice gestore di versioni per Python
Per installare _pyenv_ su un sistema operativo macOS è necessario installare Homebrew seguendo [la guida sul sito ufficiale](https://docs.brew.sh/Installation).
Successivamente dobbiamo installare pyenv aprendo il terminale e digitando il seguente comando:

`brew install pyenv`

A questo punto possiamo installare una versione di Python 3 in pyenv utilizzando il seguente comando:

`CFLAGS="-I$(xcrun --show-sdk-path)/usr/include" pyenv install -v 3.7.0`

In questo caso ho installato la versione 3.7.0 di Python in quanto, al momento in cui sto scrivendo è la più recente.

Per rimuovere la versione di Python appena installata invece dovrete utilizzare:

`pyenv uninstall 3.7.0`



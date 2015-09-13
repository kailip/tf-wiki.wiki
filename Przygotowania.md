#TF
Do pełnego działania skryptów, wymagany jest klient TinyFugue z wbudowaną obsługą Pythona oraz GMCP. Można go ściągnąć [tutaj](https://github.com/mahakam/tf).
## Instalacja TF'a
Instalacja wymaganych pakietów:

    apt-get install build-essential gcc libc-dev libpcre3-dev python-dev libncurses5 libncurses5-dev easy_install
    easy_install requests

Instalcja klienta:
    
    git clone git@github.com:mahakam/tf.git  
    cd tf
    ./configure --enable-gmcp --enable-python
    make
    make install
## Instalacja mappera
## Instalacja skryptów

# PuTTY
Aby klawisze funkcyjne, a także ich kombinacje z przyciskami ALT i/lub SHIFT działały jak należy, w ustawieniach PuTTY należy zmienić domyślne opcje: **Terminal -> Keyboard** ustawić **Xterm R6**

# Arkadia
Aby w pełni cieszyć się z dobrodziejstw skryptów, należy ustawić na Arkadii następujące opcje:  
`opcje szerokosc 0`  
`opcje kolory wylacz`  
`opcje kondycja rozszerzona`
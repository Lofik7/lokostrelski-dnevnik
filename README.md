# Lokostrelski dnevnik

Aplikacija za vnos in analizo lokostrelskih treningov.

## iPhone

Mapa `docs` vsebuje različico, ki se iz Safarija doda na začetni zaslon: https://lofik7.github.io/lokostrelski-dnevnik/

Podatki ostanejo v telefonu.

## Android

Prenos: https://github.com/Lofik7/lokostrelski-dnevnik/raw/main/docs/prenos/Lokostrelski_dnevnik.apk

`posodobitev.lok` aplikacija prenese sama ob zagonu, preveri podpis in jo uporabi ob naslednjem odprtju. Datoteke ne spreminjaj ročno, ker podpis potem ni več veljaven.

Repozitorij vsebuje samo kodo aplikacije, brez rezultatov in dnevniških vpisov.

Različica: 35

## Skupna tekma

Rezultati udeležencev potujejo šifrirano (AES-GCM, ključ iz kode tekme) prek javnih brezplačnih posrednikov MQTT. Ti nimajo zagotovljene razpoložljivosti, zato je vsak rezultat vedno najprej shranjen na telefonu.

Koda tekme je štirimestna zaradi hitrega vnosa, zato šifriranje ne varuje pred nekom, ki preizkuša vse kode. Uporabljajte vzdevke.

V eni tekmi je največ 60 udeležencev. Ko je polna, se zaklene (od različice 17). Vsak udeleženec ob vstopu dobi zaporedno številko mesta, zato vsi telefoni izračunajo isti seznam.

Welcome to the CookieSK wiki!

# Efekty
<code>send json %string% to %players%</code>
przyklad:
<code>command /json:
    trigger:
        send json "broadcast||ttp:by %player%" to all players</code>
wysyla wiadomosc json do gracza(graczy)
**Wymagania: 
* Skript 2.2
* json script (https://www.spigotmc.org/resources/json-sk.8851/)**

<code>(reload|rl) script %string%</code>
przyklad:
<code>command /reloadme:
    trigger:
        reload script "%script%"</code>
przeladowuje dany skrypt
**Wymagania: 
* Skript**

<code>(dye|colo[u]r) armo[u]r of %entity% %color%</code>
przyklad:
<code>command /colour:
    trigger:
        equip player with all leather armour
        colour armour of player red</code>
kolorowuje zbroje jakiegos moba (cala zbroje)
**Wymagania: 
* Skript**

<code>kill %entity% by void</code>
przyklad:
<code>on damage of pig:
    if attacker is a player:
        kill attacker by void
        cancel event</code>
zabija moba poprzez otchlan
**Wymagania: 
* Skript**

# Wyrazenia
<code>cookiesk version</code>
przyklad:
<code>command /csk:
    trigger:
        send "CookieSK version: %cookiesk version%"</code>
zwraca wersje cookiesk

<code>random letter</code>
_przyklad:_
<code>command /code:
    trigger:
        send "Your code: %random letter%%random letter%%random letter%%random letter%</code>
zwraca losowa litere (a-z)

<code>random color</code>
_przyklad:_
<code>command /code:
    trigger:
        send "Your code: %random color%%random letter%%random letter%%random letter%%random letter%</code>
zwraca losowy kolor

<code>repeat %integer% [times] %string%</code>
_przyklad:_
<code>command /repeatfivetimesmynickname:
    trigger:
        set {_} to name of player
        send "%repeat 5 times {_}%</code>
powtarza kilka razy to samo (w powyzszym przykladzie to zwroci sriskelssriskelssriskelssriskelssriskels)

<code>random loc[ation] of %location%</code>
_przyklad:_
<code>command /mylocation:
    trigger:
        send "%rounded loc of player%</code>
zwraca zaokroglona lokalizacje gracza (zamiast x: 12.62, y: 60, z: 236.3 bedzie x: 13, y: 60, z: 236)

<code>random loc[ation] of %location% without xyz</code>
_przyklad:_
<code>command /mylocation:
    trigger:
        send "%rounded loc of player without xyz%</code>
zwraca zaokroglona lokalizacje gracza bez x y z (zamiast x: 13, y: 60, z: 236 bedzie 13, 60, 236)

<code>(complete|first) [un]capitalization of %string%</code>
_przyklad:_
<code>command /mynick:
    trigger:
        send "%complete capitalization of "%name of player%"%</code>
robi ze wszystkich duzych liter wszystkie male, lub z wszystkich malych pierwsza duza, lub z wszystkich malych wszystkie duze (wyzej wyjdzie SRISKELS zamiast sriskels)
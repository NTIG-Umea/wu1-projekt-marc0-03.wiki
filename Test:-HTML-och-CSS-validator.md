# HTML TEST
jag testa först mitt hela HTML och fick 7 fel, där 6 av dom var av samma typ.


Mitt första fel var i:
img src="http://cdn.onlinewebfonts.com/svg/img_80159.png" alt="MENU" height="20" width="auto" style="margin-left: 12px; margin-top: 12px;">

Felet sa att jag borde ha width inuti "style" delen, jag förstår inte helt varför detta behövdes ändras men efter jag tog in "width" inuti fick jag inget problem


De andra 6 problemen var:
Bad value **[images\Joahanes.png]** for attribute **[src]** on element **[img:]** Backslash ("\") used as path segment delimiter.
img src="images\Joahanes.png" alt="yep" class="Heads">

Det jag glömde här var att mellan "imgages" och "Johanes" ska det vara "/" inte "\"


***
# CSS TEST
Jag testade först mitt hela CSS dokument och fick 2 fel av samma typ


Felet var som följande:
Egenskap [margin-block-end] finns inte : [0.5rem]

Det enda jag behövde göra för att fixa problemet var att istället för att det stod [margin-block-end: 0.5rem] ändrade jag det till [margin-bottom: 8px]
# Operaatiovahvistimet

Operaatiovahvistin eli operaatiovahvistinpiiri (op-amp) on elektroninen komponentti, jota käytetään sähköisten signaalien vahvistamiseen ja käsittelyyn.

Operaatiovahvistimessa on kaksi sisääntuloa: ei-invertoiva sisääntulo (+) ja invertoiva sisääntulo (-). Lisäksi operaatiovahvistimessa on yksi lähtö.

## Invertoiva vahvistin

Invertoivassa vahvistimessa tulosignaali kytketään vastuksen kautta operaatiovahvistimen invertoivaan sisääntuloon.

Ei-invertoiva sisääntulo kytketään maahan.

Takaisinkytkentävastus yhdistää operaatiovahvistimen lähdön invertoivaan sisääntuloon.

Invertoivan vahvistimen vahvistus lasketaan kaavalla:

A = -Rf / Rin

Rf on takaisinkytkentävastus ja Rin on sisääntulovastus.

Miinusmerkki tarkoittaa, että lähtösignaali on vastakkaisvaiheinen tulosignaaliin nähden.

## Esimerkkilasku

Sisääntulovastus Rin = 1000 Ω.

Takaisinkytkentävastus Rf = 5000 Ω.

Vahvistus on:

A = -5000 / 1000 = -5

Jos sisääntulojännite on 2 V, lähtöjännite lasketaan:

Uout = A * Uin

Uout = -5 * 2 V = -10 V

Lähtöjännite on siis -10 V, jos operaatiovahvistimen käyttöjännitteet mahdollistavat tämän.

## Ei-invertoiva vahvistin

Ei-invertoivassa vahvistimessa tulosignaali kytketään positiiviseen sisääntuloon.

Ei-invertoivan vahvistimen vahvistus lasketaan kaavalla:

A = 1 + Rf / Rg

Tässä Rf on takaisinkytkentävastus ja Rg on invertoivan sisääntulon ja maan välinen vastus.

Ei-invertoivan vahvistimen lähtösignaali on samanvaiheinen tulosignaalin kanssa.

## Operaatiovahvistimien käyttötarkoitukset

Operaatiovahvistimia käytetään esimerkiksi mittauspiireissä, äänenvahvistimissa, suodattimissa ja anturisignaalien käsittelyssä.

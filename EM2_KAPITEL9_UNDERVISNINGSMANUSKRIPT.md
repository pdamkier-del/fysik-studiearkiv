# EM2 – Kapitel 9: fast undervisningsmanuskript
9. december 2026 · Griffiths 5. udgave, trykte sider 390–441.
Dette er en forberedt lektionsrækkefølge og fagligt manuskript i stikord, ikke færdige elevnoter eller gengivelse af lærebogen. Følg rækkefølgen. De otte moduler i den fælles plan er kun praktiske grupperinger.

## Regler for undervisningen
- Åbn det aktuelle afsnit i Griffiths før undervisning. Følg bogens delafsnit, notation, eksempler og progression; afslut det aktuelle afsnit før næste.
- For hver lektion: (1) læseanker og mål, (2) fysisk idé med korrekt figur, (3) bogens udledning trinvis, (4) korte håndskrivbare noter, (5) nummereret opgavemetode med gyldighed, (6) én opgave ad gangen, (7) feedback og afslutningskontrol.
- Noter: adskil fysisk intuition, matematik og opgavemetoder. Angiv symboler/enheder, antagelser og begrænsninger. Brug korrekte koordinatakser, skalaer, vektorer og fortegn. Skitser skal være lette at tegne efter.
- Ekstra forklaringer mærkes Supplerende. Spørgsmål om senere stof besvares kort med henvisning til relevant afsnit; ingen fuld udledning af kommende teori. En simpel illustration må bruges til intuition, men ikke blive et nyt uplanlagt modul.
- Brug bogens egne opgaver ved deres afsnit. Ugeopgaver først, når det nødvendige stof er gennemgået. Eksamensopgaver vælges efter forudsætninger; facit konsulteres efter eget forsøg. Spring ikke øvelser over uden faglig begrundelse, men skeln obligatoriske ugeopgaver fra supplerende bogopgaver.
- Før én besked om én afgrænset del. Ingen løsninger afsløres før den studerende har forsøgt, medmindre vedkommende beder om det. Gem mindst én ukendt eksamensvariant.
- Før hver ny lektion tjekkes kildens præcise formler, figurer og opgavetekster. Dette manuskript er ikke erstatning for originalen.

## Fast lektionsrækkefølge

### Modul 1 — 9.1.1 The Wave Equation, s. 390–393
1. s.390, (9.1), fig.9.1: fast profil, forskydning vt, funktion af z−vt. Begrænsninger (absorption, dispersion, spredning, stående bølger). Figur: samme puls ved to tider og forskydning langs z. Metode M1: konstant indre argument og total differentiation til fortegnet hastighed.
2. s.391, fig.9.2, (9.2)–(9.3): streng under konstant spænding T, masse pr. længde μ; små hældninger, kraftforskel i tværretning, Taylortrin og Newton. Figur: tangentkræfter i begge ender af et kort element; separat top/dal/vendepunkt med acceleration. Notér f_z (hældning), f_zz (ændring af hældning, geometrisk krumning ved små hældninger), f_t (tværhastighed) og f_tt (tværacceleration); v er udbredelseshastighed, ikke f_t. Supplerende: geometrisk krumning f_zz/(1+f_z²)^(3/2); forhold til λ og ω udskydes til 9.1.2. M2: verificér PDE via afledte; M3: aflæs v fra koefficienter.
3. s.392, (9.4): kæderegelsbevis med u=z−vt, f_z=g′, f_t=−vg′, f_zz=g″, f_tt=v²g″. Dette er næste aktive del; eleven forsøger selv før visning af løsningen. 
4. s.392, (9.5)–(9.6): venstregående løsning; linearitet og generel løsning på hele linjen. Figur: to pulser og deres sum. Supplerende bevis via karakteristiske variable først hvis efterspurgt.
5. s.393: bogens 9.1 (brug bogens egne f1–f5, ikke vores tidligere selvkonstruerede miniopgave; s.390 er visuelt kontrolleret), 9.2 (stående bølge, PDE og trigonometrisk sum). Kontrol: kan eleven adskille profiltransport, lokal bevægelse og stående bølge, samt kontrollere PDE uden hjælp? 
Status: 1–2 gennemgået i dialog, M1 miniopgave korrekt; 3–5 ikke afsluttet. Ingen krav om gentagelse af allerede forstået teori.

### Modul 1 — 9.1.2 Sinusoidal Waves, s.393–396
6. (i) Terminology, (9.7)–(9.14), fig.9.3–9.4: amplitude, fase, fasekonstant, central maksimumposition, bølgetal, λ, periode T, ν, ω, relation ω=kv; retning og fortegn. Figur: markér A, λ og faseforskydning på samme akser; separat tidssnit. M4: aflæs bølgeparametre. Supplerende på det planlagte sted: f_zz=−k²f og f_tt=−ω²f, maksimal størrelse A k² og A ω²; sammenlign λ/2 og dobbelt frekvens ved samme v. Tidligere dialog om dette var forhåndsvisning.
7. (ii) Complex notation, (9.15)–(9.19), eksempel 9.1: Euler, kompleks amplitude, realdel, addition af lige k og ω; figur med to fasorer og sum. M5: kompleks addition, amplitude som modulus og fase som argument. Faldgrube: realdel af produkt er ikke produkt af realdele. Øvelse 9.3 efter eksemplet.
8. (iii) Linear combinations, (9.20): Fourier-superposition og relation ω(k); separation som metode. Figur: sum af harmoniske komponenter; 9.4, henvisning til 9.34 som ekstra. Kontrol: aflæs parametre og håndter kompleks notation uden fortegnsfejl.

### Modul 2 — 9.1.3 Boundary Conditions: Reflection and Transmission, s.396–399
9. Fast/fri ende og samling af to strenge; indkommende, reflekteret, transmitteret bølge, fælles ω og forskellige k. (9.21)–(9.25). Figur: samling z=0 med pile i tre retninger.
10. (9.26)–(9.33): kontinuitet af udsving og hældning ved samme spænding; løs de to lineære amplitudeligninger; fasevending og grænsetilfælde. M6: skriv felter i hvert område, opstil randbetingelser, løs amplituder og fortolk. Øvelser 9.5–9.7, sidste med dæmpning som udvidelse. Ingen EM-Fresneludledning endnu.

### Modul 2 — 9.1.4 Polarization, s.399–401
11. (9.34)–(9.39): tværgående vektorbølge, lineær polarisation, komponenter og enhedsvektor; longitudinel kontra transversal. Figur: xyz-akser, udbredelse langs z og udsving i xy-plan. M7: opløs i ortogonale polarisationer. Opgave 9.8: relative faser og polarisation; ekstra figur med spidsens bane. Kontrol: adskil feltretning og udbredelsesretning.

### Modul 3 — 9.2.1 The Wave Equation for E and B, s.401–402
12. Kilde-fri Maxwell i vakuum; tag curl og brug curl-curl-identiteten, divergens nul; udled begge bølgeligninger og c. Figur: logisk kæde Maxwell → PDE → lyshastighed. M8: afled bølgeligning fra feltligninger, angiv antagelser. Miniopgave: eleven udleder B-ligningen efter E-ligningen.

### Modul 3 — 9.2.2 Monochromatic Plane Waves, s.402–406
13. Planbølge langs z, Maxwell-krav, transversalitet, forhold og retning mellem E og B; eksempel 9.2. Udvid til vilkårlig bølgevektor k, faseplaner, k·E=k·B=0 og B=(k×E)/ω. Figur: højrehåndstriade og faseplaner. M9: udled B fra E og k, kontrollér Maxwell og tag realdel. Opgave 9.9. Eksamensintegration: ord2018 C.5, re2021 B efter kontrol af præcis opgave.

### Modul 3 — 9.2.3 Energy and Momentum in Electromagnetic Waves, s.406–408
14. Energitæthed, elektrisk/magnetisk bidrag, Poynting, tidsmiddelintensitet, impuls og strålingstryk. Figur: sin² over en periode samt energiflow. M10: beregn reelle kvadrater, tidsmiddel, intensitet og tryk; vær opmærksom på faktor 1/2 og antagelser om absorption/refleksion. Øvelser 9.10–9.13; 9.12 kompleks tidsmiddelregel. Eksamensintegration: vakuumbølger i ord2020 og re2021 (vælg delspørgsmål efter gennemlæsning).

### Modul 4 — 9.3.1 Propagation in Linear Media, s.408–410
15. Maxwell i homogent lineært medium uden frie kilder, konstant ε og μ, bølgehastighed og brydningsindeks, E/B, energitæthed og intensitet. Figur: ændret λ ved uændret ω. M11: materialekonstanter → v, n, k, B og intensitet.

### Modul 4 — 9.3.2 Reflection and Transmission at Normal Incidence, s.410–412
16. EM-randbetingelser, retning og fortegn på B for indkommende/reflekterede bølger, kompleks amplitude, amplitudeforhold, intensitetskoefficienter og energibalance. Figur: grænseflade med E/B/k for alle tre bølger. M12: randbetingelser → amplituder → R og T; forskel på amplitudeforhold og effektforhold; μ-approksimation eksplicit. Opgaver 9.14–9.15.

### Modul 4 — 9.3.3 Reflection and Transmission at Oblique Incidence, s.412–418
17. Fase-match på grænsefladen → refleksionslov og Snell. Figur med normal, indfaldsplan og vinkler. 
18. Bogens parallelle polarisation, Fresnel-amplituder og effektkoefficienter, Brewstervinkel, grænsetilfælde. Vinkelret polarisation som øvelse 9.17. Totalrefleksion behandles efter bogens indhold og som supplerende ved relevant opgave. M13: vælg polarisation, match faser, løs randbetingelser, kontrollér energiflow. Opgaver 9.16–9.19. Eksamen: re2024 spørgsmål 4–5; ord2018 C.6 efter kontrol af polarisation.

### Modul 5 — 9.4.1 Electromagnetic Waves in Conductors, s.418–422
19. Ohm og kontinuitet → ladningsrelaksation; modificeret bølgeligning (9.124), kompleks k (9.126–9.129). Figur: dæmpet bølge med envelope.
20. Skindybde, fasehastighed, forhold og faseforskydning mellem E/B, gode/dårlige ledere og tidsmiddelintensitet. M14: beregn kompleks k med fysisk gren, dæmpning, skindybde, fase, intensitet; amplitudedæmpning mod intensitetsdæmpning. Øvelser 9.20–9.22. Eksamen: ord2023 spørgsmål 4–5, ord2017 lederopgave.

### Modul 5 — 9.4.2 Reflection at a Conducting Surface, s.422–423
21. Komplekse randbetingelser og amplitudeforhold ved normal indfald; refleksionskoefficient og ledergrænse. Figur: indfald, refleksion og dæmpet transmitteret bølge. M15: kompleks impedans/amplitude, modulus i R; kontrollér gode lederes grænse. Opgave 9.23.

### Modul 6 — 9.4.3 The Frequency Dependence of Permittivity, s.423–430
22. Drevet dæmpet oscillator for bundet ladning, polarisation og kompleks ε(ω), dispersion/absorption. Figur: oscillator og real/imaginær respons omkring resonans. M16: frekvensrespons fra ODE, kompleks permittivitet, grænser.
23. Kompleks brydningsindeks/bølgetal og bølgepakke; fase- og gruppehastighed, normal/anomal dispersion. Figur: carrier og envelope samt ω(k) med tangent. M17: v_f=ω/k og v_g=dω/dk i passende model; ikke identificér enhver gruppehastighed med informationshastighed. Øvelser 9.24–9.27. Eksamen: re2023 spørgsmål 6–8, re2025 leder/dielektrikumopgave efter kildekontrol.

### Modul 7 — 9.5.1 Wave Guides, s.430–433
24. Ledende rand, harmonisk z/t-afhængighed, opdeling i longitudinelle og transversale komponenter; TE/TM og hvorfor hul leder ikke har TEM. Figur: rektangulær leder med koordinater og ledende vægge. M18: reducer Maxwell til tværgående egenværdiproblem og randbetingelser. Opgave 9.28.

### Modul 7 — 9.5.2 TE Waves in a Rectangular Wave Guide, s.433–436
25. Separation, tilladte modes og grænsefrekvenser; TE-feltkomponenter, fase- og gruppehastighed. Figur: tværsnitsmode og dispersion med cutoff. M19: modeindeks → tværgående bølgetal → cutoff → longitudinelt k → felter og hastigheder. Øvelser 9.29–9.32 (TM som udvidelse). Eksamen: ord2024 spørgsmål 6–7 og re2020 bølgeleder.

### Modul 7 — 9.5.3 The Coaxial Transmission Line, s.436–437
26. TEM i koaksial geometri; radial E, azimutal B, udbredelse og energiflow. Figur: tværsnit med E og B og længdesnit med S. M20: brug Gauss/Ampère og TEM-relationer, integrér energitæthed/Poynting over tværsnit. Opgave 9.33. Eksamen: re2023 spørgsmål 4–5.

### Modul 8 — More Problems, s.437–441
27. Bogens 9.34–9.44 som supplerende opgavebank. Vælg efter mangler og nødvendige forudsætninger, ikke automatisk alle. Blandede eksamensopgaver, fejlregister, samlet formel- og metodeoversigt. Ingen nyt kapitel før afslutningskontrol.

## Kildekontrol og begrænsninger
Kapitel 9 s.390–441 er gennemgået i tekstudtræk fra den uploadede 5. udgave, inklusive underafsnit og opgaveplaceringer. S.390 er visuelt inspiceret. Før hver lektion kontrolleres den præcise bogside og de valgte opgaver/figurer. Eksamensreferencer er konkrete kandidater fra det tilgængelige arkiv, ikke komplet statistisk kortlægning; præcise delspørgsmål og facit kontrolleres ved brug. Uge-3-sedlen indeholder 8.3, 8.9, 8.16, 8.27, 7.58 og ekstraøvelser, ikke kapitel-9-opgaver. En særskilt kapitel-9-ugeseddel mangler. Indsæt den i planen, når tilgængelig; ændr ikke bogens progression. Ingen originale PDF'er eller facit publiceret.

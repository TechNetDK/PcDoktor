# PC Doktor til Windows

Find ud af, hvorfor pc’en er langsom, se hvem der har adgang, og få hjælp til at rette fejl. Vælg dansk eller engelsk og lyst eller mørkt tema direkte i programmet.

**[Hent PC Doktor til Windows x64](https://github.com/TechNetDK/PcDoktor/releases/latest/download/PcDoktor.exe)** · [Alle udgaver](https://github.com/TechNetDK/PcDoktor/releases) · [Kontrollér filen](https://github.com/TechNetDK/PcDoktor/releases/latest/download/SHA256SUMS.txt)

## Kom i gang

1. Gem PcDoktor.exe i en mappe, hvor du vil beholde programmet. Det virker uden separat installation af .NET.
2. Kontrollér filen før start. I PowerShell kan du bruge `Get-FileHash .\PcDoktor.exe` i mappen og sammenligne med SHA256SUMS.txt fra samme udgave. Filen er ikke signeret med et Windows-udgivercertifikat. Start kun en udgave, du stoler på.
3. Start programmet. Det beder om administratoradgang, fordi flere kontroller og reparationer kræver det. Begynd på Oversigt.

## Vælg den hjælp du har brug for

| Hvis du vil | Åbn |
| --- | --- |
| Se processor, hukommelse, Windows og ledig plads | Oversigt |
| Finde belastning og læse fejl fra Windows | Overvågning og Fejl-detektiv |
| Undersøge login, fjernadgang og brugere | Fjernadgang |
| Kontrollere firewall, Defender og opstart | Windows Sikkerhed |
| Finde opdateringer via Windows Update og winget | Opdater |
| Fjerne et program og gennemgå mulige rester | Afinstaller |
| Styre det, der starter med Windows | Opstart |
| Gennemgå midlertidige filer og cache | Oprydning |
| Reparere Windows og se tidligere handlinger | Reparation og Historik |

Gennemgå forslagene før du godkender dem. Tag en backup af vigtige filer. En afinstallation, en reparation eller en tømning af papirkurven kan ikke altid fortrydes. Nogle programmer skal opdateres gennem producenten.

PC Doktor supplerer din antivirus. En kontrol kan ikke bevise, at en pc er fri for indbrud. Et åbent fjernhjælpsprogram eller udgående trafik er heller ikke i sig selv tegn på misbrug. Afbrydelse af en forbindelse til Fjernskrivebord sletter ikke kontoen og spærrer ikke automatisk for nye login.

## Opdateringer og privatliv

PC Doktor søger ved start efter en nyere udgave på GitHub. Du vælger, om den skal installeres. Programmet kontrollerer opdateringslistens digitale signatur og filens SHA-256 før udskiftning. Ved programopdatering genstarter PC Doktor. Ved sprogskift kan den aktuelle side hente oplysninger igen.

Indstillinger, historik og gendannelsesdata ligger lokalt. Ved internetkontrol bruges ping og navneopslag. Programopdateringer bruger GitHub, Microsoft og relevante softwareleverandører. Se [privatliv](PRIVACY.md).

Denne side distribuerer Windows-udgaven. [Licens](LICENSE.txt)

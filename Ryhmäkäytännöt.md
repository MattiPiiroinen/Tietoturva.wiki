# Toimialueen ryhmäkäytäntö (Default Domain Policy)

**Toimialueen koskevaan ryhmäkäytäntön tehtiin seuraavat muutokset:**

* Tili lukittuu kolmesta virheellisestä salasanasta
* Lukituksen voidaan avata vain järjestelmänvalvojan toimesta
* Virheellisten salasanojen laskuri nollataan 24 tunnin välein
* Pakotettu uloskirjaus sallittujen kirjautumisaikojen ulkopuolella

## Skripti ryhmäkäytäntöjen dokumentointi

Ryhmäkäytännöt voi dokumentoida skriptin `GPO-raportti.ps1` avulla:

```Powershell

# Skripti tuottaa HTML-pohjaisen tiedoston ryhmäkäytännöistä

# Kysytään polku ja tiedoston nimi:

$Tiedosto = Read-Host "Mihin tallennetaan, anna polku ja nimi"

# Luodaan kaikki GPO:t sisältävä HTML- raportti

Get-GPOReport -All -ReportType html -Path $Tiedosto

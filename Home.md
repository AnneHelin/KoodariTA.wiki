# Python-ohjelmoijan työasema
Työasema on toteutettu VMWare-virtuaalikoneeseen, jossa on seuraavat asetukset:

| Asetus | Arvo |
|---|---|
Keskusmuisti (RAM) | 8 GB 
Kiintolevy (HDD) | 60 GB
Prosessoriytimiä | 4
Käyttöjärjestelmä (OS) | Windows 10 enterprise 64 bit 21H2 

## Sovellukset

Koneeseen asennettiin seuraavat sovellukset:

| Nimi | Käyttötarkoitus | Latauslinkki |
|---|---|---|
Draw.io dekstop | ICT-kaavioiden piistäminen | [https://github.com/jgraph/drawio-dekstop/releases]
ShareX | Kuvaruutukaappausten tekeminen ja muokkaminen | [https://getsharex.com/download]
Github Dekstop | Graafinen versionhallinta | [https://desktop.github.com/]
Visual Studio Code | ohjelmistoeditori | [https://code.visualstudio.com/download]
Git | Versiohallinnan ydintoimminnot | [https://git-scm.com/]
Python 3.9.13 | Python tulkki ja kehitystyökalut | [https://www.python.org/downloads]

Lisäksi asennettiin selaimia:
* Google Chrome
* Mozilla Firefox

## VisualStudio Code

Python-sovelluksia rakentaessa kannattaa luoda virtuualiympäristö, jolloin sovelluksell on oma erillinen Python-tulkki ja siihen liittyvät kirjastot. Virtuaaliympäristö luodaan komennolla: `python -m venv venv´


# MAIN APPLICATION 

# Ask user name
firstName = 'Anne'
likeCats = input('Pidätkö kissoista? (k/e)')
print('Morjensta', firstName)

if likeCats == 'k':
    print('Olet kissaihminen')
    
def nameLength(name):
    """Calculates lenght of the name

    Args:
        name (str): name of the person

    Returns:
        int: lenght of the name
    """
    lenght = len(name)
    return lenght  

# Calculate name lenght
length = nameLength(firstName)
print(firstName, 'snanssa on', length, 'kirjainta')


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
print(firstName, 'sanassa on', length, 'kirjainta')

# Tietovarastot

## Linkin vanhoihin repositoreihin

| Asiakokonaisuus | Repositorio |
|---|---|
kehitysympäristön asentaminen | [https://github.com/Raision-seudun-koulutuskuntayhtyma/VSCode-Python](https://github.com/Raision-seudun-koulutuskuntayhtyma/VSCode-Python)https://github.com/Raision-seudun-koulutuskuntayhtyma/VSCode-Python
PyQt5 käyttöliittymät | https://github.com/TiViOpetus/QtUIharjoituksia
Varastonhallintaohjeman suunnittelu | [https://github.com/Raision-seudun-koulutuskuntayhtyma/Varastohallinta](https://github.com/Raision-seudun-koulutuskuntayhtyma/Varastohallinta)
Varastohallintaohjelman työkalut | Warehousetools [https://github.com/Raision-seudun-koulutuskuntayhtyma/warehousetools](https://github.com/Raision-seudun-koulutuskuntayhtyma/warehousetools)
Konsollisovellus ja testaus | [https://github.com/Raision-seudun-koulutuskuntayhtyma/Painonhallinta/wiki](https://github.com/Raision-seudun-koulutuskuntayhtyma/Painonhallinta/wiki)



## Powershell-skriptien salliminen

Jotta käyttäjä voi suorittaa paikalliseen koneeseen tallennetuja skriptejä, hänen on annettava `Set-ExcecutionPolicy -ExecutionPolicuy RemoteSigned
`
'''
# SOVELLUKSEN PÄÄOHJELMA

# Kirjastojen ja modulien lataus
from calendar import c
import datetime
from inspect 

# Luokka-määritykset

class Person():
    """dostring for Classname"""
    def __init__(self, firstname, lastname):
        self.firstname = firstname'
'''
# PostgreSQL


Asennushakemisto: C:\Program Files\PostgreSQL\14
Datahakemisto:C:\Program Files\PostgreSQL\14\data
Pääkäyttäjä: 'postgre, salasana Q2werty
TCP-portinumero '5432'
Maa-asetus 'Finnish-Finland' 

'''
Installation Directory: C:\Program Files\PostgreSQL\14
Server Installation Directory: C:\Program Files\PostgreSQL\14
Data Directory: C:\Program Files\PostgreSQL\14\data
Database Port: 5432
Database Superuser: postgres
Operating System Account: NT AUTHORITY\NetworkService
Database Service: postgresql-x64-14
Command Line Tools Installation Directory: C:\Program Files\PostgreSQL\14
pgAdmin4 Installation Directory: C:\Program Files\PostgreSQL\14\pgAdmin 4
Stack Builder Installation Directory: C:\Program Files\PostgreSQL\14
Installation Log: C:\Users\AnneH\AppData\Local\Temp\install-postgresql.log
'''
## Laajennukset
* .net-tietokantaajuri: 'C:\Program Files (x86)\PostgreSQL\Npgsql'
* PGAgent: Windows-käyttäjätunnus 'postgres' ja salasana 'Q2werty'
* JDBC-ajuri 'C:\Program File
* PGBouncer-hakemisto:'C:\Program Files (x86)\PostgreSQL\pgJDBC'
* ODCB : 'C:\Program Files\PostgreSQL\psqlODBC'
* apace-port:  
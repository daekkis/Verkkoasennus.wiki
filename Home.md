# PXE-asennus
Silloin, kun halutaan asentaa suuri määrä työasemia, asennus voidaan tehdä siten, että kone hakee käynnistyessään asennusmedian verkossa olevalta palvelimelta. Samaa tekniikkaa voidaan käyttää myös erilaisten aktiivilaitteiden ja tiettyjen oheislaitteiden laiteohjelmistojen asentamiseen. Laitteessa on oltava verkkoliityntä, joka tukee **PXE**-verkkolatausta. **PXE**-(Preboot Execution System, pixie) on vakiintunut menetelmä, jossa laite, jolla ei ole käyttöjärjestelmää saa **DHCP**-palvelimelta käynnistyksen yhteydessä tiedon palvelimelta, jolta se voi ladata itselleen käyttöjärjelmän ja tarvitsemansa asetukset. Palvelimena on yleensä **TFTP**-palvelin (Trivial File Transfer Protocol), mutta jotkut valmistajat ovat antaneet omilleen totetuksilleen muita nimiä, esim. Microsoft kutsuu omaa ratkaisuaan **WDS**-palvelimeksi (Windows Deployment Server).

<img width="659" height="546" alt="image" src="https://github.com/user-attachments/assets/21ef9db4-d61e-495f-b0b7-3bb85f4b59e1" />

# DCHP-palvelin

DCHP-palvelin antaa työasemille niiden tarvitsemat IP-asetukset. PXE-käytössä on lisäksi määriteltävä, mistä osoitteesta asennusmedian sisältävät TFTP-palvelin löytyy sekä minkä niminen levytkuvatiedosto on. Lisäksi voidaan määritellä asetustiedostoja, jotka neuvovat, miten käyttöjärjestelmä pitää asentaa. Asetukset määritellään DHCP-lisäasetuksia (options). Yleisimmät lisäasetukset ilmenevät seuraavasta taulukosta:

| Numero | Nimi | Esimerkki |
|---|---|---|
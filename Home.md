# PXE-asennus
Silloin, kun halutaan asentaa suuri määrä työasemia, asennus voidaan tehdä siten, että kone hakee käynnistyessään asennusmedian verkossa olevalta palvelimelta. Samaa tekniikkaa voidaan käyttää myös erilaisten aktiivilaitteiden ja tiettyjen oheislaitteiden laiteohjelmistojen asentamiseen. Laitteessa on oltava verkkoliityntä, joka tukee **PXE**-verkkolatausta. **PXE**-(Preboot Execution System, pixie) on vakiintunut menetelmä, jossa laite, jolla ei ole käyttöjärjestelmää saa **DHCP**-palvelimelta käynnistyksen yhteydessä tiedon palvelimelta, jolta se voi ladata itselleen käyttöjärjelmän ja tarvitsemansa asetukset. Palvelimena on yleensä **TFTP**-palvelin (Trivial File Transfer Protocol), mutta jotkut valmistajat ovat antaneet omilleen totetuksilleen muita nimiä, esim. Microsoft kutsuu omaa ratkaisuaan **WDS**-palvelimeksi (Windows Deployment Server).

<img width="659" height="546" alt="image" src="https://github.com/user-attachments/assets/21ef9db4-d61e-495f-b0b7-3bb85f4b59e1" />

# DCHP-palvelin

DCHP-palvelin antaa työasemille niiden tarvitsemat IP-asetukset. PXE-käytössä on lisäksi määriteltävä, mistä osoitteesta asennusmedian sisältävät TFTP-palvelin löytyy sekä minkä niminen levytkuvatiedosto on. Lisäksi voidaan määritellä asetustiedostoja, jotka neuvovat, miten käyttöjärjestelmä pitää asentaa. Asetukset määritellään DHCP-lisäasetuksia (options). Yleisimmät Debian Linux lisäasetukset ilmenevät seuraavasta taulukosta:

| Lisäasetus | Esimerkki |
|---|---|
| next-server | next-server 192.168.253.20 |
| filename | filename prelinux.0" |

Lisäksi tarvitaan tarkemmat määritykset käynnistystiedoston lataamiseksi. Seuraavassa esimerkissä on asetustiedosto `/etc/dhcp/dhcp.conf`: kokonaisuudessaan:

```shell
 default-lease-time 600;
max-lease-time 7200;

allow booting;

# in this example, we serve DHCP requests from 192.168.253.(128 to 250)
# and we have a router at 192.168.253.2
subnet 192.168.253.0 netmask 255.255.255.0 {
  range 192.168.253.128 192.168.0.250;
  option broadcast-address 192.168.0.255;
  option routers 192.168.253.2;             # our router
  option domain-name-servers 192.168.253.10; # DNS-server address
  next-server 192.168.253.20;                # DHCP and TFTP server
  filename "pxelinux.0"; # setting a default, might be wrong for "non defaults"
}

group {
  next-server 192.168.253.20;                # DHCP and TFTP server
  host tftpclient {
    # attempt to provide better match for architecture and bootfile
    if option architecture-type = 00:07 {
      filename "debian-installer/amd64/bootnetx64.efi";
    } else {
      filename "pxelinux.0";
    }
  }
}
Pages 1
Find a page or section…
[Home](https://github.com/Raision-seudun-koulutuskuntayhtyma/Verkkoasennus/wiki)
[PXE-asennus](https://github.com/Raision-seudun-koulutuskuntayhtyma/Verkkoasennus/wiki#pxe-asennus)
[DHCP-palvelin](https://github.com/Raision-seudun-koulutuskuntayhtyma/Verkkoasennus/wiki#dhcp-palvelin)
Clone this wiki locally
https://github.com/Raision-seudun-koulutuskuntayhtyma/Verkkoasennus.wiki.git
Footer
© 2026 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
[Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
[Security](https://github.com/security)

```
# Changelog

## 0.117.0

- Správce domu může z aplikace připojit ovladač, například Loxone, i na dálku. Ostatní členové ne.

## 0.116.0

- Provozovatel uvidí, že hlášení domu o aktualizaci nejde přečíst a výsledek není známý.

## 0.115.0

- Dítě si ve svém pokoji změní topení o stupeň. Host si ve své místnosti nastaví topení jako dospělý, kromě časů plánu.

## 0.114.0

- Provozovatel se dozví, jak aktualizace dopadla, i když je hlášení domu příliš dlouhé.

## 0.113.0

- Když při stahování aktualizace vypadne internet, doplněk ji zkusí stáhnout znovu do půl minuty, ne až za hodinu. Při
  první instalaci to ukáže i na svém panelu.

## 0.112.0

- Když máš v aplikaci víc domů, odpověď z upozornění půjde do domu, ze kterého přišlo. Potřebuje k tomu novou verzi
  aplikace a Lussi core.

## 0.111.0

- Když Lussi hledá telefon nebo někdo volá o pomoc, telefon domu potvrdí, jestli opravdu zazvonil, i na dálku. Potřebuje
  k tomu novou verzi aplikace a Lussi core.

## 0.110.0

- U zásuvky, spínače nebo ventilátoru jde v aplikaci nastavit, jak běží, také přes Lussi, doma i na dálku. Podle toho
  „vypni všechno“ pozná, co má nechat zapnuté. Nastavuje to jen správce.

## 0.109.0

- Rolety jde v aplikaci spojit do skupiny a ovládat najednou také přes Lussi, doma i na dálku. Skupiny zakládá
  správce, dítě ovládá jen skupinu ve svých místnostech.
- Zařízení, která domácnost nepotřebuje vidět, může správce a dospělý v aplikaci skrýt.

## 0.108.0

- Návrhy rutin od Lussi jde v aplikaci přečíst, zapnout, upravit i odmítnout také přes Lussi, doma i na dálku. Smí to
  správce a dospělý.

## 0.107.0

- Aplikace umí přes Lussi ukázat, co je v domě zapnuté, a vypnout to, doma i na dálku. Každý vidí jen to, co smí.
- Když je mezi zapnutými věcmi něco, co patří k bezpečí domu, „vypnout všechno“ neproběhne a věci se vypínají
  po jedné.

## 0.106.0

- Světla v místnosti půjdou z aplikace nastavit tak, aby svítila podle obrazu televize.

## 0.105.0

- V detailu televize půjde použít ovladač, vypnout jen obrazovku a vybrat aplikaci i na další televizi v domě.
- Když si dům není jistý, jestli dva záznamy patří jedné televizi, zeptá se správce a odpověď si zapamatuje.

## 0.104.2

- Když se propojení nového člena s domem přeruší, třeba restartem, Lussi ho dokončí sama.

## 0.104.1

- Na nové centrále má správce svá práva hned po instalaci, restart Lussi agenta už není potřeba.

## 0.104.0

- Noční režim hlasového zařízení půjde nastavit z aplikace i přes Lussi agenta. Potřebuje novější verzi aplikace
  a Lussi core.

## 0.103.0

- Příprava na bezpečnější připojení Google Drive a OneDrive: přístup potvrdí telefon, který se přihlásil. Zatím je
  vypnutá a nic se nemění.

## 0.102.1

- Host v aplikaci neuvidí půdorys domu a dítě na něm uvidí jen zařízení svých místností.

## 0.102.0

- Příprava na připojení aplikace doma bez internetu. Zatím je vypnutá a nic se nemění.

## 0.101.0

- Názvy světel, zásuvek a dalších prvků jde změnit přímo v aplikaci. Smí to jen správce domu.

## 0.100.0

- Doplněk si sám zapne volbu Watchdog, aby ho Home Assistant po pádu znovu spustil. Vypnout ji jde v nastavení
  doplňku.

## 0.99.0

- Po výpadku internetu nebo proudu, s plným diskem i se špatně nastavenými hodinami se dům vrátí do normálu sám.

## 0.98.0

- Dům umí odkaz pro hosta, který ukáže jen vybraná zařízení, a odkaz jen ke čtení. V aplikaci se tahle volba
  objeví s její novější verzí.

## 0.97.0

- Půdorys domu uvidí v aplikaci i ostatní členové, dítě a host jen své místnosti. Kreslit ho může dál jen
  správce. Potřebuje novější Lussi v domě.

## 0.96.2

- Host v aplikaci nedostane seznam hlasových linek a hlasových zařízení domu.

## 0.96.1

- Host už v aplikaci nevidí kamery, kdo je doma, polohu telefonů ani kalendáře a nechodí mu upozornění domu.
- Dítě nevidí kamery ani polohu.
- Spínač, scéna nebo skript, který ovládá vrata, zámek nebo alarm, nejde z aplikace spustit ani novou cestou.
  Dokud v nastavení doplňku nepotvrdíš, že seznam bezpečí navíc je úplný, jdou z aplikace jen spínače, které
  správce převzal do Lussi.

## 0.96.0

- Beze změny, příprava na stránku pro hosta.

## 0.95.1

- Host už nemůže Lussi psát ani s ní mluvit z aplikace. Lussi by jinak splnila i povel pro místnosti, do
  kterých host přístup nemá.

## 0.95.0

- Lussi v domě umí hledat v Apple Music a roboti se můžou přihlásit ke knihovně kartiček přes Lussi cloud.

## 0.94.0

- Dům bez vlastního klíče pro upozornění je může posílat do telefonů členů přes Lussi cloud. Telefon k tomu
  potřebuje verzi aplikace, která se k upozorněním přes cloud umí přihlásit.

## 0.93.0

- Po přechodu na jiný kanál doplňku hlas dál používá nový doplněk, i když starý ještě zůstává nainstalovaný.

## 0.92.0

- Dítě může psát Lussi v aplikaci bez nastavení doplňku, jakmile dům má Lussi pro děti. Do té doby mu aplikace
  řekne, že Lussi pro děti teď nejede.

## 0.91.2

- Během schváleného servisního tunelu je na centrále otevřený port 22022, na kterém se ale nikdo z domácí
  sítě nepřihlásí. Po konci tunelu se port zavře.

## 0.91.1

- Po restartu Lussi core dostane dům aktuální seznam členů do pár minut, ne až za hodinu.

## 0.91.0

- Provozovatel uvidí, že se Supervisor centrály sám aktualizoval, a když něco přestane fungovat, pozná, jestli
  za tím je nová verze Home Assistantu.

## 0.90.0

- Aplikace při otevření domu a procházení místností už nenaráží na limit centrály, takže se údaje místností
  načtou celé a spojení se zbytečně neobnovuje.

## 0.89.0

- Technik Lussi se k centrále připojí jen tunelem, který schválíš v aplikaci, a jen na dobu jeho okna. Doplněk
  SSH nemá port do sítě domu a mimo okno neběží.

## 0.88.0

- Opravy a vylepšení.

## 0.87.0

- Lussi core dostane adresy a tokeny agenta sama, bez úprav `secrets.yaml`.
- Dětský agent a úlohy AI v domě bez vlastního klíče Anthropic běží přes Lussi cloud. Limity hlídá cloud podle
  domácnosti.

## 0.86.0

- Dům bez vlastního klíče k převodu řeči může mluvit s Lussi přes Lussi cloud. Limity hlídá cloud podle domácnosti.

## 0.85.2

- Obrazovka Zařízení bez místnosti v aplikaci se načte i přes Lussi agenta.

## 0.85.1

- Když centrálu přepojíš do jiného portu nebo dostane od routeru jinou adresu, aplikace ji doma najde do minuty
  bez restartu.

## 0.85.0

- Technik Lussi může po tvém schválení tunelu na dálku přečíst logy, restartovat doplňky a stáhnout diagnostiku
  bez nastavování na centrále. SSH běží jen po dobu schváleného tunelu a do sítě domu nemá port.

## 0.84.1

- Když centrálu připojíš do jiné sítě, aplikace ji doma najde do minuty.
- Zálohy na Google Drive nebo OneDrive obsahují i doplňky, takže z nich jde obnovit celá centrála.

## 0.84.0

- Hlas Lussi může na hlasových satelitech znít v plné kvalitě 24 kHz, až to podpoří i Lussi core.

## 0.83.0

- Nový doplněk Lussi agent (zmrazený) pro pilotní domy, které jedou na pevné ověřené verzi a dostávají jen
  opravy.

## 0.82.0

- Dům s jednou domácností funguje beze změny. Doplněk se připravuje na bytové domy, kde jedna centrála
  obslouží víc domácností a každá vidí jen svoje.

## 0.81.0

- Seznamy (třeba nákupní) se v aplikaci znovu živě aktualizují i u seznamů, které aplikace odebírá přes Lussi.

## 0.80.0

- V logu doplňku je u odmítnuté zprávy vidět role člena, což usnadní hledání chyb v oprávněních.

## 0.79.0

- Lussi agent už neodmítá přiřazení čidel k částem alarmu ani obnovení hudebního účtu z aplikace (doma i na
  dálku); funkce začnou fungovat, jakmile je bude umět i dům.

## 0.78.0

- Dům je připravený na technika s omezeným přístupem: uvidí jen stav zařízení, pas domu a údržbu a po skončení
  přístupu nic.

## 0.77.0

- Pokročilý režim s vlastním účtem správce v Home Assistantu už aplikace nenabídne. Volba „Vlastníkem HA je
  provozovatel“ zmizela, nic se nastavovat nemusí.

## 0.76.0

- Aplikace může ovládat dům novými příkazy Lussi core. Pravidla rolí zůstávají; zamykání z aplikace se zapisuje
  do auditu bezpečí.

## 0.75.0

- Opravy a vylepšení.

## 0.74.0

- Světlu jde v aplikaci nastavit plán (kdy se samo zapne a vypne) a pustit na něm scénu od výrobce.

## 0.73.0

- V aplikaci jde přejmenovat světlo a spojit světla jedné místnosti do společného světla. Po povelu aplikace
  ukáže, jestli světlo opravdu poslechlo.

## 0.72.0

- Správce může v aplikaci změnit, komu patří účet hudební služby.

## 0.71.0

- Aplikace může v domě s Lussi core nastavit odchod z domu, sdílet přítomnost, spravovat upozornění a data dětí
  a zobrazit strom zařízení.

## 0.70.0

- Opravy a vylepšení.

## 0.69.0

- V aplikaci jde uložit pořadí místností, přidávat a upravovat místnosti a oblasti domu, vyhledat nová
  zařízení a připojit výrobce.

## 0.68.0

- Lussi umí v odpovědích mluvit i hlasem Lukiho, když ho domácnost zvolí.

## 0.67.0

- Správce domácnosti si v aplikaci vybere, kam se zálohy ukládají, přenese na nové místo dosavadní zálohy a pak
  může smazat zálohy uložené v domě.

## 0.66.0

- Členové, kteří si v aplikaci zapnou „Sdílet, jestli jsem doma“, můžou domu hlásit, jestli jsou doma, i na cestách.

## 0.65.0

- Aplikace při zapínání režimu alarmu hned ukáže, že se režim zapíná, a pak po blocích, co se zapnulo.

## 0.64.0

- Správce domácnosti může v aplikaci přidat zařízení libovolného výrobce, ovládat ho a naplánovat.

## 0.63.0

- Správce domácnosti může v aplikaci spárovat zařízení Zigbee a u čidla uvidí graf teploty a vlhkosti.

## 0.62.0

- Správce domácnosti může v aplikaci přidat hlasové zařízení a nastavit, kde mu Lussi odpovídá.

## 0.61.0

- Opravy a vylepšení.

## 0.60.0

- Správce domácnosti si může doma zapnout pokročilý režim s vlastním účtem správce v Home Assistantu; podpora
  provozovatele pro dům tím končí a návrat obnoví dům do nasazeného stavu.

## 0.59.0

- Google Drive nebo OneDrive pro zálohy půjde z aplikace připojit i bez Home Assistant Cloud.

## 0.58.0

- Správce domácnosti může v aplikaci připojit Google Drive nebo OneDrive a zapnout pravidelné zálohy domu.

## 0.57.0

- Správce domácnosti uvidí v aplikaci Pravidla domu (noční klid, noční přisvícení, výchozí světla).

## 0.56.0

- Aplikace umí u hlasového zařízení v místnosti nastavit hlasitost Lussi a vypnout mikrofon.

## 0.55.0

- Aplikace připojená na dálku se dočká domu i u velké instalace Home Assistantu a ukáže řadu Rádia.

## 0.54.0

- Aplikace připojená na dálku už nepřeruší spojení domu s Lussi, ani když je dům velký.

## 0.53.0

- Když se aplikace víc členů připojí naráz, žádné spojení se nezavře a ovládání se po startu rozjede rychleji.

## 0.52.0

- Opravy a vylepšení.

## 0.51.0

- Opravy a vylepšení.

## 0.50.0

- Opravy a vylepšení.

## 0.49.0

- Opravy a vylepšení.

## 0.48.0

- První instalace Lussi core přijme podepsaná vydání: doplněk zná veřejné klíče vydání stabilního i pilotního
  kanálu.

## 0.47.0

- Opravy a vylepšení.

## 0.46.0

- Přechod mezi kanály Lussi agent a Lussi agent (pilot) bez nového párování: nainstaluj druhý doplněk, ve
  starém zapni volbu Předat data druhému kanálu a pak spusť nový.

## 0.45.0

- Lussi agent má dva kanály: Lussi agent (stabilní) a Lussi agent (pilot) pro zkušební domy.
- Stabilní kanál přijme jen stabilní vydání Lussi core, pilot jen pilotní.

## 0.44.0

- Opravy a vylepšení.

## 0.43.0

- Opravy a vylepšení.

## 0.42.0

- Opravy a vylepšení.

## 0.41.1

- Opravy a vylepšení.

## 0.41.0

- Opravy a vylepšení.

## 0.40.0

- Opravy a vylepšení.

## 0.39.0

- Opravy a vylepšení.

## 0.38.0

- Opravy a vylepšení.

## 0.37.0

- Opravy a vylepšení.

## 0.36.0

- Opravy a vylepšení.

## 0.35.0

- Opravy a vylepšení.

## 0.34.1

- Opravy a vylepšení.

## 0.34.0

- Opravy a vylepšení.

## 0.33.0

- Opravy a vylepšení.

## 0.32.0

- Opravy a vylepšení.

## 0.31.0

- Opravy a vylepšení.

## 0.30.0

- Opravy a vylepšení.

## 0.29.0

- Opravy a vylepšení.

## 0.28.0

- Opravy a vylepšení.

## 0.27.0

- Opravy a vylepšení.

## 0.26.0

- Opravy a vylepšení.

## 0.25.0

- Opravy a vylepšení.

## 0.24.0

- Opravy a vylepšení.

## 0.23.0

- Opravy a vylepšení.

## 0.22.1

- Opravy a vylepšení.

## 0.22.0

- Opravy a vylepšení.

## 0.21.0

- Opravy a vylepšení.

## 0.20.0

- Opravy a vylepšení.

## 0.19.0

- Opravy a vylepšení.

## 0.18.0

- Opravy a vylepšení.

## 0.17.0

- Opravy a vylepšení.

## 0.16.0

- Opravy a vylepšení.

## 0.15.0

- Opravy a vylepšení.

## 0.14.0

- Opravy a vylepšení.

## 0.13.0

- Opravy a vylepšení.

## 0.12.1

- Opravy a vylepšení.

## 0.12.0

- Opravy a vylepšení.

## 0.11.1

- Opravy a vylepšení.

## 0.11.0

- Opravy a vylepšení.

## 0.10.3

- Opravy a vylepšení.

## 0.10.2

- Opravy a vylepšení.

## 0.10.1

- Opravy a vylepšení.

## 0.10.0

- Opravy a vylepšení.

## 0.9.0

- Opravy a vylepšení.

## 0.8.0

- Opravy a vylepšení.

## 0.7.0

- Opravy a vylepšení.

## 0.6.0

- Opravy a vylepšení.

## 0.5.0

- Opravy a vylepšení.

## 0.4.0

- Opravy a vylepšení.

## 0.3.0

- Opravy a vylepšení.

## 0.2.0

- Opravy a vylepšení.

## 0.1.0

- Opravy a vylepšení.

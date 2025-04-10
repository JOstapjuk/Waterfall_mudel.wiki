### **Waterfall mudel**

- **Definitsioon oma sõnadega**
    
    Waterfall ehk "kosk" mudel on lineaarne ja järjestikune arendusmudel, kus iga projektietapp tuleb lõpetada enne, kui liikuda järgmise juurde. Iga etapp on selgelt määratletud ja täidetakse järjestuses, nagu vee voolamine juga kaudu.

- **Peamised omadused**
    
    1. **Lineaarne lähenemine** – Iga etapp järgneb teisele, kuna üks etapp peab olema lõppenud enne järgmise alustamist.
    2. **Selged etapid ja piiritletud ülesanded** – Iga etapp on selgelt määratletud (nt nõuete kogumine, disainimine, arendamine, testimine jne).
    3. **Kerge hallatavus ja jälgitavus** – Kuna iga etapp on eraldi, on kergem jälgida projekti edenemist.
    4. **Sõltumatus etappide vahel** – Üks etapp ei sõltu eelnevast etappi tegurist, kuid järjekorras tuleb neid täita järjestikku.

- **Waterfall mudeli näide**
    
    Näiteks tarkvara arendamine, kus alguses määratakse täpselt kõik toote nõuded, siis liigutakse edasi disaini juurde, millele järgneb arendus, testimine ja lõpuks juurutamine. Kogu projekt liigub järk-järgult edasi iga etapi lõppedes.

- **Lisa skeem või joonis**
    
    ![{EA406875-FD1C-4C96-B45A-B4FA2119CEEA}](https://github.com/user-attachments/assets/64e1527c-44eb-46ea-bff8-92cfb6843375)
    
- **Eelised**
    
    1. **Selged etapid ja eesmärgid** – Iga etapp on määratletud ja arusaadav, mis muudab projekti kergemini hallatavaks.
    2. **Kergesti hallatav ajakava** – Kuna etapid on eelnevalt määratud, saab projekti aja ja ressursside planeerimist täpselt.
    3. **Selged nõuded alguses** – Projekti alguses selgitatakse välja kõik nõuded, mis aitavad vältida hilisemaid muudatusi.

- **Puudused**
    
    1. **Paindumatu muutuste suhtes** – Kuna iga etapp peab olema lõppenud enne järgmise alustamist, on raske teha muudatusi juba alguses määratud nõuetesse.
    2. **Hilinenud tagasiside** – Lõplik tagasiside saadakse alles pärast kogu arenduse lõppu, mis võib tähendada, et vigu avastatakse hilja.

### 2. **Waterfall mudeli etapid**

- **Nõuded kogumine**
    
    Kõik toote nõuded ja funktsionaalsus on määratletud ja dokumenteeritud.

- **Süsteemi ja tarkvara disain**
    
    Luues süsteemi arhitektuuri ja toote disaini vastavalt nõuetele.

- **Arendus**
    
    Arendatakse kogu tarkvara vastavalt eelnevalt loodud disainile ja nõuetele.

- **Testimine**
    
    Testitakse loodud süsteemi, et tagada vastavus algsetele nõuetele ja disainile.

- **Juurutamine**
    
    Lõplik toode viiakse kasutusele.

- **Hooldus**
    
    Pärast juurutamist võib toode vajada hooldust ja täiendusi, kuid see ei ole osa algsest Waterfall mudelist.

### 3. **Võrdlus: Waterfall vs Iteratiivne vs Inkrementaalne**

- **Tabel või nimekiri võrdluseks**
    
| **Kriteerium**                  | **Waterfall mudel**                                 | **Iteratiivne mudel**                               | **Inkrementaalne mudel**                           |
|----------------------------------|-----------------------------------------------------|-----------------------------------------------------|----------------------------------------------------|
| **Lähenemine**                  | Lineaarne ja järjestikune                           | Tsükliline (korduvad iteratsioonid)                | Kasvav (funktsioonide lisamine samm-sammult)       |
| **Tagasiside sagedus**          | Hiline tagasiside pärast kõiki etappe              | Pidev tagasiside iga tsükli lõpus                   | Tagasiside igas inkrementis                       |
| **Sobivus projekti tüübile**     | Sobib projektidele, kus nõuded on selged ja muutumatud | Sobib projektidele, kus nõuded võivad muutuda      | Sobib projektidele, kus toode peab pidevalt täiendama funktsioone |
| **Riskide juhtimine**           | Madal risk, kuna kõik etapid on määratud, kuid hilised muudatused on keerulised | Paindlik, kuid võib tekitada probleeme hilisemates iteratsioonides | Madalam risk, kuna iga inkrement on väiksem ja hallatav |
| **Funktsionaalsuse valmimise järjekord** | Toodet ei ole täielikult valmis enne, kui kõik etapid on lõpetatud | Iga iteratsioon toob täiendusi ja toode saab pidevalt valmis | Funktsionaalsus valmib igas inkrementis, kuid kogu süsteem valmib alles pärast kõiki inkremente |
# global variabler
   fName: er formfeltet fornavn valideret... true/false  (boolean)
   eName: er formfeltet efternavn valideret... true/false  (boolean)

  
## relatime validering

###  event listner
      hold øje med tastetryk på et specifik domElement (eventListner).
      send  domElementet, grænseværdi og antal karakterer i element til realtimeValidator.

### realtimeValidator
     kræver: grænseværdi, antal karakterer i dom element, dom element
     sammenlign grænseværdi med antal karakterer

     hvis antal karakterer er over grænse

     farv border på dom elementet grøn
     og sæt fName eller eName til true alt efter hvilket dom element

     ellers farv border på dom elementet rødt 
     og sæt fName eller eName til false alt efter hvilket dom element


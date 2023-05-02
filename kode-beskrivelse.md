# global variabler
   fName: er formfeltet fornavn valideret... true/false  (boolean)
   eName: er formfeltet efternavn valideret... true/false  (boolean)
   feedBackElement dom element til error feedback

  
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

## submit validation

### event listner submit
     find element for email validering og send den videre til formValidering


### formValidering
     kræver dom element for email 
     find vaærdi af elementet
     sæt lokal variabel V til true (vi går udfra at formen er rigtig)
     er fName false så sæt V false  
     er eName false så sæt V false 
     passer email ikke med validerings pattern "textelement@textelement.tekstelement
     sæt V til false
     farv email elementet border rød og skriv email ikke gyldig i elementet i feedBackElement

     er V false
     formen er dumpet

     ellers formen er valideret  kald formValidated

### formValidated
     slet alt i form elementet og opret et element med teksten "tak for info"




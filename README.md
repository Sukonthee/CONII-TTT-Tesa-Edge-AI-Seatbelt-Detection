# CONII-TTT-Tesa-Edge-AI-Seatbelt-Detection

Seatbelt Detection


## Version
1.0.0

### Features
* Detect the driver's body.
* Detect the driver seatbelt.
* Conditions
  * Finding Body in image -> Good
  * Finding Seatbelt in image -> Good
  * Finding body but not finding seatbelt -> Bad/Alert

### Supported kits (make variable 'TARGET')

- [PSOC&trade; Edge E84 Evaluation Kit](https://www.infineon.com/KIT_PSE84_EVAL) (`KIT_PSE84_EVAL_EPC2`) – Default value of `TARGET` (tested)
- [PSOC&trade; Edge E84 Evaluation Kit](https://www.infineon.com/KIT_PSE84_EVAL) (`KIT_PSE84_EVAL_EPC4`)
- [PSOC&trade; Edge E84 AI Kit](https://www.infineon.com/KIT_PSE84_AI) (`KIT_PSE84_AI`)


#### Tools
* [ModusToolbox](https://www.infineon.com/design-resources/development-tools/sdk/modustoolbox-software?uid=ci44510001&aid=ai4451&gclsrc=aw.ds&gad_source=1&gad_campaignid=21544549833&gbraid=0AAAAADpmf9eCeVKpUbj7qFToHJWQoXqjv&gclid=CjwKCAiAkbbMBhB2EiwANbxtbUcjLVxQyMXbMPO-9CEml5x8BNMwZ_sYdUzpfT8vvO2c3bHPpmn71RoCUbsQAvD_BwE)
* [DEEPCRAFT Studio](https://developer.imagimob.com/deepcraft-studio/install-download-studio)
* [Tera Term](https://teratermproject.github.io/index-en.html)


###### Change logs
* Version 0.0.1
  * detect body only
  * verify body method with confidence 0.7
* Version 0.0.2
  * detect body
  * detect seatbelt
  * verify both body and seatbelt method with confidence 0.7
* Version 1.0.0
  * fixed bug content type
  * verify both body and seatbelt method with confidence 0.5

![object2](images/1.jpg)


###### Author
* Development
``` Sukonthee Sungkhun - Techical Director```
* Maintenance
``` Sukonthee Sungkhun - Techical Director```


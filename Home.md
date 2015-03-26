Minidraiver EstEID (kõik versioonid) jaoks.

Üldist:
- MS spetsifikatsioon: https://msdn.microsoft.com/en-us/library/windows/hardware/dn631754%28v=vs.85%29.aspx
- Implementeeritud: versioon 6. 


Toetatud platvormid:
- Windows 7 (x86, x64), Windows 8/8.1 (x86, x64)
- 3.7.0.787
  - Windows 7 (x86, x64), Windows 8/8.1 (x86, x64)
- 3.8.0.1119 
  - Windows 7 (x86, x64), Windows 8/8.1 (x86, x64)
  - lisatud 3.5 kaardi tugi
  - lisatud pinpad lugejate tugi
- 3.10.0.1160
  - Windows 7 (x86, x64), Windows 8/8.1 (x86, x64)
- Erindid

Toetatud featuurid (vajadusel seos MD speki versiooniga):
- pinpad
- räsid
  - MD5, SHA1, SHA_224, SHA_256, SHA_384, SHA_512
- UX
 - Logging / Debuging in minidriver
    To turn on minidriver logging set SMARTCARDPP_DEBUG enviroment variable and set it`s value to 1.
    Log file will be written to users temp folder.
 - Set currently used spec version
   With this you can control wich minidriver spec is in use. Supported 5, 6, 7
 - Turn on test mode
   This will disable PIN change and PIN unblock functions.
   Set testmode value in key HKEY_LOCAL_MACHINE\Software\SK\EstEIDMinidriver to 1.
- erindid

Kasutamine:
- CNG
  - https://msdn.microsoft.com/en-us/library/windows/desktop/aa376210(v=vs.85).aspx
  - Vista/Server 2008 and onwards
- CryptoAPI
  - https://msdn.microsoft.com/en-us/library/windows/desktop/aa380256%28v=vs.85%29.aspx ?


Puudused:
- Minidriver ise (sõltuvalt versioonist)
  - ...
- Minidriver läbi CNG
  - ...
- Minidriver läbi CAPI
  - ...
- Ehitamine
  - miks pole static ?

Liigutada õigesse kohta:
- PIN lukus mitte kuvamine enne sisestust
- UI keele muutmine
- UI lisainfo kuvamine

Mis rakendus kuidas läheneb:
- IE
- Chrome
- allkirja plugin
- outlook
- schannel ?

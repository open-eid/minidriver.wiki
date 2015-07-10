# Known issues and implementation notes:
- Minidriver ise (sõltuvalt versioonist)
  - PIN lukus mitte kuvamine enne sisestust (kõik versioonid). Works as designed. Limited by CNG architecture. (IB-2069)
  - UI keele muutmine. Control Panel\Clock, Language, and Region\Region and Language\Formats\Format. Supported en-US, ru-RU, et-EE formats
  - Windowsi domeeni sisse logimine ei õnnestu vahest. Error code ERROR_GEN_FAILURE - "A device attached to the system is not functioning."
    https://technet.microsoft.com/en-us/library/cc978749.aspx?f=255&MSPPError=-2147217396
	(1) it is switched off, or connected improperly; (IB-3690)
  - Minidraiver ei vähenda liiga lühikese pin2 korral loendurit. PIN värtuse konroll asub funktsiooni alguses, nii et veakood SCARD_W_WRONG_CHV tagastatakse kohe, ja PINi valideerimis käsk kaardini ei jõua. (IB-3837)
  - Rohitab API monitor näitab et mõnikord SCardEndTransaction tagastab veakoodi SCARD_E_NOT_TRANSACTED, mida võib ignereerida. (IB-3900)
  - Google Chrome crashes when running in Windows 8 Mode (Metro mode). IB-3520
  - Windows whole package installer uninstalls also minidriver but atrfilter remains IB-3174
  - First installation on clean computer from MS Update does not require reboot and therefore some functions are not working properly which are related to atrfilter until reboot is done (IB-1856)
- Minidriver läbi CNG
  - ...
- Minidriver läbi CAPI
  - ...
- Ehitamine
  - miks pole static ?

Liigutada õigesse kohta:
- UI lisainfo kuvamine
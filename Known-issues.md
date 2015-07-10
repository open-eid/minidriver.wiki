# Known issues and implementation notes:
- Minidriver component (depending on the version)
  - Information about the PIN code being locked is not shown before entering PIN (all versions). Works as designed. Limited by CNG architecture. (IB-2069)
  - Changing UI language. Control Panel\Clock, Language, and Region\Region and Language\Formats\Format. Supported en-US, ru-RU, et-EE formats
  - Logging in to Windows domain fails occasionally. Error code ERROR_GEN_FAILURE - "A device attached to the system is not functioning."
    https://technet.microsoft.com/en-us/library/cc978749.aspx?f=255&MSPPError=-2147217396
	(1) it is switched off, or connected improperly; (IB-3690)
  - Minidriver does not decrease the PIN counter in case of entering too short PIN2 code. Checking of the PIN value is done at the beginning of the function, so that the error code SCARD_W_WRONG_CHV is returned right away and the PIN validate command is never transferred to the card. (IB-3837)
  - Rohitab API monitor shows that sometimes SCardEndTransaction function returns error code SCARD_E_NOT_TRANSACTED, the error may be ignored. (IB-3900)
  - Google Chrome crashes when running in Windows 8 Mode (Metro mode). IB-3520
  - Windows whole package installer uninstalls also minidriver but atrfilter remains IB-3174
  - First installation on clean computer from MS Update does not require reboot and therefore some functions are not working properly which are related to atrfilter until reboot is done (IB-1856)
- Building process is not static.

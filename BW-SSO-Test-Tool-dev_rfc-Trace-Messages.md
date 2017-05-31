

# Kerberos-Based SSO



# Delegation via Server Side Trust

These are messages encountered when running the tool with the "-t y" option. 

### SYSTEM_FAILURE during connect: Incomplete logon data.

Possible Causes and Resolution


### Unable to load GSS-API DLL named "C:\Program Files\SAP\Crypto\sapcrypto.dll"

Possible Causes and Resolution



Additional Message Content
    
    Error during connect: 
    LOCATION    CPIC (TCP/IP) on local host ******** with Unicode
    ERROR       SncPDLInit()==SNCERR_INIT
                Unable to load GSS-API DLL
                named "C:\Program Files\SAP\Crypto\sapcrypto.dll"
    TIME        Wed May 24 15:09:35 2017
    RELEASE     742
    COMPONENT   SNC (Secure Network Communication)
    VERSION     6
    RC          -1
    MODULE      D:/depot/bas/742_REL/src/krn/snc/sncxxdl.c
    LINE        462
    DETAIL      LoadLibrary("C:\Program Files\SAP\Crypto\sapcrypto.dll")
                Error 193 = "C:\Program Files\SAP\Crypto\sapcrypto.dll is
                not a valid Win32 application."
    SYSTEM CALL LoadLibrary
    COUNTER     3
    

### ABAP Message during connect: Could not find a suitable SAP user for the SNC name of the caller

Possible Causes and Resolution


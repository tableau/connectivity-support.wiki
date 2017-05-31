

# Kerberos-Based SSO



# Delegation via Server Side Trust

These are messages encountered when running the tool with the "-t y" option. 



### SYSTEM_FAILURE during connect: Incomplete logon data.

Possible Causes and Resolution

This can happen if the SNC_LIB environment variable has the wrong value (but the BWSSOTestTool should provide a simple warning in this case), or if the directory it points to is empty. 


### Unable to load GSS-API DLL named "C:\Program Files\SAP\Crypto\sapcrypto.dll"

Possible Causes and Resolution

The SNC_LIB directory contains the wrong version of sapcrypto.dll. The BWSSOTestTool should provide a simple warning in this case. 

Steps to get the correct version of sapcrypto.dll: 
0. Go to the SAP support site
1. Click "Download Software"
2. Search "sapcryptolib"
3. Click "SAPCRYPTOLIBP_8433-20011731.SAR" to download
4. Copy this .SAR file to C:\Program Files\SAP\Crypto folder
5. Use the SAPCAR utility to expand the .SAR file in this folder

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


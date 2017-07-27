

# Tableau Desktop: Kerberos-Based SSO

These are messages encountered during the connection attempt when running the tool without the `-t y` option. 


# Tableau Server: Delegation via Server Side Trust

These are messages encountered during the connection attempt when running the tool with the `-t y` option. 



### SYSTEM_FAILURE during connect: Incomplete logon data.

_Possible Causes and Resolution_

This can happen if the SNC_LIB environment variable has the wrong value. The BWSSOTestTool should provide a configuration warning in this case. 


### Unable to load GSS-API DLL named "C:\Program Files\SAP\Crypto\sapcrypto.dll"

_Possible Causes and Resolution_

The SNC_LIB directory contains the wrong version of sapcrypto.dll. The BWSSOTestTool should provide a configuration warning in this case. 

Steps to get the correct version of sapcrypto.dll: 

0. Go to the SAP support site
1. Click "Download Software"
2. Search "sapcryptolib"
3. Click "SAPCRYPTOLIBP_8433-20011731.SAR" to download
4. Copy this .SAR file to C:\Program Files\SAP\Crypto folder
5. Use the SAPCAR utility to expand the .SAR file in this folder

_Additional Message Content_
    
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
    

### Miscellaneous failure \ A2210210:Verification of own certificate by server faile

_Possible Causes and Resolution_

This can happen if you generate the certificates using sapgen from one version of sapcrypto, then change the version of sapcrypto. It is necessary to regenerate the certificates using sapgen from the current version of sapcrypto. 

_Additional Message Content_
    
    Error during connect: 
    LOCATION    CPIC (TCP/IP) with Unicode
    ERROR       GSS-API(maj): Miscellaneous failure
                GSS-API(min): A2210210:Verification of own certificate by
                server faile
                target="p:CN=********************"
    TIME        Fri May 26 10:40:00 2017
    RELEASE     742
    COMPONENT   SNC (Secure Network Communication)
    VERSION     6
    RC          -4
    MODULE      D:/depot/bas/742_REL/src/krn/snc/sncxxall.c
    LINE        3604
    DETAIL      SncPEstablishContext
    SYSTEM CALL gss_init_sec_context
    COUNTER     4
    

### ABAP Message during connect: Could not find a suitable SAP user for the SNC name of the caller

_Possible Causes and Resolution_




### Miscellaneous failure \ A2200202:Actual server name differs from requested one

_Possible Causes and Resolution_

This can be caused by an incorrect value for SNC Name in the connection definition specified in SAP Logon. 

Here's an example where the failure occurs. The correct Distinguished Name (DN) for the "|SSO|Tableau's SAP Server A4H" BW instance is "p:CN=SapServiceA4H", but in the connection definition in SAP Logon the SNC Name is entered with an "x" at the end. Removing the "x" resolves the problem. 

[[images/SAPLogon_SNCName.png]]

_Additional Message Content_
    
    Error during connect: 
    LOCATION    CPIC (TCP/IP) with Unicode
    ERROR       GSS-API(maj): Miscellaneous failure
                GSS-API(min): A2200202:Actual server name differs from
                requested one.
                target="p:CN=SapServiceA4Hx"
    TIME        Wed May 31 14:52:57 2017
    RELEASE     742
    COMPONENT   SNC (Secure Network Communication)
    VERSION     6
    RC          -4
    MODULE      D:/depot/bas/742_REL/src/krn/snc/sncxxall.c
    LINE        3604
    DETAIL      SncPEstablishContext
    SYSTEM CALL gss_init_sec_context
    COUNTER     4



### RFC_COMMUNICATION_FAILURE \ partner '**********' not reached

_Possible Causes and Resolution_

The BW server is down or otherwise unreachable.

_Additional Message Content_

    << RfcOpenConnection returned RFC_COMMUNICATION_FAILURE
            RFC_ERROR_INFO.key: RFC_COMMUNICATION_FAILURE
            RFC_ERROR_INFO.message:
    LOCATION    CPIC (TCP/IP) on local host sapssoserver with Unicode
    ERROR       partner '**********' not reached
    TIME        Thu Jul 27 15:11:30 2017
    RELEASE     742
    COMPONENT   NI (network interface)
    VERSION     40
    RC          -10
    MODULE      D:/depot/bas/742_REL/src/base/ni/nixxi.cpp
    LINE        3324
    DETAIL      NiPConnect2: **********
    SYSTEM CALL connect
    ERRNO       10061
    ERRNO TEXT  WSAECONNREFUSED: Connection refused
    COUNTER     2



### ABAP Message during connect: Name or password is incorrect (repeat logon)

_Possible Causes and Resolution_

The specified user to impersonate does not exist in the BW instance. 

_Additional Message Content_

    << RfcOpenConnection returned RFC_LOGON_FAILURE
            RFC_ERROR_INFO.key: RFC_LOGON_FAILURE
            RFC_ERROR_INFO.message: Name or password is incorrect (repeat logon)


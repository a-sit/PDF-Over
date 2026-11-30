PDF-Over ${project.version}
------------

Command line arguments:
-h, -?, --help:
        Shows this help message
-i:
        Sets the document to sign. Example: -i <input document>
-o:
        Sets the output folder or file to use. Example: -o <folder>
-b:
        Select the CCE to use. Possible values are: LOCAL, MOBILE, KS. Example: -b MOBILE (to use ID Austria)
-n:
        Sets the telephone number to use for mobile CCE (ID Austria). Example: -n <number>
-p:
        Sets the password to use for mobile CCE (ID Austria). Example: -p <password>
-ks:
        Sets the keystore file. Example : -ks <keystore file>
-kstype:
        Sets the keystore type. Example : -kstype [PKCS12|JKS|JCEKS]
-kspass:
        Sets the keystore key password. Example : -kskeypass <password>
-ksalias:
        Sets the keystore key alias. Example : -ksalias <alias>
-kskeypass:
        Sets the keystore password. Example : -kspass <password>
-proxy:
        Sets the proxy host to use. Example: -proxy <hostname/IP>
-proxyport:
        Sets the proxy port to use. Example: -proxyport <port>
-proxyuser:
        Sets the proxy username to use. Example: -proxyuser <username>
-proxypass:
        Sets the proxy password to use. Example: -proxypass <password>
-e:
        Sets the signature logo file to use for the signature. Example: -e <emblem file>
-a:
        Enables automatic signature positioning
-s:
        Enables skipping of the "Finish" dialog (if successfully saved)
-ph:
        Uses a signature placeholder found in the document (QR code marker or signature field) without asking (if placeholder usage is enabled in the settings)
-c:
        Defines which configuration file to use. Example: -c <config file>
-v:
        Sets the visibility of a signature.  Example: -v "true"

Welcome to the ADPassword wiki!

For Zimbra 8.7

/opt/zimbra/common/lib/jvm/openjdk-1.8.0_74-zimbra/bin/keytool -import -alias cacertclass1ca -keystore /opt/zimbra/common/lib/jvm/openjdk-1.8.0_74-zimbra/jre/lib/security/cacerts -import -trustcacerts -file /root/ad.cer

Verified to work on 
Release 8.7.0_BETA2_1544.RHEL7_64_20160225120105 RHEL7_64 FOSS edition.


         zmprov md barrydegraaff.tk zimbraAuthLdapSearchBindDn "CN=Administrator,CN=Users, DC=BARRYDEGRAAFF,DC=TK"
         zmprov md barrydegraaff.tk zimbraAuthLdapSearchBindPassword "passwordhere"
         zmprov md barrydegraaff.tk zimbraAuthLdapBindDn "%u@barrydegraaff.tk"
         zmprov md barrydegraaff.tk zimbraAuthLdapURL "ldaps://192.168.1.25:636" 
         zmprov md barrydegraaff.tk zimbraAuthLdapSearchBase "CN=Users, DC=BARRYDEGRAAFF, DC=TK"
         zmprov md barrydegraaff.tk zimbraAuthLdapSearchFilter "(samaccountname=%u)"
         zmprov md barrydegraaff.tk zimbraExternalGroupLdapSearchBase "CN=Users, DC=BARRYDEGRAAFF, DC=TK"
         zmprov md barrydegraaff.tk zimbraExternalGroupLdapSearchFilter "(samaccountname=%u)"
         zmprov md barrydegraaff.tk zimbraPasswordChangeListener ADPassword
          zmcontrol restart

1. Set variable **SingleSignOnEnvUserNameKey** to type **string** and value **REMOTE_USER**. (REMOTE_USER is the environment variable which is set by apache on successfull authentication)

2. Install **libapache2-mod-auth-ntlm-winbind** and **krb5-user**:

        aptitude install libapache2-mod-auth-ntlm-winbind krb5-user

3. Stop firewall

        service shorewall stop
        update-rc.d -f remove shorewall

4. Configure krb5 and samba to fit into your environment

  /etc/samba/smb.conf:
 
        workgroup = yourwindowsdomain
        realm = YOUR.REALM
        null passwords = yes
        password server = *
        security = ads
        encrypt passwords = yes
        winbind separator = +
        client use spnego = yes
        client ntlmv2 auth = yes
        winbind refresh tickets = yes

5. Check kerberos

         kinit Administrator

...to be continued

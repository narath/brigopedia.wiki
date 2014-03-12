Connecting to an active directory server for authentication is a secure and convenient way for organizational users to be able to access your wiki.

Here's an overview of how we connected our wiki to our ActiveDirectory server.

Install the [http://www.mediawiki.org/wiki/Extension:LDAP_Authentication](LDAP plugin)

Add something like the following to your LocalSettings.php

    require_once ("$IP/extensions/LdapAuthentication/LdapAuthentication.php");
    
    $wgAuth = new LdapAuthenticationPlugin();
    
    $wgLDAPDomainNames = array(
      'YOURDOMAIN'
    );
    
    $wgLDAPServerNames = array(
      'YOURDOMAIN' => 'ldap.yourdomain.org'
    );
    
    $wgLDAPPort = array(
      'YOURDOMAIN' => '636'
    );
    
    $wgLDAPSearchStrings = array(
      'YOURDOMAIN' => 'cn=USER-NAME,cn=users,dc=domain,dc=org'
    );
    
    $wgLDAPPreferences = array(
      'YOURDOMAIN' => array( 'email' => 'mail','realname' => 'displayName','nickname' => 'givenName')
    );
    
    $wgLDAPEncryptionType = array(
      'YOURDOMAIN' => 'ssl'
    );
    
    $wgLDAPUseLocal = true;
    $wgMinimalPasswordLength = 1;
    
    $wgLDAPBaseDNs = array(
      'PARTNERS' => 'cn=users,dc=domain,dc=org'
    );
    
    $wgLDAPSearchAttributes = array(
      'YOURDOMAIN' => 'cn' );
    
    $wgLDAPDisableAutoCreate = array(
      'YOURDOMAIN' => false
    );
    $wgLDAPLowerCaseUsername = array(
      'YOURDOMAIN' => true
    );
    $wgHooks['SetUsernameAttributeFromLDAP'][] = 'SetUsernameAttribute';
    function SetUsernameAttribute(&$LDAPUsername, $info) {
            $LDAPUsername = $info[0]['cn'][0];
            return true;
    }
    
    $wgLDAPDebug = 1;
    $wgDebugLogGroups['ldap'] = '/tmp/ldap.log';

## Make a domain user admin and turn off local login

In your mediawiki setup you should have a local admin user. Use this user to login, and then goto Special Pages > User Rights Management, find this user and make them an administrator and a beauracrat.

Then edit the LocalSettings.php file, and change

$wgLDAPUseLocal = true;

to

$wgLDAPUseLocal = false;





# To remove it 

Unfortunately with LDAP looks like it does not allow the changePassword maintenance script to work, so just modify the DB directly.

    UPDATE `user` SET user_password = CONCAT(':A:', MD5('somepass')) WHERE user_name = 'someuser';
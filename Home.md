props.put("security.protocol", "SASL_PLAINTEXT");
props.put("sasl.mechanism", "GSSAPI");
props.put("sasl.kerberos.service.name", "kafka");
props.put("sasl.jaas.config", 
    "com.sun.security.auth.module.Krb5LoginModule required " +
    "useKeyTab=true " +
    "storeKey=true  " +
    "keyTab=\"/path/to/your/keytab.file\" " +
    "principal=\"your-principal@YOUR-REALM.COM\";");
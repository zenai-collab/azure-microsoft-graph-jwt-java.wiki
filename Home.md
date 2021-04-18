Welcome to the azure-microsoft-graph-jwt-java wiki!

**Pre-requisites**
1. Register app with Microsoft identity platform [doc](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app)
* Get clientID, TenantID and certificate/password (uploaded in certificate & secrets section)

**JWT Token Assertion requirement for Microsoft Graph API**
1. Check Header & claims(payload) parameters required for Microsoft Graph JWT token [doc](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-certificate-credentials)

**Maven Dependencies**
`
<dependency>
  <groupId>io.jsonwebtoken</groupId>
  <artifactId>jjwt</artifactId>
  <version>0.9.1</version>
</dependency>
<dependency>
  <groupId>com.fasterxml.jackson.core</groupId>
  <artifactId>jackson-core</artifactId>
  <version>2.12.3</version>
</dependency>
<dependency>
  <groupId>com.fasterxml.jackson.core</groupId>
  <artifactId>jackson-databind</artifactId>
  <version>2.12.3</version>
</dependency>
<dependency>
  <groupId>com.fasterxml.jackson.core</groupId>
  <artifactId>jackson-annotations</artifactId>
  <version>2.12.3</version>
</dependency>
<dependency>
  <groupId>javax.xml.bind</groupId>
  <artifactId>jaxb-api</artifactId>
  <version>2.3.1</version>
</dependency>
`
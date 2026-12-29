
# Elasticsearch certificate update 

Updating the certificates for your Elasticsearch cluster is a critical maintenance task that ensures the continued security and integrity of your data. This guide will walk you through the essential steps involved in this process, aiming to minimize disruption and maintain the stability of your Elasticsearch environment. We'll cover everything from preparing your new certificates and securely distributing them across your nodes to updating the Elasticsearch configuration and performing a rolling restart. By following these instructions carefully, you can confidently update your Elasticsearch certificates and keep your cluster secure. Let's get started!

Befor Start please read full documentation of [Scuring Elasticserch Cluster](https://www.elastic.co/docs/deploy-manage/security/secure-your-cluster-deployment).

## Checking the expiration date of the current certificate.

First, we need to check the remaining validity period of our current SSL certificate. To do this, we will use the following command.
Please note that all procedures described in this document are based on certificates in the `.p12` format.
At this stage, we only need the current SSL certificate file (.p12) and its associated password.

#

> :warning: NOTE
> 
> Before starting, please review the documentation related to securing your Elasticsearch cluster and create a backup of your ELK stack configurations

```shell
openssl pkcs12 -in /path/to/elasticsearch/elastic-certificates.p12 -nodes  | openssl x509 -noout -enddate
```

> You can also use the following command in Kibana's Dev Tools to obtain the expiration time of your certificate.

```http request
GET _ssl/certificates
```

You can also use the following commands for Kibana to find the certificate's expiration time.
 
```shell
openssl x509 -in /path/to/kibana/certs/certificate.cer.pem -noout -enddate
openssl x509 -in /path/to/kibana/certs/rootCA-certificate.cer.pem -noout -enddate
```

These certificates are used to secure communication between Elasticsearch nodes at the transport layer and client connections at the HTTP layer.

### Recommended Approach: Generate a New CA with a New Key Pair

Although it is technically possible to generate a new CA certificate using the existing private key, it is strongly recommended to replace both the CA certificate and its associated key pair as part of the certificate renewal process.

Generating a completely new CA using the elasticsearch-certutil utility ensures proper key rotation and helps maintain a stronger security posture by eliminating reliance on the existing CA private key.

Therefore, in this procedure, we will generate a new CA certificate and key pair using elasticsearch-certutil and subsequently issue new certificates for the Elasticsearch Transport and HTTP layers using the newly generated CA.

#

### Elasticsearch Certificate Generation and Renewal Procedure


:toolbox: Step-by-Step Guide (Using `openssl` and `elasticsearch-certutil`)

**🔓 1.Generate a New Certificate Authority (CA)**

First, generate a new Certificate Authority (CA) using the elasticsearch-certutil utility. This process generates a new CA certificate and its associated private key in `PKCS#12` (`.p12`) format.To verify the generated CA certificate and use it for issuing other certificates, extract its contents from the PKCS#12 file.

```shell
# Command 1 : generate new ca with elasticsearch-certutil
/path/to/elasticsearch/bin/elasticsearch-certutil ca --out /path/to/elastic-stack-ca.p12 --pass `<CA_PASSWORD>`

# Command 2 : extract CA certificate from `PKCS#12` file 
openssl pkcs12 -in /path/to/elastic-stack-ca.p12 -out /path/to/extract/rootCA.crt.pem -cacerts -nokeys -passin 'pass:`<CA_PASSWORD>`'

```
> ⚠️ NOTE 
>
>  It is not necessary to provide CA or certificate passwords directly in the command line. If no password is specified, openssl or elasticsearch-certutil will interactively prompt you to enter it when required.


> ⚠️ NOTE
>
> The extracted private key is highly sensitive and must be stored securely. Avoid leaving an unencrypted private key on disk longer than necessary.


**🔓 2.Verify the CA Certificate**

Before proceeding with certificate generation, verify the CA certificate's validity, expiration date, and CA attributes.


```shell
#  Check the certificate's validity period:
openssl x509 -in /path/to/extract/rootCA.crt.pem  -noout -dates

#  Display certificate details:
openssl x509 -in /path/to/extract/rootCA.crt.pem -noout -text
```

Verify the following attributes:

- The certificate is currently valid.
- The Not Before and Not After dates are correct.
- The Basic Constraints extension contains CA:TRUE.
- The certificate uses the expected Subject and Issuer information.


## Reissue Node/HTTP/Client Certs

**✅ 3. Generate Elasticsearch Transport | HTTP | Kibana Layer Certificates**

🛠️ In this step, generate individual certificates for Elasticsearch nodes to secure communication between cluster members at the Transport layer.
Create an `instances.yml` file containing the details of each Elasticsearch node, including its hostname, IP address, and required Subject Alternative Names (SANs).

Here’s what your `instance.yml` might look like:

```yaml
instances:

  - name: es-master
    dns:
      - es-master.example.com
      - es-master
    ip:
      - 192.168.1.10

  - name: es-hot
    dns:
      - es-hot.example.com
      - es-hot
    ip:
      - 192.168.1.11

  - name: es-warm
    dns:
      - es-warm.example.com
      - es-warm
    ip:
      - 192.168.1.12
```



Generate the Transport layer certificates using the newly generated CA:

```shell
/usr/share/elasticsearch/bin/elasticsearch-certutil cert \
    --ca /path/to/elastic-stack-ca.p12 \
    --ca-pass `<CA_PASSWORD>` \
    --pass `<CERT_PASSWORD>`  \
    --in /path/to/instances.yml \
    --silent \
    --out /path/to/transport-cert.zip
```

Each node will receive an individual certificate containing its corresponding hostname, IP address, and SAN entries.

#

**✅ 4. Generate HTTP Layer Certificates for Elasticsearch and Kibana**

In this step, generate certificates for the HTTP interfaces of Elasticsearch and Kibana to secure client-to-server communication.

Create a separate instances.yml file containing the hostname, IP address, and required SAN entries for each HTTP endpoint.

Example `instances.yml`:

```yaml
instances:
  - name: elasticsearch-http
    dns:
      - elasticsearch.example.com
    ip:
      - 192.168.1.20

  - name: kibana-http
    dns:
      - kibana.example.com
    ip:
      - 192.168.1.30
```

> ⚠️ NOTE 
>
>  You can also use the same certificate for both Elasticsearch HTTP and Kibana HTTPS.
> You can also use the same certificate for both Elasticsearch HTTP and Kibana HTTPS, provided that the certificate's Subject Alternative Name (SAN) extension includes all DNS names and IP addresses used to access both services.
> If both services are accessed through the same hostname or IP address, the same SAN entry can be used. Otherwise, include all required DNS names and IP addresses in the certificate's SAN configuration.
> The hostname or IP address used by clients to connect to each service must match one of the entries in the certificate's SAN extension. Otherwise, TLS hostname verification may fail.

Generate the HTTP certificates using the same newly generated CA:

```shell
/usr/share/elasticsearch/bin/elasticsearch-certutil cert \
    --ca /path/to/elastic-stack-ca.p12 \
    --ca-pass `<CA_PASSWORD>` \
    --pass `<CERT_PASSWORD>`  \
    --in /path/to/instances.yml \
    --silent \
    --out /path/to/http-cert.zip
```

After this step you have two file `http-cert.zip` and `transport-cert.zip`

#

**✅ 5.Unzip the output and distribute the certs**

```shell
unzip http-cert.zip -d ./
unzip transport-cert.zip -d ./
```

also we can check Certificates  expire date

```shell
openssl pkcs12 -in /path/to/transport-cert.p12 -nokeys | openssl x509 -noout -enddate
openssl pkcs12 -in /path/to/http-cert.p12 -nokeys | openssl x509 -noout -enddate
```
You'll be prompted for the .p12 password.

#

Then Extract certificate & Key & chain file of http cert file for kibana 

```shell

openssl pkcs12 -in /path/to/http-cert.p12 -password pass:`<CERT_PASSWORD>` -nocerts -nodes > /path/to/ext-cert/client.key
openssl pkcs12 -in /path/to/http-cert.p12 -password pass:`<CERT_PASSWORD>` -clcerts -nokeys > /path/to/ext-cert/client.cer
openssl pkcs12 -in /path/to/http-cert.p12 -password pass:`<CERT_PASSWORD>` -cacerts -nokeys > /path/to/ext-cert/client-ca.cer
```

The following commands are used to extract the required components from the Elasticsearch HTTP certificate (`.p12`) for configuring HTTPS on Kibana.
  - 1. Private Key (`client.key`): The `-nocerts` option excludes certificates, while `-nodes` extracts the private key without applying additional encryption or a passphrase.
  - 2. Server Certificate (`client.crt`): The `-clcerts` option extracts the leaf certificate, excluding CA certificates. The `-nokeys` option ensures that no private keys are included in the output.
  - 3. CA Certificate Chain (`client-ca.crt`): The `-cacerts` option extracts CA certificates stored in the `PKCS#12` file, while `-nokeys` excludes private keys.

#

**✅ 6.Certificate Verification**

After extraction, the server certificate must be verified against its issuing CA to ensure its authenticity and establish a trusted certificate chain.

Use the following command:

```shell
# Verify the server certificate using the CA certificate extracted from the PKCS#12 file
openssl verify -CAfile /path/to/ext-cert/client-ca.crt /path/to/ext-cert/client.crt

# Verify the server certificate using the original Root CA certificate generated in Step 1
openssl verify -CAfile /path/to/extract/rootCA.crt.pem /path/to/ext-cert/client.crt
```

Explanation:

Both commands perform certificate verification using two different CA certificate files:
- The first command uses the CA certificate extracted from the HTTP PKCS#12 file.
- The second command uses the original Root CA certificate generated in Step 1.
Both CA certificates should represent the same Certificate Authority and contain the same public key. The only difference is their source: one was extracted from the PKCS#12 file, while the other was obtained directly from the original CA certificate.

Therefore, both verification commands should return OK, provided that the certificate chain and trust configuration are correct.

Note: You can compare the SHA-256 fingerprints of both CA certificates to confirm that they are identical

```shell
openssl x509 -in client-ca.crt -noout -fingerprint -sha256

openssl x509 -in rootCA.crt.pem -noout -fingerprint -sha256
```

The fingerprints should match exactly.

#

**✅ 7.replace new certificate files into elasticsearch | Kibana | logstash**

```shell
cd /path/to/elasticsearch/
ls -ltrh
cp /path/to/new/transport-cert/transport-cert.p12 /path/to/etc/elasticsearch/
cp /path/to/http-cert/http-cert.p12 /path/to/elasticsearch/http-cert.p12
chown elasticsearch:elasticsearch ./transport-cert.p12
chown elasticsearch:elasticsearch ./http-cert.p12
chmod 400 ./transport-cert.p12
chmod 400 ./http-cert.p12
cd /etc/kibana/
ls -ltrh
cp ./rootCA.crt /etc/kibana/
ls -ltrh
openssl x509 -in rootCA.crt -noout -dates
chmod 755 /etc/kibana/rootCA.crt
ls -ltrh
cd /etc/kibana/certs
rm *
cp output/node1/ext-cert/client-ca.cer /etc/kibana/certs/
cp output/node1/ext-cert/client.cer /etc/kibana/certs/
cp output/node1/ext-cert/client.key /etc/kibana/certs/
cp ./rootCA.crt ./output/logstash/client-ca.cer
scp client-ca.cer user@logstash-machine-ip:/etc/logstash/certs/
scp client-ca.cer user@logstash-machine-ip:/etc/logstash/certs/
openssl x509 -in /etc/logstash/certs/client-ca.cer -noout -dates


service elasticsearch restart
service cerebro restart
service kibana restart
service logstash restart

curl -XGET --insecure --user es-user 'https://es-machine-ip-or-domain:9200/_cat/indices' | grep red | wc -l

```

> ⚠️ NOTE | optinal
>
> Before Restarting Elasticsearch add following lines to your elastic cluster congiguration file
>
> Don't Use them in production mode

```shell
xpack.security.transport.ssl.verification_mode: none
xpack.security.http.ssl.verification_mode: none
```

>
> ⚠️ NOTE
> Export the Elasticsearch HTTPS Certificate for logstash
> Run this on the Logstash server:

```shell
echo | openssl s_client -connect es-machine-ip-or-domain:9200 -showcerts | openssl x509 -outform PEM > client-ca.pem 

```

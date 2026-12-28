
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
/path/to/elasticsearch/bin/elasticsearch-certutil ca --out /path/to/elastic-stack-ca.p12 --pass `password`

# Command 2 : extract CA certificate from `PKCS#12` file 
openssl pkcs12 -in /path/to/elastic-stack-ca.p12 -out /path/to/extract/rootCA.crt.pem -clcerts -nokeys -passin 'pass:`password`'

```
> ⚠️ NOTE 
>
>  It is not necessary to provide CA or certificate passwords directly in the command line. If no password is specified, openssl or elasticsearch-certutil will interactively prompt you to enter it when required.

> ⚠️ NOTE
>
> The extracted private key is highly sensitive and must be stored securely. Avoid leaving an unencrypted private key on disk longer than necessary.

**🔓 2. Verify the CA Certificate**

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

**  4. Generate Elasticsearch Transport | HTTP | Kibana Layer Certificates**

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

#

**✅ Step 1: Place your CA cert & key (or .p12) in one folder**
You must have either:
* `ca-cert.pem` and `ca.key` (PEM format), or
* `elastic-stack-ca.p12` (PKCS#12 bundle)

#

**✅ Step 2: Run the command to generate signed certs**

```
# If you use .p12 bundle:

elasticsearch-certutil cert --silent -in /path/to/instances.yml --out /path/to/output/elastic-certificates.zip --pass `password` ./path/to/elastic-stack-ca.p12  --ca-pass `password`

# If you use PEM files:

elasticsearch-certutil cert \
  --ca-cert ca-cert.pem \
  --ca-key ca.key \
  --in instance.yml \
  --out certs.zip \
  --pem

```
After this step you have two file `http-cert.zip` and `transport-cert.zip`

#

**✅ Step 3: Unzip the output and distribute the certs**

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

openssl pkcs12 -in /path/to/http-cert.p12 -password pass:`password` -nocerts -nodes > /path/to/ext-cert/client.key
openssl pkcs12 -in /path/to/http-cert.p12 -password pass:`password` -clcerts -nokeys > /path/to/ext-cert/client.cer
openssl pkcs12 -in /path/to/http-cert.p12 -password pass:`password` -clcerts -nokeys -chain > /path/to/ext-cert/client-ca.cer
```

after done process we talk about this commands 

#

**✅ Step 4: replace new certificate files into elasticsearch | Kibana | logstash**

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

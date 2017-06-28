DPLA uses AWS s3 buckets for bulk data transfers. Instructions for using a graphical application are available on their [wiki](https://digitalpubliclibraryofamerica.atlassian.net/wiki/display/TECH/Contributing+Metadata+Files+to+DPLA).

Amazon also offers a CLI client for interacting with s3 buckets: [documentation](http://docs.aws.amazon.com/cli/latest/reference/s3/). Transferring files from an AWS server to another AWS server is very simple.

### Configure AWS CLI
The first step is to configure the CLI client with your s3 credentials. These will be provided by DPLA in a secure transfer.

`aws configure` will walk you through setting up the client with your credentials:

![aws-config](https://user-images.githubusercontent.com/10052068/27640354-12bfab92-5be7-11e7-81c7-03a78bd00e1f.png)

* `Access Key ID` is in the DPLA credentials
* `Secret Access Key` is in the DPLA credentials
* `Default region name` should be left empty
* `Default output format` should be left empty

These credentials can be changed manually by editing the file: `find this`

### Interacting with buckets

`aws s3 cp <file> s3://<bucket-name>`
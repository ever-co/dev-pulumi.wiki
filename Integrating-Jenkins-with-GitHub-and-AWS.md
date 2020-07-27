### AWS

Authentication of Jenkins with AWS services, such as `ECR` is done through a separate user for Jenkins on AWS. The credentials, `Access Key ID` and `Secret Key` are added as credentials to Jenkins and injected into pipelines using environmental variables. This is secure as Jenkins will not reveal any environmental variable from a credential within the logs for any build.

### GitHub
To authenticate with GitHub, for creating commit statuses when a build finishes or publishing Docker images, we use tokens. Login with Docker is relatively simple as you use the username associated with the token and use token as the password. An example command would be like so:  
```$ docker login -u username -p <token here> docker.pkg.github.com```
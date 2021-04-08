### Create ECR Registry
* create ECR Registry

* docker build 
```
docker build . -t 769604012222.dkr.ecr.ap-northeast-2.amazonaws.com/hostname
-t tag name
```
* ECR login
```
there are login comment if you click the View push comment on ECR
```
* docker push 769604012222.dkr.ecr.ap-northeast-2.amazonaws.com/hostname
```
docker push 
```

### Create a CodeCommit Git repository
* create CodeCommit Repositoryis
* set ssh 
```
config file
Edit your SSH configuration file named "config" in your local ~/.ssh directory. Add the following lines to the file, where the value for User is the SSH Key ID you copied in Step 2.

Host git-codecommit.*.amazonaws.com
User Your-IAM-SSH-Key-ID-Here
IdentityFile ~/.ssh/Your-Private-Key-File-Name-Here

chmod 6000 ~/.ssh/config
```
* git clone
```
git clone ssh://git-codecommit.ap-northeast-2.amazonaws.com/v1/repos/hostname ../hostname
```
* put source
* commit and push code

### build the container from CodeCommit
* modify build
```
change REPOSITORY-URI in buildspec.yml
```
* copy buildspec.yml ../hostname
* push buildspec.yml
```
git add buildspec.yml
git commit -m 'Add buildspec.yml'
git push
```
* go to build project
* create build project
* add permission named AmazonEC2ContainerRegistryPowerUser to role
* start build

### Automate build on new commit
* go to CodePipeline
* Create pipeline







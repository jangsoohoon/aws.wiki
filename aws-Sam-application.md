[aws sam application](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install-windows.html)

### Command to run:
```
sam init
```
### build
```
sam build
```
### deploy
```
sam deploy --
```


##3 debug
```
sam local invoke -e event.json --debug-port 5858 HelloWorld
```
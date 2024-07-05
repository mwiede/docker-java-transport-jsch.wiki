Welcome to the docker-java-transport-jsch wiki!

Release from codespaces

```
mvn release:prepare -Darguments=-DskipITs -DpushChanges=false

mvn release:perform -DlocalCheckout=true -Darguments=-DskipITs

git push --tags
```
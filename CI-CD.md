### 1. Inleiding
CI/CD (Continuous Integration en Continuous Deployment) is een nieuwe methode voor het schrijven → testen → releasen van code.
Elke update van de code wordt automatisch getest en geïntegreerd met de main branch.
CI is een pipeline waarbij je regelmatig pusht, automatisch buildt en automatisch tests runt.
CD zorgt dan weer dat de geteste code uitrolt naar een test- of releasebranch. Dit kan met of zonder manuele goedkeuring.

De voordelen van deze methode zijn:
* Snelle ontwikkeling
* Minder manueel werk
* Hogere kwaliteit
* Makkelijker samenwerken

### 2. Het opzetten van de pipeline
**Basis image opzetten : <code>docker run -d -p 127.0.0.1:3000:3000 getting-started</code>**
https://docs.github.com/en/actions/use-cases-and-examples/publishing-packages/publishing-docker-images#publishing-images-to-github-packages

Nu dat gebeurd is kunnen we beginnen met deze image in de repository te zetten die gebruik maakt van de CI/CD pipeline van github.

De eerste stap is om deze code in onze repository te zetten. Dus navigeer naar de map waar de image staat en zet deze in de repository.


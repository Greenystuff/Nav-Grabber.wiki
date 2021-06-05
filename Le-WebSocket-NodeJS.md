Il s'agit d'un server qui va s'exécuter au démarrage de Windows en tant que service. Ce server va faire l'intermédiaire entre l'extension de navigateur et le plugin StreamDeck.

_Pensez à placer le dossier complet à un endroit de votre PC où il ne bougera plus._

## Procédure d'installation

_Il est conseillé d'utiliser [Le terminal](https://www.microsoft.com/fr-fr/p/windows-terminal/9n0dx20hk701?activetab=pivot:overviewtab) de Windows 10 disponible dans le Microsoft Store._

* Installer [NodeJS](https://nodejs.org/fr/)
* Dans le terminal, installer le WebSocket JS avec la ligne de code suivante `npm install ws`

### Installation du WebSocket en tant que service Windows

* Dans le terminal, avec la commande `cd`, placez vous dans le dossier où se situe le Websocket que vous avez téléchargé sur ce Git
* Exécutez la commande `npm install -g qckwinsvc` pour installer le script qui va faire le nécessaire pour la transformation en Service ([doc](https://www.npmjs.com/package/qckwinsvc))
* Exécutez la commande `qckwinsvc` pour lancer le script et remplissez le formulaire suivant :<br>
`prompt: Service name: StreamDeckSocket`<br>
`prompt: Service description: Permet la communication entre le Stream Deck et Google Chrome/Edge.`<br>
`prompt: Node script path: ./server.js`<br>
`prompt: Should the service get started immediately? (y/n): y`<br>
`Service installed.`<br>
`Service started.`<br>

_Attention, le script ne démarre pas correctement le service, il faut aller le lancer manuellement la première fois dans les services Windows._






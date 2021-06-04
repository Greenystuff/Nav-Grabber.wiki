# **StreamDeck & Chrome**

### Ce Projet comporte 3 modules :

* Une extension Chrome/Edge
* Un WebSocket NodeJS
* Un plugin Stream Deck

Il permet la communication entre le navigateur et le StreamDeck par l'intermédiaire du WebSocket.
L'extension Chrome/Edge relève les informations du navigateur et les envoie au WebSocket. Le plugin StreamDeck requête le WebSocket pour récupérer ces informations.

## L'extension Chrome/Edge

Il s'agit d'un script en background qui peut relever beaucoup d'informations sur le navigateur et les envoyer au WebSocket. Chrome met à disposition beaucoup de fonctions très utiles :<br>
[Chrome.tabs](https://developer.chrome.com/docs/extensions/reference/tabs/)

## Le WebSocket NodeJS





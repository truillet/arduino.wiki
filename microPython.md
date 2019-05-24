# MicroPython

## installer MicroPython sur un NodeMCU (ESP8266)
Pour installer MicroPython sur un NodeMCU, il faut ... un NodeMCU (avec une taille minimum requise de 1 Mo de mémoire).

Ensuite, il faut télécharger le firmware MicroPython (.bin) de la page [*téléchargement MicroPython*](http://micropython.org/download#esp8266) (préférez le firmware stable).
Nous allons utiliser l'outil [*esptool*](https://github.com/espressif/esptool) avec python (2.x ou 3.x) pour flasher le firmware.

La dernière version de *esptool.py* peut être directement installée via la commande **pip**

`$ pip install esptool`

Si une ancienne version pré-existe sur le NodeMCU, il vaut mieux d'effacer le firmware. Utilisez la commande :

`$ esptool.py --port COM5 erase_flash`

Il ne reste plus qu'à flasher le firmware sur le NodeMCU. Pour ce faire, repérer le port série sur lequel le NodeMCU est branché (COMxx sous windows, /dev/ttyACMx sous Linux). Ensuite, lancez la commande suivante (en remplaçant COMx par le bon port et esp8266-xxx-vx.xx.bin par le bon nom du fichier téléchargé) : 

`$ esptool.py --port COMx --baud 115200 write_flash --flash_size=detect 0 esp8266-xxx-vx.xx.bin`

"Et voilà" ! MicroPython est accessible depuis votre PC soit en mode REPL (**R**ead-**E**val **P**rint **L**oop) soit au travers d'un IDE

## Utiliser le mode REPL
Sous windows, vous pouvez utiliser un logiciel comme [puTTY](https://www.putty.org)
Renseignez le port COM utilisé, la vitesse de transmission (115200 bauds relativement à la commande utilisée plus haut) et ouvrez la console.

## Utiliser un IDE MicroPython

* Télécharger l'[IDE](https://github.com/DFRobot/uPyCraft) {[livre en ligne](http://docs.dfrobot.com/upycraft/)}

# generateur_mpd
Ce code vous permettra de générer un mot de passe fort et complexe, avec la longueur de votre choix.

import random
import string

longueur = int(input("Longueur du mot de passe : "))
complexe = input("Inclure chiffres et symboles ? (oui/non) ").lower()

lettres = string.ascii_letters
chiffres = string.digits
symboles = string.punctuation

if complexe == "oui":
    caractere = lettres + chiffres + symboles
else:
    caractere = lettres

mot_de_passe = "".join(random.choice(caractere) 
for _ in range(longueur))
print("Mot de passe généré :", mot_de_passe)

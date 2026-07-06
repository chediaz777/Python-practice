[happy_new_year.py](https://github.com/user-attachments/files/29714172/happy_new_year.py)

# Animación de Año Nuevo 🥳
# Imprime el mensaje letra por letra, como máquina de escribir

import time

sentence = 'NEW YEAR 2026🥳'

time.sleep(1)
print('        HAPPY !!!!')

for letter in sentence:
    time.sleep(.5)
    print(letter, end=' ', flush=True)

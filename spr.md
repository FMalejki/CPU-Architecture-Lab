# Laboratorium 1 - Technika Mikroprocesorowa:

## Zadanie 1
- Program w assemblerze:
```
load_store_program = [\
  0x80, \
  0x90, \
  0xEE, \
  0x86, \
  0xDD, \
  0x20, \
  0xEE, \
  0x00, \
  0x00, 0x00, 0x00, 0x00, 0x00, 0x05, 0x00, 0x00]
  ```

| Adres | Kod | Kod binarny | Mnemonik | Opis |
|:------:|:----:|:------------:|:----------|:------|
| 00 | 80 | 1000 0000 | mov r0, #0 | 1. Wpisz do rejestru **r0** wartość **0** |
| 01 | 90 | 1001 0000 | mov r1, #0 | 1. Wpisz do rejestru **r1** wartość **0** |
| 02 | EE | 1110 1110 | str r0, 14 | 2. Zapisz wartość **0** do komórki pamięci o adresie **14** |
| 03 | 86 | 1000 0110 | mov r0, #6 | 3. Wpisz do rejestru **r0** wartość **6** |
| 04 | DD | 1101 1101 | ldr r1, 13 | 4. Załaduj do rejestru **r1** wartość komórki pamięci o adresie **13** |
| 05 | 20 | 0010 0000 | add r0, r1 | 4. Dodaj wartości rejestrów **r0** i **r1** i zapisz wynik do **r0** |
| 06 | EE | 1110 1110 | str r0, 14 | 5. Zapisz wartość z rejestru **r0** do komórki pamięci o adresie **14** |
| 07 | 00 | 0000 0000 | jmp 0 | 6. Skocz do instrukcji pod adresem **0** *(zapętlenie programu)* |

![task1](images/task1.png)

## Zadanie 2

Callback:
```
def undefined(address):
    print(f'Undefined instruction at address 0x{address:02X}')
```
Jeśli niezdefiniowane to wywołaj callback:
```
if not handled and self.undefined_cb:
    self.undefined_cb(self.mem_address)
    self.state = 0
    return
```
Konstruktor:
```
  def __init__(self, mem, undefined_cb):
    self.mem = mem
    self.reset()
    self.__opcode_h = 0
    self.__opcode_l = 0
    self.undefined_cb = undefined_cb
```
Nowy program:
```
load_store_program = [\
  0x80, \
  0x90, \
  0xEE, \
  0x86, \
  0xDD, \
  0x20, \
  0xEE, \
  0x77, \
  0x00, 0x00, 0x00, 0x00, 0x00, 0x05, 0x00, 0x00]
```
![task2](images/task2.png)

## Zadanie 3

Dodatkowa instrukcja (dla 0x3)
```
elif self.__opcode_h == 0x3:
    # DODATKOWA INSTRUKCJA ODEJMOWANIE
    self.r1 = (self.r1 - self.r0) & 0xF
```

Dodatkowa instrukcja z mnozeniem
```
elif self.__opcode_h == 0x4:
    result = self.r1 * self.r0
    self.r0 = result & 0xF
    self.r1 = (result >> 4) & 0xF
```

![task3](images/task3.png)

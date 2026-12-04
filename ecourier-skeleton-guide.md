# eCourier — разбор кода скелет-программы `Paper_1.py`

Учебный разбор скелет-программы игры **eCourier** для подготовки к OxfordAQA International GCSE Computer Science Paper 1 (9210/1).

Источник: `../source/Paper_1_ (1).py` + правила игры из `../source/Preliminary_Material_IGCSE_2 (1).pdf`.

---

## 1. Что делает программа

`eCourier` — консольная игра, в которой игроки соревнуются за доставку посылок.

Один раунд:

1. Программа случайно выбирает место **pick-up** (откуда забрать посылку).
2. Программа случайно выбирает другое место **drop-off** (куда её доставить).
3. Каждый игрок делает ставку — сколько он хочет получить за работу.
4. Побеждает игрок с **самой низкой** ставкой.
5. Победитель платит за пройденное расстояние: сначала до pick-up, затем от pick-up до drop-off.
6. Баланс победителя меняется по формуле:

   `новый баланс = старый баланс + ставка - стоимость`

7. Победитель перемещается в точку drop-off.
8. Игра продолжается, пока кто-то не достигнет баланса **100**.

Ключевая идея: ставка — это доход игрока, а расстояние — его расход. Можно выиграть работу, но потерять деньги, если ставка меньше стоимости поездки.

---

## 2. Карта программы

| Часть | Назначение |
|---|---|
| `import random` | случайные места, случайные позиции игроков, случайный порядок ставок |
| `class playerData` | шаблон одного игрока и его атрибутов |
| `processBids` | поиск победителя, расчёт стоимости, обновление баланса и позиции |
| `collectBids` | сбор ровно одной ставки с каждого игрока в случайном порядке |
| `displayStatus` | вывод баланса и топлива всех игроков |
| `getPickUpLocation` | случайное место pick-up |
| `getDropOffLocation` | случайное место drop-off, не совпадающее с pick-up |
| `drawStreet` | рисование улицы и позиций игроков |
| `addPlayer` | добавление нового игрока |
| `addPlace` | добавление нового места |
| `displayMenu` | вывод меню |
| `playGame` | основной игровой цикл |
| `main` | создание игры и обработка меню |

Поток выполнения:

```text
main()
  └── меню
        ├── (1) addPlayer()
        ├── (2) addPlace()
        ├── (3) playGame()
        │       └── цикл раундов:
        │             displayStatus()
        │             drawStreet()
        │             getPickUpLocation()
        │             getDropOffLocation()
        │             collectBids()
        │             processBids()
        │             проверка баланса >= 100
        └── (4) выход
```

---

## 3. Данные программы

### 3.1. Список `places`

```python
places = ["Gym", "Cafe", "Office", "Garage", "Station", "Market", "School"]
```

Это **список строк**. Порядок элементов — это порядок домов на улице.

| Индекс | Место |
|---:|---|
| 0 | Gym |
| 1 | Cafe |
| 2 | Office |
| 3 | Garage |
| 4 | Station |
| 5 | Market |
| 6 | School |

Важно: позиция игрока — это **индекс**, а не название места. Например, `position = 2` означает Office.

### 3.2. Класс `playerData`

```python
class playerData():
  def __init__(self, position):
    self.fuel = 30
    self.balance = 50
    self.bid = -1
    self.position = position
```

| Атрибут | Начальное значение | Смысл |
|---|---:|---|
| `fuel` | 30 | топливо; в скелете только выводится и сбрасывается |
| `balance` | 50 | деньги игрока |
| `bid` | -1 | ставка; `-1` означает «ставка ещё не сделана» |
| `position` | передаётся в конструктор | индекс места на улице |

`__init__` — конструктор. Он автоматически вызывается при создании объекта:

```python
p = playerData(0)
```

После этого `p` — отдельный объект со своими значениями атрибутов.

### 3.3. Список `players`

```python
players = [playerData(0), playerData(len(places) - 1)]
```

В начале игры создаются два игрока:

- Player 1 — индекс 0, то есть **Gym**;
- Player 2 — индекс 6, то есть **School**.

---

## 4. Полный код с комментариями

Ниже — тот же скелет, но с поясняющими комментариями.

```python
import random

class playerData():
  def __init__(self, position):
    self.fuel = 30          # топливо (в скелете не расходуется)
    self.balance = 50       # стартовый баланс
    self.bid = -1           # -1 = ставка ещё не сделана
    self.position = position  # индекс места на улице

def processBids(places, players, pickUp, dropOff):
    # Ищем игрока с минимальной ставкой.
    winningBid = players[0].bid
    winningIndex = 0
    for p in range(1, len(players)):
        if players[p].bid < winningBid:
            winningBid = players[p].bid
            winningIndex = p

    print(f"Player {winningIndex + 1} wins the job")
    print()

    # Считаем расстояние: игрок -> pick-up -> drop-off.
    distanceToPickup = abs(players[winningIndex].position - places.index(pickUp))
    distanceBetweenLocations = abs(places.index(pickUp) - places.index(dropOff))
    cost = distanceToPickup + distanceBetweenLocations

    # Победитель получает ставку и платит стоимость поездки.
    players[winningIndex].balance = players[winningIndex].balance + players[winningIndex].bid - cost
    players[winningIndex].position = places.index(dropOff)

def collectBids(places, players):
    # Сбрасываем старые ставки.
    for p in range(len(players)):
        players[p].bid = -1

    bidCount = 0
    # Каждый игрок должен сделать ровно одну ставку.
    while bidCount < len(players):
        bidder = random.randint(0, len(players) - 1)
        if players[bidder].bid == -1:
            players[bidder].bid = int(input(f"Player {bidder + 1}'s bid: "))
            bidCount = bidCount + 1

def displayStatus(players):
    for p in range(len(players)):
        print(f"Player {p + 1} - Balance: {players[p].balance} - Fuel: {players[p].fuel}")
    print()

def getPickUpLocation(places):
    placeIndex = random.randint(0, len(places) - 1)
    place = places[placeIndex]
    return place

def getDropOffLocation(places, start):
    place = start
    # Повторяем, пока не выберем место, отличное от start.
    while place == start:
        placeIndex = random.randint(0, len(places) - 1)
        place = places[placeIndex]
    return place

def drawStreet(places, players):
    for place in range(len(places)):
        line = ""
        for p in range(len(players)):
            if players[p].position == place:
                line = line + str(p + 1) + " "
            else:
                line = line + "  "
        line = line + " " + places[place]
        print(line)
        if place < len(places) - 1:
            print("       |")
    print()

def addPlayer(places, players):
    players.append(playerData(random.randint(0, len(places) - 1)))
    print(f"Player {len(players)} added")

def addPlace(places, players):
    newPlace = input("Enter new place: ")
    places.append(newPlace)
    # В скелете новый дом всегда «перемещает» второго игрока.
    players[1].position = len(places) - 1
    print(f"{newPlace} added")

def displayMenu():
    print("(1) Add player")
    print("(2) Add place")
    print("(3) Play game")
    print("(4) Quit")

def playGame(places, players):
    winningBalance = 100
    playing = True

    # Сбрасываем баланс и топливо перед новой игрой.
    for p in range(len(players)):
        players[p].balance = 50
        players[p].fuel = 30

    while playing:
        displayStatus(players)
        drawStreet(places, players)

        pickUp = getPickUpLocation(places)
        dropOff = getDropOffLocation(places, pickUp)
        print(f"Transport a package from the {pickUp} to the {dropOff}")

        collectBids(places, players)
        processBids(places, players, pickUp, dropOff)

        # Проверяем, не достиг ли кто-то 100.
        for p in range(len(players)):
            if players[p].balance >= winningBalance:
                print(f"Player {p + 1} has won")
                playing = False

def main():
    places = ["Gym", "Cafe", "Office", "Garage", "Station", "Market", "School"]
    players = [playerData(0), playerData(len(places) - 1)]
    selection = ""

    while selection != "4":
        displayMenu()
        selection = input()

        if selection == "1":
            addPlayer(places, players)
        elif selection == "2":
            addPlace(places, players)
        elif selection == "3":
            playGame(places, players)
        elif selection == "4":
            print("Thank you for playing")

if __name__ == "__main__":
    main()
```

---

## 5. Разбор функций

### 5.1. `playerData.__init__(self, position)`

Строки 3–8.

Создаёт объект игрока и задаёт четыре атрибута.

```python
p = playerData(3)
```

Результат:

- `p.fuel == 30`
- `p.balance == 50`
- `p.bid == -1`
- `p.position == 3`

`self` — ссылка на создаваемый объект. Без `self` атрибуты были бы локальными переменными и не сохранились бы в объекте.

Типичные вопросы:

- Что такое конструктор?
- Зачем нужен `self`?
- Какие начальные значения у атрибутов?
- Чем класс отличается от объекта?

---

### 5.2. `processBids(places, players, pickUp, dropOff)`

Строки 10–23.

Это самая важная функция для трассировки. Она делает четыре вещи:

1. находит минимальную ставку;
2. определяет победителя;
3. считает стоимость поездки;
4. обновляет баланс и позицию победителя.

#### Поиск победителя

```python
winningBid = players[0].bid
winningIndex = 0
for p in range(1, len(players)):
    if players[p].bid < winningBid:
        winningBid = players[p].bid
        winningIndex = p
```

Ставка первого игрока берётся как начальное значение. Затем остальные игроки сравниваются с текущим минимумом.

Особенность: сравнение **строгое** (`<`). Если у двух игроков одинаковая минимальная ставка, победитель не меняется. Поэтому при ничьей побеждает игрок с **меньшим индексом**, то есть тот, кто встретился раньше.

Пример: ставки `[6, 6]` → победит Player 1.

#### Расчёт стоимости

```python
distanceToPickup = abs(players[winningIndex].position - places.index(pickUp))
distanceBetweenLocations = abs(places.index(pickUp) - places.index(dropOff))
cost = distanceToPickup + distanceBetweenLocations
```

Формула:

```text
стоимость = |позиция игрока - индекс pick-up|
          + |индекс pick-up - индекс drop-off|
```

`abs()` возвращает модуль числа, поэтому результат всегда неотрицательный.

Пример из Preliminary Material:

- Player 1 стоит в Gym (0);
- pick-up — Office (2);
- drop-off — Market (5).

```text
стоимость Player 1 = |0 - 2| + |2 - 5| = 2 + 3 = 5
```

Для Player 2 в School (6):

```text
стоимость Player 2 = |6 - 2| + |2 - 5| = 4 + 3 = 7
```

#### Обновление победителя

```python
players[winningIndex].balance = players[winningIndex].balance + players[winningIndex].bid - cost
players[winningIndex].position = places.index(dropOff)
```

Баланс:

```text
новый баланс = старый баланс + ставка - стоимость
```

Позиция:

```text
новая позиция = индекс drop-off
```

Функция ничего не возвращает (`None`), но **изменяет объекты** в списке `players`. Это пример функции с побочными эффектами.

#### Что функция не делает

- не проверяет, хватает ли топлива;
- не проверяет, что ставка положительная;
- не проверяет, что список игроков не пуст;
- не проверяет уникальность названий мест;
- не останавливает игру при отрицательном балансе.

---

### 5.3. `collectBids(places, players)`

Строки 25–33.

Собирает по одной ставке с каждого игрока.

```python
for p in range(len(players)):
    players[p].bid = -1
```

Сначала все ставки сбрасываются в `-1`. Это важно: старые ставки не должны участвовать в новом раунде.

```python
bidCount = 0
while bidCount < len(players):
    bidder = random.randint(0, len(players) - 1)
    if players[bidder].bid == -1:
        players[bidder].bid = int(input(f"Player {bidder + 1}'s bid: "))
        bidCount = bidCount + 1
```

`bidCount` считает, сколько игроков уже сделали ставку. Цикл заканчивается, когда их число равно количеству игроков.

Случайный выбор `bidder` означает, что порядок ввода ставок каждый раз разный. Если случайно выбран игрок, который уже сделал ставку, ничего не происходит — цикл просто выбирает другого.

Параметр `places` в этой функции не используется. Он остаётся в сигнатуре, вероятно, для единообразия вызовов.

Проблемы скелета:

- `int(input(...))` падает с `ValueError`, если ввести текст;
- отрицательные ставки принимаются;
- нет верхней границы ставки;
- нет проверки, что ставка вообще имеет смысл.

---

### 5.4. `displayStatus(players)`

Строки 35–38.

```python
for p in range(len(players)):
    print(f"Player {p + 1} - Balance: {players[p].balance} - Fuel: {players[p].fuel}")
print()
```

Выводит для каждого игрока:

```text
Player 1 - Balance: 50 - Fuel: 30
Player 2 - Balance: 50 - Fuel: 30
```

Функция не показывает позицию, ставку и имя (имени в скелете нет). `p + 1` нужен потому, что индексы начинаются с 0, а игроки нумеруются с 1.

---

### 5.5. `getPickUpLocation(places)`

Строки 40–43.

```python
placeIndex = random.randint(0, len(places) - 1)
place = places[placeIndex]
return place
```

Выбирает случайный индекс от 0 до `len(places) - 1` включительно и возвращает название места.

`random.randint(a, b)` включает обе границы. Для списка из 7 элементов возможны индексы 0–6.

Более короткий эквивалент:

```python
return random.choice(places)
```

Если список пуст, `randint(0, -1)` вызовет ошибку.

---

### 5.6. `getDropOffLocation(places, start)`

Строки 45–50.

```python
place = start
while place == start:
    placeIndex = random.randint(0, len(places) - 1)
    place = places[placeIndex]
return place
```

Функция гарантирует, что drop-off не совпадает с pick-up.

Особенности:

- сравниваются **строки**, а не индексы;
- если в списке только одно место, цикл никогда не закончится — бесконечный цикл;
- если все места имеют одинаковое название, тоже будет бесконечный цикл;
- если есть хотя бы два разных названия, рано или поздно будет выбрано другое.

---

### 5.7. `drawStreet(places, players)`

Строки 52–64.

Рисует улицу в консоли.

```python
for place in range(len(places)):
    line = ""
    for p in range(len(players)):
        if players[p].position == place:
            line = line + str(p + 1) + " "
        else:
            line = line + "  "
    line = line + " " + places[place]
    print(line)
    if place < len(places) - 1:
        print("       |")
```

Для каждого места:

- создаётся пустая строка `line`;
- для каждого игрока добавляется его номер, если он стоит на этом месте, иначе два пробела;
- в конец добавляется название места;
- между местами печатается вертикальная черта, кроме последнего места.

Пример начальной улицы:

```text
1    Gym
       |
     Cafe
       |
     Office
       |
     Garage
       |
     Station
       |
     Market
       |
  2  School
```

Если два игрока стоят на одном месте, на этой линии появятся оба номера, например `1 2`.

Если позиция игрока выходит за пределы списка, он просто не будет отображён.

---

### 5.8. `addPlayer(places, players)`

Строки 66–68.

```python
players.append(playerData(random.randint(0, len(places) - 1)))
print(f"Player {len(players)} added")
```

Создаёт нового игрока на случайной позиции и добавляет его в конец списка.

Новый игрок получает стандартные значения: `balance = 50`, `fuel = 30`, `bid = -1`.

Нет:

- запроса имени;
- ограничения на количество игроков;
- проверки, что список мест не пуст.

При пустом списке `randint(0, -1)` вызовет ошибку.

---

### 5.9. `addPlace(places, players)`

Строки 70–74.

```python
newPlace = input("Enter new place: ")
places.append(newPlace)
players[1].position = len(places) - 1
print(f"{newPlace} added")
```

Функция добавляет новое место в конец списка, а затем **всегда перемещает второго игрока** в это новое место.

Проблемы:

- если игроков меньше двух, `players[1]` вызывает `IndexError`;
- перемещается именно второй игрок, даже если игроков больше;
- пустое название принимается;
- дубликат названия принимается;
- если возникает `IndexError`, место уже добавлено в список — программа падает в частично изменённом состоянии.

Строку

```python
players[1].position = len(places) - 1
```

на экзамене часто просят объяснить или исправить. Если по заданию место должно просто добавляться, её нужно удалить.

---

### 5.10. `displayMenu()`

Строки 76–80.

Просто печатает четыре пункта меню:

```text
(1) Add player
(2) Add place
(3) Play game
(4) Quit
```

Функция ничего не возвращает и не читает ввод.

---

### 5.11. `playGame(places, players)`

Строки 82–99.

Основной игровой цикл.

```python
winningBalance = 100
playing = True
```

Победа — баланс **100 или больше**.

```python
for p in range(len(players)):
    players[p].balance = 50
    players[p].fuel = 30
```

Сбрасывает баланс и топливо перед игрой.

Важно: **позиции игроков не сбрасываются**. Если игра запускается повторно, игроки остаются там, где закончили прошлую игру. Ставки не сбрасываются здесь, но `collectBids` сбросит их в начале первого раунда.

```python
while playing:
    displayStatus(players)
    drawStreet(places, players)

    pickUp = getPickUpLocation(places)
    dropOff = getDropOffLocation(places, pickUp)
    print(f"Transport a package from the {pickUp} to the {dropOff}")

    collectBids(places, players)
    processBids(places, players, pickUp, dropOff)
```

Каждый раунд:

1. показывает состояние игроков;
2. рисует улицу;
3. выбирает pick-up и drop-off;
4. собирает ставки;
5. обрабатывает их.

```python
for p in range(len(players)):
    if players[p].balance >= winningBalance:
        print(f"Player {p + 1} has won")
        playing = False
```

После раунда проверяется баланс каждого игрока. Если кто-то достиг 100, печатается победитель и `playing` становится `False`, поэтому следующий проход `while` не начнётся.

Особенность: здесь нет `break`. Если у нескольких игроков баланс уже `>= 100`, программа напечатает несколько победителей. В обычной игре баланс меняется только у одного игрока за раунд, поэтому это редко проявляется, но на экзамене такую деталь могут спросить.

---

### 5.12. `main()`

Строки 101–115.

```python
places = ["Gym", "Cafe", "Office", "Garage", "Station", "Market", "School"]
players = [playerData(0), playerData(len(places) - 1)]
selection = ""
```

Создаёт улицу и двух игроков.

```python
while selection != "4":
    displayMenu()
    selection = input()

    if selection == "1":
        addPlayer(places, players)
    elif selection == "2":
        addPlace(places, players)
    elif selection == "3":
        playGame(places, players)
    elif selection == "4":
        print("Thank you for playing")
```

Меню работает, пока не введено `"4"`.

Если ввести что-то другое, ничего не произойдёт: программа просто покажет меню снова. Это не ошибка, но и не полноценная валидация.

`input()` возвращает строку, поэтому сравнение идёт со строками `"1"`, `"2"` и т.д., а не с числами.

---

### 5.13. Точка входа

Строки 117–118.

```python
if __name__ == "__main__":
    main()
```

`main()` запускается только тогда, когда файл выполняется напрямую.

Если этот файл импортировать как модуль, `main()` автоматически не запустится. Это стандартный приём в Python.

---

## 6. Трассировка одного раунда

### Условие

- Player 1: позиция 0 (Gym), баланс 50;
- Player 2: позиция 6 (School), баланс 50;
- pick-up: Office (индекс 2);
- drop-off: Market (индекс 5);
- ставки: Player 1 = 8, Player 2 = 5.

### Пошагово

| Шаг | Действие | `winningBid` | `winningIndex` | Пояснение |
|---:|---|---:|---:|---|
| 1 | `winningBid = players[0].bid` | 8 | 0 | начинаем с Player 1 |
| 2 | `p = 1`, `5 < 8` | 5 | 1 | Player 2 перебивает |
| 3 | Печать победителя | — | — | `Player 2 wins the job` |
| 4 | `distanceToPickup` | — | — | `abs(6 - 2) = 4` |
| 5 | `distanceBetweenLocations` | — | — | `abs(2 - 5) = 3` |
| 6 | `cost` | — | — | `4 + 3 = 7` |
| 7 | Новый баланс Player 2 | — | — | `50 + 5 - 7 = 48` |
| 8 | Новая позиция Player 2 | — | — | `5` (Market) |

### Итог

```text
Player 2 wins the job

Player 1: balance 50, position 0
Player 2: balance 48, position 5
```

### Другие полезные примеры

**Побеждает Player 1:**

- ставки: Player 1 = 8, Player 2 = 10;
- pick-up Office (2), drop-off Market (5);
- стоимость Player 1: `|0-2| + |2-5| = 5`;
- новый баланс: `50 + 8 - 5 = 53`;
- позиция: 5.

**Ничья:**

- ставки: Player 1 = 5, Player 2 = 5;
- побеждает Player 1, потому что сравнение строгое `<`;
- стоимость Player 1: `|0-2| + |2-5| = 5`;
- новый баланс: `50 + 5 - 5 = 50`;
- позиция: 5.

**Отрицательная ставка:**

- Player 1 = -5, Player 2 = 10;
- Player 1 побеждает, потому что -5 меньше 10;
- стоимость Player 1 = 5;
- новый баланс: `50 + (-5) - 5 = 40`.

Это показывает, почему валидация ставок важна.

---

## 7. Формулы и инварианты

### Формула стоимости

```text
cost = |position - pickup_index| + |pickup_index - dropoff_index|
```

### Формула баланса

```text
new_balance = old_balance + bid - cost
```

### Выбор победителя

```text
winner = игрок с минимальным bid
при равных bid побеждает игрок с меньшим индексом
```

### Условие победы

```text
balance >= 100
```

### Что всегда должно быть истинно в нормальной игре

- каждая позиция — корректный индекс списка `places`;
- pick-up и drop-off — разные места;
- у каждого игрока после `collectBids` есть настоящая ставка, а не `-1`;
- в списке есть хотя бы один игрок;
- в списке есть хотя бы два разных места.

Скелет эти условия не проверяет.

---

## 8. Слабые места скелета

| Место | Проблема | Последствие |
|---|---|---|
| `fuel` | нигде не уменьшается | топливо не влияет на игру |
| `collectBids` | нет `try/except` | текст вместо числа → `ValueError` |
| `collectBids` | нет проверки диапазона | отрицательные и огромные ставки принимаются |
| `processBids` | нет проверки топлива | игрок может ехать без топлива |
| `processBids` | нет учёта отрицательного баланса | игрок может уйти в минус и продолжать играть |
| `processBids` | при равных ставках побеждает меньший индекс | правило ничьей не описано в задании |
| `addPlace` | всегда двигает `players[1]` | `IndexError` при одном игроке |
| `addPlace` | нет проверки пустого имени | в улице появляется пустое место |
| `addPlace` | нет проверки дубликатов | `places.index()` может вернуть не то место |
| `getDropOffLocation` | бесконечный цикл при одном месте | игра зависает |
| `playGame` | нет `break` при победе | потенциально несколько сообщений о победе |
| `main` | неверный пункт меню игнорируется | нет сообщения об ошибке |
| `addPlayer` | нет ограничения на число игроков | игра может стать слишком длинной |
| `processBids` | пустой список игроков | `IndexError` на `players[0]` |

---

## 9. Как исправлять типичные проблемы

### 9.1. Расход топлива

```python
player = players[winningIndex]

if player.fuel >= cost:
    player.fuel = player.fuel - cost
    player.balance = player.balance + player.bid - cost
    player.position = places.index(dropOff)
else:
    print("Not enough fuel")
```

Проверка должна стоять **до** изменения баланса и позиции.

### 9.2. Валидация ставки

```python
def getBid(playerNumber):
    while True:
        try:
            bid = int(input(f"Player {playerNumber}'s bid: "))
        except ValueError:
            print("Enter a whole number.")
            continue

        if 1 <= bid <= 100:
            return bid
        print("Bid must be between 1 and 100.")
```

### 9.3. Ничья по расстоянию

```python
pickupIndex = places.index(pickUp)

winningBid = players[0].bid
winningDistance = abs(players[0].position - pickupIndex)
winningIndex = 0

for p in range(1, len(players)):
    distance = abs(players[p].position - pickupIndex)
    if (players[p].bid < winningBid or
        (players[p].bid == winningBid and distance < winningDistance)):
        winningBid = players[p].bid
        winningDistance = distance
        winningIndex = p
```

### 9.4. Исправленный `addPlace`

```python
def addPlace(places, players):
    newPlace = input("Enter new place: ").strip()

    if newPlace == "":
        print("Place name cannot be empty")
        return

    if newPlace in places:
        print("That place already exists")
        return

    places.append(newPlace)
    print(f"{newPlace} added")
```

### 9.5. Остановка после победы

```python
for p in range(len(players)):
    if players[p].balance >= winningBalance:
        print(f"Player {p + 1} has won")
        playing = False
        break
```

### 9.6. Проверка одного места

Перед запуском игры:

```python
if len(places) < 2:
    print("At least two places are needed")
    return
```

---

## 10. Вопросы в стиле экзамена

### Вопрос 1

**What is the name of the class in the skeleton program?**

Ответ: `playerData`.

### Вопрос 2

**State the initial value of `balance`, `fuel` and `bid`.**

Ответ: `balance = 50`, `fuel = 30`, `bid = -1`.

### Вопрос 3

**What does the value `-1` mean in `bid`?**

Ответ: ставка ещё не сделана. Это sentinel-значение, маркер.

### Вопрос 4

**Why does `collectBids` use a `while` loop instead of a `for` loop?**

Ответ: потому что игроки выбираются в случайном порядке, и заранее неизвестно, сколько попыток потребуется, чтобы каждый сделал ставку. Цикл продолжается, пока `bidCount < len(players)`.

### Вопрос 5

**How is the winner chosen?**

Ответ: побеждает игрок с минимальной ставкой. Если ставки равны, остаётся игрок с меньшим индексом из-за строгого сравнения `<`.

### Вопрос 6

**Write the formula used to calculate the cost.**

Ответ:

```text
cost = abs(player.position - places.index(pickUp))
     + abs(places.index(pickUp) - places.index(dropOff))
```

### Вопрос 7

**What happens to the winner's position and balance?**

Ответ: позиция становится индексом drop-off; баланс увеличивается на ставку и уменьшается на стоимость.

### Вопрос 8

**Why is `fuel` not used?**

Ответ: в скелете это незавершённая функция. `fuel` задаётся и выводится, но ни одна функция его не уменьшает. На экзамене часто просят добавить расход топлива.

### Вопрос 9

**What error occurs in `addPlace` when there is only one player?**

Ответ: `IndexError`, потому что `players[1]` не существует.

### Вопрос 10

**What happens if there is only one place?**

Ответ: `getDropOffLocation` зациклится навсегда, потому что не сможет найти место, отличное от `start`.

### Вопрос 11

**What happens if the user enters text instead of a bid?**

Ответ: `int("text")` вызовет `ValueError`, и программа завершится, если ошибка не обработана.

### Вопрос 12

**What happens if two places have the same name?**

Ответ: `places.index()` вернёт первое вхождение, поэтому расстояние может быть посчитано до другого места.

### Вопрос 13

**What does `abs()` do?**

Ответ: возвращает модуль числа, то есть расстояние между двумя позициями без знака.

### Вопрос 14

**What is the purpose of `if __name__ == "__main__":`?**

Ответ: запустить `main()` только при прямом запуске файла, а не при импорте.

### Вопрос 15

**Give one improvement to make the game fairer when bids are equal.**

Ответ: сравнивать расстояние до pick-up, затем номер игрока. Пример есть в разделе 9.3.

---

## 11. Что запомнить перед экзаменом

- [ ] `playerData` — класс; `__init__` — конструктор; `self` — текущий объект.
- [ ] `balance = 50`, `fuel = 30`, `bid = -1`.
- [ ] `bid = -1` — маркер «ставка не сделана».
- [ ] Побеждает **минимальная** ставка.
- [ ] При равных ставках побеждает игрок с меньшим индексом.
- [ ] `cost = d(игрок, pick-up) + d(pick-up, drop-off)`.
- [ ] `balance = balance + bid - cost`.
- [ ] Позиция победителя становится индексом drop-off.
- [ ] `fuel` в скелете не расходуется.
- [ ] `addPlace` двигает `players[1]` и падает при одном игроке.
- [ ] `getDropOffLocation` зациклится при одном месте.
- [ ] `collectBids` не валидирует ввод.
- [ ] `int(input())` может вызвать `ValueError`.
- [ ] `places.index()` возвращает только первое вхождение.
- [ ] `random.randint(a, b)` включает обе границы.
- [ ] `while` — когда число повторений заранее неизвестно; `for` — когда известно.
- [ ] `if __name__ == "__main__":` — запуск только при прямом выполнении.

---

## 12. Карта строк исходного файла

| Строки | Содержимое |
|---:|---|
| 1 | `import random` |
| 3–8 | класс `playerData`, конструктор и атрибуты |
| 10–23 | `processBids` |
| 25–33 | `collectBids` |
| 35–38 | `displayStatus` |
| 40–43 | `getPickUpLocation` |
| 45–50 | `getDropOffLocation` |
| 52–64 | `drawStreet` |
| 66–68 | `addPlayer` |
| 70–74 | `addPlace` |
| 76–80 | `displayMenu` |
| 82–99 | `playGame` |
| 101–115 | `main` |
| 117–118 | точка входа |

---

## 13. Мини-конспект

```text
places  — список названий; индекс = позиция на улице
players — список объектов playerData

playerData:
    fuel = 30
    balance = 50
    bid = -1
    position = индекс

processBids:
    min bid wins
    cost = |pos - pickup| + |pickup - dropoff|
    balance += bid - cost
    position = dropoff

collectBids:
    reset bids to -1
    random order, one bid each
    no validation

getDropOffLocation:
    random place != pickup
    infinite loop if only one place

addPlace:
    appends place
    moves players[1]   <-- потенциальная ошибка

playGame:
    reset balance/fuel
    loop: show -> job -> bids -> process -> check 100
```

Этот файл можно использовать как шпаргалку перед экзаменом и как основу для практических задач в `../ecourier-quiz.html`.

## Tworzenie obiektów w grze zgodnie z architekturą ECS przebiega w następujący sposób:

## 1. Na początku musimy utworzyć nasz obiekt i "dodać" do niego Entity. Dokonujemy tego za pomocą funkcji addEntity z klasy Manager

++++ przykładowy kod ++++

`Manager manager;`
// tworzymy naszego managera (wspólny dla wszystkich obiektów)

`auto& player(manager.addEntity());  ` 
// rezerwujemy w pamięci RAM miejsce na obiekt player i dodajemy mu klasę Entity

## 2. Gdy mamy już utworzony w pamięci komputera obiekt możemy dodać do niego funkcjonalności jakie chcemy żeby miał. Robimy to za pomocą funkcji addComponent zutworzonego wcześniej obiektu

++++ przykładowy kod ++++

`player.addComponent<TransformComponent>(3);`
//dodajemy komponent umożliwiający wyświetlanie oraz manipulacje obiektem
funkcja addComponent tworzy klasę TransformComponent, więc jeśli w nawiasie
podamy jakieś parametry zostanie wywołany odpowiedni konstruktor
klasy TransformComponent

`player.addComponent<SpriteComponent>("assets/player_animations.png", true);`
//dodajemy komponent umożliwiający wyświetlanie animacji

`player.addComponent<KeyboardController>();`
//dodajemy komponent umożliwiający nam poruszanie postacią za pomocą 
klawiatury

`player.addComponent<ColliderComponent>("player");`
//dodajemy komponent umożliwiający nam interakcję "kolizję" z innymi obiektami

## Utworzony w ten sposób obiekt jest zbiorem nadanym mu przez nas funkcjonalności.


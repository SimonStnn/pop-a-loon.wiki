This class represents a balloon that is dislpayed on the screen.

## UML class diagram

```mermaid
classDiagram

class Baloon {
    +element: HTMLElement
    +currentTopOffset: number = 100
    +duration: number
    +popSound: HTMLAudioElement

    +rise(): void
    +remove(): void
    +pop(): Promise~void~
}
```

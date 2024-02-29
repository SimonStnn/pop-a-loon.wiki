This class represents a balloon that is dislpayed on the screen.

## UML class diagram

```mermaid
classDiagram

class Baloon {
    -element: HTMLElement
    -duration: number
    -popSound: HTMLAudioElement

    +isRising(): boolean
    +rise(): void
    +remove(): void
    +pop(): Promise~void~
}
```

# Übung zu Pipes

Erstell eine eigene Angular Pipe mit dem Namen `funny`. Diese Pipe soll jeden zweiten Buchstaben eines String-Values zu einem Großbuchstaben umwandeln.

## Schritt 1: Pipe erstellen

```
ng generate pipe <path/to/pipe>
```

## Schritt 2: Pipe-Logik schreiben

```ts
transform(value: string): string {
  // do some funny magic
  return value;
}
```

## Schritt 3: Pipe anwenden

```html
<p>{{ user.name | funny }}</p>
```
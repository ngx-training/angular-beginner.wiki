# Übung zu den Directives

Erstelle eine Directive, welche die beim MouseHover die Schriftart und die Schriftfarbe ändert.
Die Schriftfarbe soll von außen eingegeben werden kann.

## Schritt 1: Directive erstellen

```
ng generate directive <path/to/directive-name>
```

## Schritt 2: Input-Property erstellen

```ts
@Input() propertyName: type;
```

## Schritt 3: Auf die mouse events hören

```ts
@HostListener('eventNameFromHTML') eventMethodName() {
  // do something
}
```

## Schritt 4: Methode zum Modifizieren von Schriftfarbe erstellen

```ts
private changeFontColor(color: string) {
  this.elementRef.nativeElement.style.color = color;
}
```

## Schritt 5: Methode zum Modifizieren der Schriftart erstellen

```ts
private changeFontFamily(fontFamily: string) {
  // user Renderer2 for changing the font family of host element
}
```

## Schritt 6: Directive anwenden

Irgendwo an einem HTML-Tag oder Component.

```html
<p myDirectiveName myDirectiveInputProperty="value">Test text</p>
```

## Hinweise

Vielleicht soll `ElementRef` und/oder `Renderer2` per Dependency Injection in die Directive geholt werden.
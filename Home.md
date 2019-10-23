# Navigation

- [Demo REST API](./demo-rest-api)
- [HTTP Übungen](./http-exercises)
- [Routing Übung](./routing-exercise)
- [Template Driven Forms](./template-driven-forms)
- [Reactive Forms](./reactive-forms)
- [Directives](./directives)
- [Pipes](./pipes)

# Add Matrial Design Template

### app.component.html

```html

<mat-toolbar color="primary">
  <mat-icon (click)="sideNav.toggle()">{{ sideNav.opened ? 'menu_open' : 'menu' }}</mat-icon>
  <span class="toolbar-title">My App Title</span>
</mat-toolbar>
<mat-sidenav-container class="sidenav-container">
  <mat-sidenav #sideNav mode="side" class="sidenav">
    cooming soon
  </mat-sidenav>
  <mat-sidenav-content>
    <app-test></app-test>
  </mat-sidenav-content>
</mat-sidenav-container>
<mat-toolbar class="footer" color="primary">
  <span>&copy; 2019</span>
</mat-toolbar>

```

### app.component.scss

```scss
.toolbar-title {
  margin-left: 1em;
}

.sidenav-container {
  position: absolute;
  top: 60px;
  bottom: 60px;
  left: 0;
  right: 0;

  .sidenav {
    min-width: 250px;
  }
}

.footer {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
}

```

# Users

### User example data

```ts
users: User[] = [
    {
      name: 'Gregor',
      position: 'Software Engineer',
      salary: 340000.39,
      hobbies: ['Longboard', 'Programming', 'Travelling'],
      canSpeakEnglish: false
    },
    {
      name: 'Thomas',
      position: 'Designer',
      salary: 40000.39,
      hobbies: ['Longboard', 'Programming', 'Travelling'],
      canSpeakEnglish: true
    }
  ];
```
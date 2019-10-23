# HTTP Übungen

Um das `HTTPClientModul` von Angular besser zu verstehen, wollen wir ein paar REST-API-Calls implementieren.

In unserem lokalen JSON-Server haben wir die dazubenötigten Endpunkte.

### Aufgabe 1: API-Endpunkt in die Environments ablegen

Damit wir die Endpunkte nur an einer Stelle pflegen, sollen diese in die `environment.ts` abgelegt werden.

```ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000',
  endpoints: {
    news: '/news',
    users: '/users'
  }
};
```

### Aufgabe 2: Service erstellen

Wie wir gelernt haben, sollen alle HTTP-Calls in einem Service abgelegt werden. So müssen wir jetzt einen Service für `/news`-Endpunkt erstellen.

```
ng generate service <path/to/service-name>
```

### Aufgabe 3: Ein GET-Request schreiben

Beispiel:

```ts
getNews(): Observable<News[]> {
    return this.httpClient.get<News[]>(this.newsUrl);
  }
```


### Hinweise

#### User Interface

```ts
export interface DataUser {
  id?: number;
  title: string;
  firstname: string;
  lastname: string;
  email: string;
  gender: string;
  position: string;
  city: string;
  country: string;
  phone: string;
  zipcode: string;
  company: string;
}
```

### Installation

**NPM**

```
$ npm i -S @ngx-progressbar/core @ngx-progressbar/http
```

**YARN**

```
$ yarn add @ngx-progressbar/core @ngx-progressbar/http
```

### Usage

```ts
import { HttpClientModule } from '@angular/common/http';
import { NgProgressModule } from '@ngx-progressbar/core';
import { NgProgressHttpModule } from '@ngx-progressbar/http';

@NgModule({
  imports: [
    // ...
    HttpClientModule,
    NgProgressModule.forRoot(),
    NgProgressHttpModule.forRoot()
  ]
})
```

And just add the progress bar component in your template

```html
<ng-progress></ng-progress>
```

The progress will start and complete automatically with your HTTP requests. no need to call `start()`/`complete()` manually.

**NgProgressHttpConfig API**

| Name               | Default     | Description                                                |
| ------------------ | :---------: | ---------------------------------------------------------- |
| **id**             | root        | *Progress bar ID.*                                         |
| **silentApis**     | [ ]         | *Array of silent APIs which will be ignored.*              |

See [Http stackblitz](https://stackblitz.com/edit/ngx-progressbar-http)

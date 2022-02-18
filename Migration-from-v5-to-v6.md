### Before

Before version 6, there were 3 packages each one published in its own under one domain package

`npm i @ngx-progressbar/core @ngx-progressbar/http @ngx-progressbar/router`

```ts
import { NgProgressModule } from '@ngx-progressbar/core';
import { NgProgressHttpModule } from '@ngx-progressbar/http';
import { NgProgressRouterModule } from '@ngx-progressbar/router';
```

### After

After version 6, all the packages is combined and published in one npm package

`npm i ngx-progressbar`

```ts
import { NgProgressModule } from 'ngx-progressbar';
import { NgProgressHttpModule } from 'ngx-progressbar/http';
import { NgProgressRouterModule } from 'ngx-progressbar/router';
```
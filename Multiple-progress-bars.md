If you need more than one the progress bar, just give it a unique `id`

```html
<ng-progress id="login-loader"></ng-progress>
<ng-progress id="posts_Loader"></ng-progress>
<ng-progress id="mainLoader"></ng-progress>
```

Under the hood each progress bar will get a unique progress worker.

See [multiple progress bars stackblitz](https://stackblitz.com/edit/ngx-progressbar-mutliple-instances)
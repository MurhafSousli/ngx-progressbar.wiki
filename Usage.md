### Installation

**NPM**

```
npm i -S @ngx-progressbar/core
```

**YARN**

```
yarn add @ngx-progressbar/core
```

### Usage

Import `NgProgressModule` in the root module

```ts
import { NgProgressModule } from '@ngx-progressbar/core';

@NgModule({
  imports: [
    NgProgressModule.forRoot()
  ]
})
```

 > You can set [global config](https://github.com/MurhafSousli/ngx-progressbar/wiki/Global-config) for all progress bars using `NgProgressModule.forRoot(config)`.

After you imported `NgProgressModule` in your root module, you can now use the component `<ng-progress>` and there are 3 ways to use the progress bar:

## Example 1: Directly from the template

```html
<ng-progress #progressBar></ng-progress>
<button (click)="progressBar.start()">Start</button>
<button (click)="progressBar.complete()">Complete</button>
```

## Example 2: Using `ViewChild`

```ts
@Component({
  selector: 'app-home',
  template: `
    <ng-progress></ng-progress>
  `
})
export class HomeComponent implements AfterViewInit {

  @ViewChild(NgProgressComponent) progressBar: NgProgressComponent;

  ngAfterViewInit() {
    this.progressBar.start();
  }
}  
```

## Example 3: Using the service

```ts
@Component({
  selector: 'app-header',
  template: `
    <ng-progress></ng-progress>
  `
})
export class HeaderComponent {
}

@Component({
  selector: 'app-home'
})
export class HomeComponent {

  progressRef: NgProgressRef;
  constructor(private progress: NgProgress) {
  }
  
  ngOnInit() {
    this.progressRef = progress.ref();
  }

  startLoading() {
    this.progressRef.start();
  }

  completeLoading() {
    this.progressRef.complete();
  }

  changeProgressColor() {
    this.progressRef.setConfig({ color: 'green' });
  }
}
```

See [Stackblitz example](https://stackblitz.com/edit/ngx-progressbar)
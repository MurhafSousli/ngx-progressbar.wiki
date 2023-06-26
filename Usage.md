## Installation

Install it with **npm**

```
npm i ngx-progressbar
```

## Usage

### Example 1: Directly from the template

Import `NgProgressModule`

```ts
import { NgProgressModule } from 'ngx-progressbar';

@Component({
  selector: 'app-root',
  template: `
    <ng-progress #progressBar></ng-progress>
    <button (click)="progressBar.start()">Start</button>
    <button (click)="progressBar.complete()">Complete</button>
  `,
  styleUrls: ['./app.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush,
  standalone: true,
  imports: [NgProgressModule]
})
export class AppComponent {
}
```

### Example 2: Using the component reference with `ViewChild`

```ts
import { NgProgressModule, NgProgressComponent } from 'ngx-progressbar';

@Component({
  selector: 'app-home',
  template: `
    <ng-progress></ng-progress>
  `,
  standalone: true,
  imports: [NgProgressModule]
})
export class HomeComponent implements AfterViewInit {

  @ViewChild(NgProgressComponent) progressBar: NgProgressComponent;

  ngAfterViewInit() {
    this.progressBar.start();
  }
}  
```

### Example 3: Using `NgProgress` service

```ts
import { NgProgressModule, NgProgress, NgProgressRef } from 'ngx-progressbar';

@Component({
  selector: 'app-home',
  template: `
    <ng-progress id="myProgress"></ng-progress>
  `,
  standalone: true,
  imports: [NgProgressModule]
})
export class HomeComponent {

  progressRef: NgProgressRef;
  constructor(private progress: NgProgress) {
  }
  
  ngOnInit() {
    this.progressRef = progress.ref('myProgress');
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
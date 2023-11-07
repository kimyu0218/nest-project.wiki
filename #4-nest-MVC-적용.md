## hbs 설치
먼저, view를 위한 템플릿 엔진을 설치한다.

```bash
npm install --save hbs
```

hbs 설치 후, `NestExpressApplication`을 생성하여 `static`, `views` 디렉토리를 지정하고 `hbs` 템플릿 엔진을 연결한다.
```ts
const app: NestExpressApplication =
    await NestFactory.create<NestExpressApplication>(AppModule);

app.useGlobalPipes(new ValidationPipe());

app.useStaticAssets(join(__dirname, '..', 'public'));
app.setBaseViewsDir(join(__dirname, '..', 'views'));
app.setViewEngine('hbs');
```

<br>

## view 렌더링
`views` 디렉토리를 생성하고 하위에 `index.hbs` 템플릿을 생성한다.
```hbs
<html lang='en'>
  <head>...</head>
  <body>
    {{message}}
  </body>
</html>
```
`@Render()` 데코레이터를 이용하여 사용할 템플릿을 지정한다. 리턴값의 `message`는 템플릿의 `message`에 대입된다.
```ts
import { Controller, Get, Render } from '@nestjs/common';
import { AppService } from './app.service';

@Controller()
export class AppController {
  constructor(private readonly appService: AppService) {}

  @Get()
  @Render('index') // views/index.hbs 렌더링
  root() {
    return { message: 'Hello, nest!' };
  }
}
```

### 동적 템플릿 렌더링
렌더링할 템플릿을 동적으로 결정해야 하는 경우, `@Render()`가 아닌 `@Res()` 데코레이터를 사용하고, 경로 핸들러에 뷰 이름을 전달해줘야 한다.
```ts
import { Controller, Get, Render, Res } from '@nestjs/common';
import { Response } from 'express';
import { AppService } from './app.service';

@Controller()
export class AppController {
  constructor(private readonly appService: AppService) {}
  ...
  @Get('/dynamic')
  dynamicRender(@Res() res: Response) {
    return res.render(this.appService.getViewName(), {
      message: 'Dynamic Rendering',
    });
  }
}

```
 
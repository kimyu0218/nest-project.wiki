## pipe
| decorator | implements |
| ---- | ---- |
| `@Injectable()` | `PipeTransform` |

파이프는 `PipeTransform` 인터페이스를 구현한 클래스로, 변형이나 검증 목적으로 사용된다.

- 변형 : 입력값을 원하는 형태로 변환
- 검증 : 입력값을 검사하여 유효한 값이면 패스하고 그렇지 않은 경우 예외 던짐

> [!NOTE]
> 파이프는 유효하지 않은 값인 경우 예외를 던지므로, 파이프에서 예외가 발생하면 이후 메서드가 실행되지 않는다.

> [!NOTE]
> 파이프를 전역으로 사용하고 싶다면 `useGlobalPipes()` 메서드를 통해 파이프를 등록하면 된다.
```ts
async function bootstrap() {
  const app: INestApplication<any> = await NestFactory.create(AppModule);
  app.useGlobalPipes(new ValidationPipe());
  await app.listen(3000);
}
```

<br>

### 내장 파이프
nest는 기본적으로 사용할 수 있는 다양한 파이프들이 내장되어 있다.

- 검증 : `ValidationPipe`
- 변형 : `ParseIntPipe` , `ParseFloatPipe` , `ParseBoolPipe` , `ParseArrayPipe` , `ParseUUIDPipe` , `ParseEnumPipe`  , `ParseFilePipe` , `DefaultValuePipe`

아래 `findOne` 메서드는 `id`에 해당하는 멤버를 조회한다. `id` 값이 정수형이 아닌 경우, `ParseIntPipe`에서 `400 Bad Request` 예외를 던진다.
```ts
@Get(':id')
findOne(@Param('id', ParseIntPipe) id: string) {
  return this.membersService.findOne(+id);
}
```

> [!NOTE]
> `Parse*` 파이프는 인자값이 반드시 필요하므로 `null`이나 `undefined`를 받으면 예외를 던진다. 엔드포인트가 누락된 쿼리스트링을 처리할 수 있도록 하려면 `Parse*` 전에 기본값을 넣어줘야 한다.
```ts
@Query('page', new DefaultValuePipe(0), ParseIntPipe) page: number
```

<br>

### 파이프 커스텀하기 : 클래스 유효성 검증
먼저 `class-validator`와 `class-transformer`를 설치한다.
```bash
npm i --save class-validator class-transformer
```

다음으로 dto 클래스에 유효성을 검증하는 데코레이터를 붙여준다.
```ts
import { IsString, IsInt } from 'class-validator';

export class CreateMemberDto {
  @IsString()
  name: string;

  @IsInt()
  age: number;
}
```

마지막으로 유효성을 검사하는 `ValidationPipe`를 정의한다. (`ValidationPipe`는 기본적으로 nest에 내장된 파이프이므로 더 많은 옵션을 제공하는 내장 파이프를 사용하는 것을 권장한다.)

```bash
nest generate pipe validation
nest g pi validation
```

```ts
import {
  ArgumentMetadata,
  BadRequestException,
  Injectable,
  PipeTransform,
  Type,
} from '@nestjs/common';
import { plainToInstance } from 'class-transformer';
import { ValidationError, validate } from 'class-validator';

@Injectable()
export class ValidationPipe implements PipeTransform<any> {
  async transform(value: any, metadata: ArgumentMetadata): Promise<any> {
    const metatype: Type<any> | undefined = metadata.metatype;
    if (!metatype || !this.toValidate(metatype)) {
      return value;
    }
    const object: any = plainToInstance(metatype, value);
    const errors: ValidationError[] = await validate(object);
    if (errors.length > 0) {
      throw new BadRequestException('Validation failed');
    }
    return value;
  }

  private toValidate(metatype: Function): boolean {
    const types: Function[] = [String, Boolean, Number, Array, Object];
    return !types.includes(metatype);
  }
}
```
### nest cli : nest generate
```bash
nest generate <schematic> <name> [options]
nest g <schematic> <name> [options]
```
`nest generate`는 스키마 파일을 생성하고 수정하는 명령어다. 해당 명령어로 [다음 스키마들](https://docs.nestjs.com/cli/usages#nest-generate)을 생성할 수 있다.

<br>

## CRUD 리소스 생성
앞에 나온 `nest generate` 명령으로 CRUD 리소스를 생성할 수 있다. 아래 코드는 `members` 라는 리소스를 생성한다.

```bash
nest generate resource members
nest g res members
```

<br>

## module
| decorator | implements |
| ---- | ---- |
| `@Module()` | - |

모듈은 `@Module()` 데코레이터가 붙은 클래스로, nest가 어플리케이션 구조를 구성하는 데 사용하는 메타데이터를 제공한다.

```ts
// members.module.ts
import { Module } from '@nestjs/common';
import { MembersController } from './members.controller';
import { MembersService } from './members.service';

@Module({
  controllers: [MembersController],
  providers: [MembersService],
})
export class MembersModule {}
```

| properties | description |
| ---- | ---- |
| `providers` | nest 주입자에 의해 인스턴스화 되고 모듈 전체에서 공유될 수 있는 공급자 |
| `controllers` | 컨트롤러 집합 |
| `imports` | 해당 모듈에 필요한 공급자를 내보내는, 가져온 모듈 목록 |
| `exports` | 해당 모듈에서 제공되는 공급자의 하위 집합으로, 이 모듈을 가져오는 다른 모듈에서 사용할 수 있음 |

> [!NOTE]
> nest는 공급자를 캡슐화하므로 캡슐화된 모듈을 먼저 가져오지 않으면 다른 곳에서 공급자를 사용할 수 없다. 모든 곳에서 사용할 수 있는 공급자를 만들고 싶다면 `@Global()` 데코레이터를 붙이면 된다.
```ts
import { Module, Global } from '@nestjs/common';
...
@Global() // global-scoped
@Module({
  controllers: [...],
  providers: [...],
  exports: [...],
})
```

<br>

## controller
| decorator | implements |
| ---- | ---- |
| `@Controller()` | - |

```ts
import {
  Body,
  Controller,
  Delete,
  Get,
  Param,
  Patch,
  Post,
} from '@nestjs/common';
import { CreateMemberDto } from './dto/create-member.dto';
import { UpdateMemberDto } from './dto/update-member.dto';
import { MembersService } from './members.service';

@Controller('members')
export class MembersController {
  constructor(private readonly membersService: MembersService) {}

  @Post()
  create(@Body() createMemberDto: CreateMemberDto) {
    return this.membersService.create(createMemberDto);
  }

  @Get()
  findAll() {
    return this.membersService.findAll();
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.membersService.findOne(+id);
  }

  @Patch(':id')
  update(
    @Param('id') id: string,
    @Body() updateMemberDto: UpdateMemberDto,
  ) {
    return this.membersService.update(+id, updateMemberDto);
  }

  @Delete(':id')
  remove(@Param('id') id: string) {
    return this.membersService.remove(+id);
  }
}
```
> [!NOTE]
> nest는 201번 상태코드를 사용하는 POST 요청을 제외하고 기본적으로 항상 200번을 반환한다. 만약 상태코드를 변경하고 싶다면 핸들러에 `@HttpCode(...)` 데코레이터를 추가하여 상태코드를 변경할 수 있다.


## typeorm 설치
TypeORM은 타입스크립트에서 사용할 수 있는 ORM이다. TypeORM을 사용하기 위해 typeorm과 mysql을 설치한다.
```bash
npm install --save @nestjs/typeorm typeorm mysql2
```

<br>

## 개체 정의
```ts
import { Column, Entity, PrimaryGeneratedColumn } from 'typeorm';

@Entity()
export class Member {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  nickname: string;

  @Column()
  age: number;
}

```

<br>

## provider

서비스, 레포지토리, 팩토리 등 많은 클래스들이 공급자로 취급되고, 의존성으로 주입될 수 있다.

### 의존성 주입

#### 방법 1) 생성자 기반 주입
```ts
// members.controller.ts
constructor(private readonly membersService: MembersService) {}
```

#### 방법 2) 속성 기반 주입

최상위 클래스가 여러 공급자에 의존하는 경우, 하위 클래스가 `super()`를 이용하여 공급자를 끝까지 전달하는 것은 매우 번거로운 일이다. 이를 방지하기 위해 `@Inject()` 데코레이터를 활용한다.
```ts
// members.controller.ts
constructor(
  @Inject('MEMBER_SERVICE')
  private readonly membersService: MembersService,
) {}
```

> [!NOTE]
> 클래스가 다른 클래스를 상속하지 않는다면, 생성자 기반 주입을 권장한다.

<br>

## 데이터베이스 연결
typeorm 설치가 끝났다면, 데이터베이스와 연결하는 과정이 필요하다. 

### 방법 1) DataSource (+ 속성 기반 주입)
먼저, 다음 명령어로 database 모듈을 생성한다.
```bash
nest generate module database
```

다음으로 typeorm의 `DataSource().initialize()` 클래스를 이용하여 데이터베이스와 연결을 맺는 공급자를 정의한다. 이때 DB 관련 환경 변수를 불러오기 위해 `ConfigService`를 주입해줘야 한다.
```ts
// database.providers.ts
import { ConfigService } from '@nestjs/config';
import { DataSource } from 'typeorm';

export const databaseProviders = [
  {
    provide: 'DATA_SOURCE', // for 속성 기반 주입
    inject: [ConfigService],
    useFactory: async (configService: ConfigService) => {
      const dataSource = new DataSource({
        type: 'mysql',
        host: configService.get('db_host'),
        port: configService.get<number>('db_port'),
        username: configService.get('db_username'),
        password: configService.get('db_password'),
        database: configService.get('db_database'),
        entities: [__dirname + '/../**/*.entity{.ts,.js}'],
        synchronize: true,
      });

      return dataSource.initialize();
    },
  },
];
```
데이터베이스 모듈에서는 앞서 정의한 데이터베이스 공급자를 불러오고 다른 모듈에서 이용할 수 있도록 이를 내보낸다.
```ts
// database.module.ts
import { Module } from '@nestjs/common';
import { databaseProviders } from './database.providers';

@Module({
  providers: [...databaseProviders],
  exports: [...databaseProviders],
})
export class DatabaseModule {}

```
앞서 정의한 `databaseProviders`를 이용하여 사용자 테이블에 접근하는 사용자 레포지토리를 만든다.
```ts
// members.providers.ts
import { DataSource } from 'typeorm';
import { Member } from './entities/member.entity';

export const memberProviders = [
  {
    provide: 'MEMBER_REPOSITORY', // for 속성 기반 주입
    useFactory: (datasource: DataSource) => datasource.getRepository(Member),
    inject: ['DATA_SOURCE'], // 속성 기반 주입
  },
];
``` 
이제 사용자와 데이터베이스를 연결해보자. `databaseProviders` 객체를 사용하기 위해 `MembersModule`에세 데이터베이스 모듈을 가져온다.
```ts
import { Module } from '@nestjs/common';
import { DatabaseModule } from 'src/database/database.module';
import { memberProviders } from './member.providers';
import { MembersController } from './members.controller';
import { MembersService } from './members.service';

@Module({
  imports: [DatabaseModule],
  controllers: [MembersController],
  providers: [...memberProviders, MembersService],
})
export class MembersModule {}
```


`MembersService`에서 `@Inject()` 데코레이터를 이용하여 공급자를 넣어주면 TypeORM 연결이 끝난다.
```ts
constructor(
  @Inject('MEMBER_REPOSITORY')
  private membersRepository: Repository<Member>,
) {}
```
<br>

### 방법 2) TypeOrmModule (+ 생성자 기반 주입)
이번엔 `DataSource` 대신 `TypeOrmModule`을 이용하여 데이터베이스를 연결해보자.

다음 명령을 통해 feature 모듈을 생성한다.
```bash
nest generate module feature
```

생성된 `feature.module.ts`에 다음 코드를 작성한다. 1번 방법과 동일하게 `ConfigService`를 주입하여 환경변수에 접근한다.
```ts
import { Module } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { TypeOrmModule } from '@nestjs/typeorm';

@Module({
  imports: [
    TypeOrmModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (configService: ConfigService) => {
        return {
          type: 'mysql',
          host: configService.get('db_host'),
          port: configService.get<number>('db_port'),
          username: configService.get('db_username'),
          password: configService.get('db_password'),
          database: configService.get('db_database'),
          entities: [],
          synchronize: true,
          autoLoadEntities: true,
        };
      },
    }),
  ],
})
export class FeatureModule {}
```

> [!NOTE]
> 수동으로 `entities` 배열에 개체를 추가하는 작업은 매우 귀찮다. 이를 해결하기 위해 `autoLoadEntities` 속성을 `true`로 설정하여 개체를 자동으로 로드한다. `forFeature()` 메서드로 등록된 모든 개체는 `entities` 배열에 자동으로 추가된다.

이제 `forFeature()` 메서드로 개체를 등록해보자. 모듈 파일에 `TypeOrmModule.forFeature()`로 현재 범위에 어떤 레포지토리가 등록되어야 하는지 정의한다.
```ts
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { Member } from './entities/member.entity';
import { MembersController } from './members.controller';
import { MembersService } from './members.service';

@Module({
  imports: [TypeOrmModule.forFeature([Member])],
  controllers: [MembersController],
  providers: [MembersService],
})
export class MembersModule {}
```

typeorm을 사용하는 경우, `@InjectRepository()` 데코레이터로 레포지토리를 간단하게 주입할 수 있다.
```ts
constructor(
  @InjectRepository(Member)
  private membersRepository: Repository<Member>,
) {}
```
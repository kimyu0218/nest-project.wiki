## Configuration 설정
암호화는 단방향 해시와 달리 복호화가 가능하다. 암복호화에 사용되는 키가 노출되면 데이터가 노출될 수 있으므로 각별한 주의가 필요하다. 암호화 키를 `.env` 파일에 저장하기 위해서는 configuration 설정이 필요하다.

### nest config 설치
```bash
npm i --save @nestjs/config
```

> [!NOTE]
> `@nestjs/config`는 `dotenv`에 의존한다.

<br>

### .env 로드

`@nestjs/config` 설치가 끝나면 `ConfigModule`을 불러온다. 일반적으로 루트 모듈에서 `ConfigModule`을 가져오고 `forRoot()`라는 정적 메서드를 사용하여 `.env` 파일을 로드하고 파싱한다. `ConfigService`를 통해 접근할 수 있는 프라이빗 구조에 파싱 결과를 저장한다.

```ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { AppController } from './app.controller';
import { AppService } from './app.service';
import { MembersModule } from './members/members.module';

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    MembersModule,
  ],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

> [!NOTE]
> `isGlobal` 속성을 `true`로 설정하면 다른 모듈에서 계속해서 `ConfigModule`을 가져오지 않아도 된다.

<br>

## 암호화 적용
node에 내장된 `crypto` 모듈을 활용하여 데이터를 암호화/복호화 하는 `CryptoModule`을 만들어보자. 우선 nest cli로 모듈과 서비스를 생성한다.
```bash
nest g module crypto
nest g service crypto
```

### 모듈 정의 : CryptoModule

`CryptoModule`은 데이터를 암호화/복호화하는 비즈니스 로직이 담긴 `CryptoService`를 공급 받고, 다른 모듈에서 사용할 수 있도록 이를 내보낸다.
```ts
import { Module } from '@nestjs/common';
import { CryptoService } from './crypto.service';

@Module({
  providers: [CryptoService],
  exports: [CryptoService],
})
export class CryptoModule {}
```

<br>

### 서비스 정의 : CryptoService
앞서 진행한 Configuration 설정으로 인해, 현재 환경변수를 `ConfigService`에 저장하고 있다. 암호화/복호화 로직을 작성하기 전에 키를 생성하기 위한 비밀번호와 암호화/복호화에 사용되는 알고리즘을 환경변수에서 불러오자.

```ts
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import {
  Cipher,
  Decipher,
  createCipheriv,
  createDecipheriv,
  randomBytes,
  scrypt,
} from 'crypto';
import { promisify } from 'util';

@Injectable()
export class CryptoService {
  private cipher: Cipher;
  private decipher: Decipher;

  constructor(private readonly configService: ConfigService) { // ConfigService 주입
    this.init();
  }

  private async init() {
    const iv: Buffer = randomBytes(16);
    const passwd: string =
      this.configService.get('crypto_passwd') || 'crypto_passwd'; // passwd 가져오기
    const algorithm: string =
      this.configService.get('crypto_algorithm') || 'crypto_algorithm'; // algorithm 가져오기
    const key: Buffer = (await promisify(scrypt)(passwd, 'salt', 32)) as Buffer;
    this.cipher = createCipheriv(algorithm, key, iv);
    this.decipher = createDecipheriv(algorithm, key, iv);
  }
  ...
}
```

`crypto` 모듈 공식 문서를 참고하여 암호화, 복호화 로직을 작성한다.
```ts
encrypt(text: string): Buffer {
  return Buffer.concat([this.cipher.update(text), this.cipher.final()]);
}

decrypt(text: Buffer): Buffer {
  return Buffer.concat([this.decipher.update(text), this.decipher.final()]);
}
```

<br>

### 다른 모듈에서 사용하기
`CryptoService`를 사용하려는 모듈에 `CryptoModule`을 가져오고, `CryptoService`를 공급자로 넣어준다.
```ts
@Module({
  imports: [CryptoModule],
  providers: [CryptoService],
})
```

아래 코드는 `CryptoService`를 활용하여 데이터를 암호화하고 복호화하는 코드다.
```ts
const encRes: Buffer = this.cryptoService.encrypt(
   JSON.stringify(data),
);
const decRes: Buffer = this.cryptoService.decrypt(encRes).toString();
```
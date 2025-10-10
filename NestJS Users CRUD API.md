🛠️ Tech Stack

NestJS — backend framework

TypeORM — ORM for PostgreSQL

PostgreSQL — database

Swagger — API documentation

Jest — testing framework




📦 Features

Create, read, update, delete users

Role- and group-based filtering (managed users)

Permission guard for access control

Global validation and error handling

Seeders , Databse set up 

Swagger-based API documentation


⚙️ Setup Instructions
🧩 1. Clone the repository
git clone <your-repo-link>
cd <your-project-folder>

⚙️ 2. Install dependencies
npm install

🧾 3. Create .env file
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASS=yourpassword
DB_NAME=demo
PORT=3000

🗄️ 4. Run the app
npm run start:dev


The server will start on:
👉 http://localhost:3000

📘 5. Access Swagger Docs
http://localhost:3000/api

🧪 6. Run Tests
npm run test


🧱 Project Folder Structure
```
src/
├── app.module.ts
├── main.ts
├── common/
│   ├── constants.ts
│   ├── decorators/
│   │   └── permissions.decorator.ts
│   └── guards/
│       └── permissions.guard.ts
├── users/
│   ├── dto/
│   │   ├── create-user.dto.ts
│   │   └── update-user.dto.ts
│   ├── entities/
│   │   └── user.entity.ts
│   ├── users.controller.ts
│   ├── users.module.ts
│   ├── users.service.ts
|   |__ users.service.specs.ts  
│   └── seed.ts
.env

```

🧰 Code Implementation

Below is the full project code organized by file for easy review.


📄 src/main.ts

```ts
import { ValidationPipe } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { DocumentBuilder, SwaggerModule } from '@nestjs/swagger';
import { ConfigService } from '@nestjs/config';
import { seedUsers } from './users/seed'; 
import { DataSource } from 'typeorm';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );

  const config = new DocumentBuilder()
    .setTitle('Users API')
    .setDescription('CRUD operations and permission-guarded endpoints for users')
    .setVersion('1.0')
    .addBearerAuth(
      { type: 'apiKey', name: 'Authorization', in: 'header' },
      'Authorization',
    )
    .build();

  const document = SwaggerModule.createDocument(app, config);
  SwaggerModule.setup('api', app, document);

  const configService = app.get(ConfigService);
  const port = configService.get<number>('PORT') || 3000;

  try {
    const dataSource = app.get(DataSource);
    await seedUsers(dataSource);
  } catch (err) {
    console.warn('⚠️ Skipping seed (may already exist):', err.message);
  }

  await app.listen(port);
  console.log(`🚀 Server running on http://localhost:${port}`);
  console.log(`📘 Swagger Docs available at http://localhost:${port}/api`);
}
bootstrap();

```

📄 src/app.module.ts

```ts

import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { TypeOrmModule } from '@nestjs/typeorm';
import { UsersModule } from './users/users.module';
import { User } from './users/entities/user.entitiy';

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),

    TypeOrmModule.forRootAsync({
      imports: [ConfigModule],
      inject: [ConfigService],
      useFactory: (configService: ConfigService) => ({
        type: 'postgres',
        host: configService.get<string>('DB_HOST'),
        port: configService.get<number>('DB_PORT'),
        username: configService.get<string>('DB_USER'),
        password: configService.get<string>('DB_PASS'),
        database: configService.get<string>('DB_NAME'),
        entities: [User],
       synchronize: true, // ⚠️ only for development
      }),
    }),

    UsersModule,
  ],
})
export class AppModule {}

```

📄 src/common/constants.ts
```ts
export const PREDEFINED_GROUPS = ['GROUP_1', 'GROUP_2'];
export const PREDEFINED_ROLES = ['ADMIN', 'PERSONAL', 'VIEWER'];
export const PREDEFINED_PERMISSIONS = ['CREATE', 'VIEW', 'EDIT', 'DELETE'];


export const MODIFIED_ROLES = [
{ name: 'Admin', code: 'ADMIN', permissions: ['CREATE', 'VIEW', 'EDIT', 'DELETE'] },
{ name: 'Personal', code: 'PERSONAL', permissions: [] },
{ name: 'Viewer', code: 'VIEWER', permissions: ['VIEW'] },
];


export const INITIAL_USERS = [
{ id: 1, name: 'John Doe', roles: ['ADMIN', 'PERSONAL'], groups: ['GROUP_1', 'GROUP_2'] },
{ id: 2, name: 'Grabriel Monroe', roles: ['PERSONAL'], groups: ['GROUP_1', 'GROUP_2'] },
{ id: 3, name: 'Alex Xavier', roles: ['PERSONAL'], groups: ['GROUP_2'] },
{ id: 4, name: 'Jarvis Khan', roles: ['ADMIN', 'PERSONAL'], groups: ['GROUP_2'] },
{ id: 5, name: 'Martines Polok', roles: ['ADMIN', 'PERSONAL'], groups: ['GROUP_1'] },
{ id: 6, name: 'Gabriela Wozniak', roles: ['VIEWER', 'PERSONAL'], groups: ['GROUP_1'] },
];
```

📄 src/common/guards/permissions.guards.ts
```ts
import {
  Injectable,
  CanActivate,
  ExecutionContext,
  UnauthorizedException,
  ForbiddenException,
} from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { PERMISSIONS_KEY } from '../decorators/permissions.decorator';
import { UsersService } from '../../users/users.service';
import { MODIFIED_ROLES } from '../constants';

@Injectable()
export class PermissionsGuard implements CanActivate {
  constructor(private reflector: Reflector, private usersService: UsersService) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const requiredPermissions = this.reflector.getAllAndOverride<string[]>(PERMISSIONS_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);

    // If no permission metadata is provided, allow the route
    if (!requiredPermissions || requiredPermissions.length === 0) return true;

    const req = context.switchToHttp().getRequest();
    const authHeader = req.headers['authorization'] || req.headers['Authorization'];
    if (!authHeader)
      throw new UnauthorizedException('Missing Authorization header (user id expected)');

    const userId = parseInt(authHeader as string, 10);
    if (Number.isNaN(userId))
      throw new UnauthorizedException('Invalid Authorization header (user id expected)');

    const user = await this.usersService.findById(userId);
    if (!user) throw new UnauthorizedException('User not found');

    const rolePerms = new Set<string>();
    for (const r of user.roles) {
      const role = MODIFIED_ROLES.find((m) => m.code === r);
      if (role?.permissions) role.permissions.forEach((p) => rolePerms.add(p));
    }

    const hasAll = requiredPermissions.every((rp) => rolePerms.has(rp));
    if (!hasAll) {
      throw new ForbiddenException(
        'ERROR: Not allowed to perform action due to insufficient permissions.',
      );
    }

    return true;
  }
}

```

📄 src/common/decorators/permissions.decorator.ts
```ts

import { SetMetadata } from '@nestjs/common';


export const PERMISSIONS_KEY = 'permissions';
export const Permissions = (...permissions: string[]) => SetMetadata(PERMISSIONS_KEY, permissions);
```

📄 src/users/dto/create-user.dto.ts
```ts
import { ApiProperty } from '@nestjs/swagger';
import { IsArray, ArrayNotEmpty, IsIn, IsNotEmpty, IsString, MaxLength } from 'class-validator';
import { PREDEFINED_ROLES, PREDEFINED_GROUPS } from '../../common/constants';

export class CreateUserDto {
  @ApiProperty({ example: 'John Doe', maxLength: 100 })
  @IsString()
  @IsNotEmpty()
  @MaxLength(100)
  name: string;

  @ApiProperty({ example: ['PERSONAL'], enum: PREDEFINED_ROLES })
  @IsArray()
  @ArrayNotEmpty()
  @IsIn(PREDEFINED_ROLES, { each: true })
  roles: string[];

  @ApiProperty({ example: ['GROUP_1'], enum: PREDEFINED_GROUPS })
  @IsArray()
  @ArrayNotEmpty()
  @IsIn(PREDEFINED_GROUPS, { each: true })
  groups: string[];
}

```

📄 src/users/dto/update-user.dto.ts
```ts
import { PartialType } from '@nestjs/mapped-types';
import { CreateUserDto } from './create-user.dto';
import { ApiPropertyOptional } from '@nestjs/swagger';

export class UpdateUserDto extends PartialType(CreateUserDto) {
  @ApiPropertyOptional({ example: 'Updated Name', description: 'Optional new name' })
  name?: string;
}

```

📄 src/users/entities/user.entity.ts
```ts

import { Entity, PrimaryGeneratedColumn, Column } from 'typeorm';
import { ApiProperty } from '@nestjs/swagger';

@Entity('users')
export class User {
  @ApiProperty()
  @PrimaryGeneratedColumn()
  id: number;

  @ApiProperty()
  @Column({ length: 100 })
  name: string;

  @ApiProperty({ example: ['ADMIN', 'PERSONAL'], type: [String] })
  @Column('text', { array: true })
  roles: string[];

  @ApiProperty({ example: ['GROUP_1', 'GROUP_2'], type: [String] })
  @Column('text', { array: true })
  groups: string[];
}

```

📄 src/users/seed.ts
```ts
import { DataSource } from 'typeorm';
import { INITIAL_USERS } from '../common/constants';
import { User } from './entities/user.entitiy';

export async function seedUsers(dataSource: DataSource) {
  const repo = dataSource.getRepository(User);
  const existing = await repo.count();
  if (existing === 0) {
    await repo.save(INITIAL_USERS);
    console.log('✅ Seeded initial users');
  }
}

```

📄 src/users/controller.ts
```ts
import {
  Controller,
  Post,
  Body,
  Get,
  Patch,
  Param,
  Delete,
  ParseIntPipe,
  UseGuards,
} from '@nestjs/common';
import { ApiTags, ApiOperation, ApiResponse, ApiBearerAuth } from '@nestjs/swagger';
import { UsersService } from './users.service';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';
import { Permissions } from '../common/decorators/permissions.decorator';
import { PermissionsGuard } from 'src/common/guards/permissions.guards';

@ApiTags('Users')
@ApiBearerAuth('Authorization')
@UseGuards(PermissionsGuard)
@Controller('users')
export class UsersController {
  constructor(private usersService: UsersService) {}

  @Post()
  @Permissions('CREATE')
  @ApiOperation({ summary: 'Create a new user' })
  @ApiResponse({ status: 201, description: 'User created successfully' })
  create(@Body() dto: CreateUserDto) {
    return this.usersService.create(dto);
  }

  @Get()
  @Permissions('VIEW')
  @ApiOperation({ summary: 'Get all users' })
  @ApiResponse({ status: 200, description: 'List of all users' })
  findAll() {
    return this.usersService.findAll();
  }

  @Get('managed/:id')
  @Permissions('VIEW')
  @ApiOperation({ summary: 'Get all users managed by the given user ID' })
  getManaged(@Param('id', ParseIntPipe) id: number) {
    return this.usersService.getManagedUsers(id);
  }

  @Patch(':id')
  @Permissions('EDIT')
  @ApiOperation({ summary: 'Update a user partially' })
  update(@Param('id', ParseIntPipe) id: number, @Body() dto: UpdateUserDto) {
    return this.usersService.update(id, dto);
  }

  @Delete(':id')
  @Permissions('DELETE')
  @ApiOperation({ summary: 'Delete a user by ID' })
  remove(@Param('id', ParseIntPipe) id: number) {
    return this.usersService.remove(id);
  }
}

```

📄 src/users/module.ts
```ts
// src/users/users.module.ts
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { UsersService } from './users.service';
import { UsersController } from './users.controller';
import { User } from './entities/user.entitiy';
import { PermissionsGuard } from 'src/common/guards/permissions.guards';

@Module({
  imports: [TypeOrmModule.forFeature([User])],
  controllers: [UsersController],
  providers: [UsersService, PermissionsGuard],
  exports: [UsersService],
})
export class UsersModule {}

```

📄 src/users/service.spec.ts
```ts
import { Test, TestingModule } from '@nestjs/testing';
import { UsersService } from './users.service';
import { getRepositoryToken } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { NotFoundException } from '@nestjs/common';
import { User } from './entities/user.entitiy';

describe('UsersService', () => {
  let service: UsersService;
  let repo: Repository<User>;

  const mockUsers = [
    { id: 1, name: 'John Doe', roles: ['ADMIN', 'PERSONAL'], groups: ['GROUP_1', 'GROUP_2'] },
    { id: 2, name: 'Gabriel Monroe', roles: ['PERSONAL'], groups: ['GROUP_1', 'GROUP_2'] },
    { id: 3, name: 'Alex Xavier', roles: ['PERSONAL'], groups: ['GROUP_2'] },
  ];

  const mockRepository = {
    find: jest.fn().mockResolvedValue(mockUsers),
    findOne: jest.fn().mockImplementation(({ where: { id } }) => {
      const user = mockUsers.find((u) => u.id === id);
      return Promise.resolve(user || null);
    }),
    save: jest.fn().mockImplementation((user) => Promise.resolve({ id: user.id ?? Date.now(), ...user })),
    create: jest.fn().mockImplementation((dto) => dto),
    remove: jest.fn().mockResolvedValue({}),
  };

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        UsersService,
        { provide: getRepositoryToken(User), useValue: mockRepository },
      ],
    }).compile();

    service = module.get<UsersService>(UsersService);
    repo = module.get<Repository<User>>(getRepositoryToken(User));
  });

  it('should be defined', () => {
    expect(service).toBeDefined();
  });

  describe('findAll', () => {
    it('should return all users', async () => {
      const result = await service.findAll();
      expect(repo.find).toHaveBeenCalled();
      expect(result).toEqual(mockUsers);
    });
  });

  describe('findById', () => {
    it('should return a user by id', async () => {
      const result = await service.findById(1);
      expect(repo.findOne).toHaveBeenCalledWith({ where: { id: 1 } });
      expect(result).toEqual(mockUsers[0]);
    });

    it('should throw NotFoundException if user not found', async () => {
      jest.spyOn(repo, 'findOne').mockResolvedValueOnce(null);
      await expect(service.findById(999)).rejects.toThrow(NotFoundException);
    });
  });

  describe('create', () => {
    it('should create and return a user', async () => {
      const dto = { name: 'Test User', roles: ['PERSONAL'], groups: ['GROUP_1'] };
      const result = await service.create(dto);
      expect(repo.create).toHaveBeenCalledWith(dto);
      expect(repo.save).toHaveBeenCalled();
      expect(result).toHaveProperty('id');
      expect(result.name).toBe('Test User');
    });
  });

  describe('update', () => {
    it('should update and return the user', async () => {
      const dto = { name: 'Updated Name' };
      const result = await service.update(1, dto);
      expect(repo.findOne).toHaveBeenCalledWith({ where: { id: 1 } });
      expect(repo.save).toHaveBeenCalled();
      expect(result.name).toBe('Updated Name');
    });

    it('should throw NotFoundException if user not found', async () => {
      jest.spyOn(repo, 'findOne').mockResolvedValueOnce(null);
      await expect(service.update(999, { name: 'Updated' })).rejects.toThrow(NotFoundException);
    });
  });

  describe('remove', () => {
    it('should delete a user successfully', async () => {
      jest.spyOn(repo, 'findOne').mockResolvedValueOnce(mockUsers[0]);
      const result = await service.remove(1);
      expect(repo.findOne).toHaveBeenCalledWith({ where: { id: 1 } });
      expect(repo.remove).toHaveBeenCalled();
      expect(result).toEqual(mockUsers[0]);
    });

    it('should throw NotFoundException if user not found', async () => {
      jest.spyOn(repo, 'findOne').mockResolvedValueOnce(null);
      await expect(service.remove(999)).rejects.toThrow(NotFoundException);
    });
  });

  describe('getManagedUsers', () => {
    it('should return users managed by an admin', async () => {
      jest.spyOn(repo, 'findOne').mockResolvedValueOnce(mockUsers[0]); // admin
      jest.spyOn(repo, 'find').mockResolvedValue(mockUsers);
      const result = await service.getManagedUsers(1);
      expect(repo.findOne).toHaveBeenCalledWith({ where: { id: 1 } });
      expect(Array.isArray(result)).toBe(true);
    });

    it('should return empty array for non-admin user', async () => {
      jest.spyOn(repo, 'findOne').mockResolvedValueOnce(mockUsers[1]); // personal only
      const result = await service.getManagedUsers(2);
      expect(result).toEqual([]);
    });
  });
});

```
📄 src/users/service.ts
```ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';
import { User } from './entities/user.entitiy';

@Injectable()
export class UsersService {
  constructor(
    @InjectRepository(User)
    private readonly userRepo: Repository<User>,
  ) {}

  async findAll(): Promise<User[]> {
    return this.userRepo.find();
  }

 
async findById(id: number): Promise<User> {
  const user = await this.userRepo.findOne({ where: { id } });
  if (!user) {
    throw new NotFoundException(`User with ID ${id} not found`);
  }
  return user;
}


  async create(dto: CreateUserDto): Promise<User> {
    const user = this.userRepo.create(dto);
    return this.userRepo.save(user);
  }

  async update(id: number, dto: UpdateUserDto): Promise<User> {
    const user = await this.userRepo.findOne({ where: { id } });
    if (!user) throw new NotFoundException(`User ${id} not found`);
    Object.assign(user, dto);
    return this.userRepo.save(user);
  }

  async remove(id: number): Promise<User> {
    const user = await this.userRepo.findOne({ where: { id } });
    if (!user) throw new NotFoundException(`User ${id} not found`);
    await this.userRepo.remove(user);
    return user;
  }

  async getManagedUsers(adminId: number): Promise<User[]> {
    const admin = await this.userRepo.findOne({ where: { id: adminId } });
    if (!admin || !admin.roles.includes('ADMIN')) return [];

    const allUsers = await this.userRepo.find();
    return allUsers.filter(
      (u) => u.id !== adminId && u.groups.some((g) => admin.groups.includes(g)),
    );
  }
}

```
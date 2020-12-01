# Applicative Hexagonal Architecture

![Hexagonal Architecture](https://github.com/wk-tw/prez-tech/blob/main/images/Hexagonal-Architecture.png)

# Hexagonal Naming Convention

![Interfaces-Classes](https://github.com/wk-tw/prez-tech/blob/main/images/Interfaces-Classes.png)

## With Impl suffix

UserResource <-- UserService (UserServiceImpl) <-- UserRepository (UserRepositoryImpl)

## With I prefix

UserResource <-- IUserService (UserService) <-- IUserRepository (UserRepository)


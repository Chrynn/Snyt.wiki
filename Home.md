## Coding process

1. create branch from master
2. create Pull request & connect it with Task
3. ask your supervisor for code review & approve
4. ask for next task

Migrations
- database changes are written into sql files
- while developing on local branch put the code into local SQL commander
- note in your Pull request what should be runned after deploy
- supervisor (or who is deploying) will put it into production SQL commander
- database changes needs code review aswell
- before deploy with uncerain database changes create database backup
- develop with production database

## Coding standard

#### nullable types

- `?` allowed
- `null` disallowed 

#### ternary operator
-  `... ? ... : ...` allowed
-  `... ?: ...` disallowed

#### null coalescing operator
- `??` allowed
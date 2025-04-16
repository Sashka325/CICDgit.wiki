# Установка ListOperationsLib

## Требования
- .NET Standard 2.0+ или .NET Core 3.1+/NET 5+

## Способ 1: Установка через NuGet 
dotnet add package ListOperationsLib

## Способ 2: 
Клонируйте репозиторий:
```bash
git clone https://github.com/yourusername/ListOperationsLib.git
```

## Добавьте ссылку на проект:
```bash
<ItemGroup>
  <ProjectReference Include="..\ListOperationsLib\ListOperationsLib.csproj" />
</ItemGroup>
```

## Подключение в коде
Добавьте using-директиву: 
```bash
using ListOperationsLib;
```

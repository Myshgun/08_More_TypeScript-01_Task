# TypeScript Project: Price Calculator

Проект с TypeScript функцией для расчета стоимости с учетом скидки и рассрочки.

## 📋 Описание проекта

Проект демонстрирует работу с TypeScript, включая:

- Типизацию функций и интерфейсов
- Модульную структуру проекта
- Настройку окружения для разработки
- Сборку и запуск TypeScript приложений

## 🚀 Функциональность

### Основная функция: `totalPrice`

```typescript
interface TotalPrice {
  price: number; // Исходная цена товара
  discount: number; // Процент скидки (0-100)
  isInstallment: boolean; // Флаг рассрочки
  months: number; // Количество месяцев рассрочки
}

const totalPrice = ({
  price,
  discount,
  isInstallment,
  months,
}: TotalPrice): number => {
  return (price * (1 - discount / 100)) / (isInstallment ? months : 1);
};
```

## 📁 Структура проекта

```
03_node_typescript/
├── src/
│   └── index.ts        # Точка входа приложения и расчет
├── build/              # Скомпилированные JavaScript файлы
├── package.json        # Зависимости и скрипты
├── tsconfig.json       # Конфигурация TypeScript
├── nodemon.json        # Конфигурация nodemon для разработки
└── README.md           # Документация
```

## 🛠️ Установка и запуск

### Предварительные требования

- Node.js (версия 14 или выше)
- npm или yarn

### Установка зависимостей

```bash
npm install
```

### Скрипты package.json

```json
{
  "scripts": {
    "dev": "npx nodemon",           # Запуск в режиме разработки
    "build": "rimraf ./build && npx tsc",  # Сборка проекта
    "start": "npm run build && node build/index.js"  # Сборка и запуск
  }
}
```

### Режим разработки

```bash
npm run dev
```

Автоматически перезапускает приложение при изменениях в исходном коде.

### Сборка проекта

```bash
npm run build
```

Компилирует TypeScript файлы в папку `build/`.

### Запуск собранного проекта

```bash
npm start
```

Собирает и запускает проект.

## 📝 Примеры использования

### Пример 1: Рассрочка на 12 месяцев

```typescript
const monthlyPayment = totalPrice({
  price: 100000,
  discount: 25,
  isInstallment: true,
  months: 12,
});
console.log(monthlyPayment); // 6250
```

### Пример 2: Покупка без рассрочки

```typescript
const fullPrice = totalPrice({
  price: 100000,
  discount: 25,
  isInstallment: false,
  months: 12,
});
console.log(fullPrice); // 75000
```

## 🔧 Конфигурация

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "./src",
    "outDir": "./build",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  }
}
```

### nodemon.json

```json
{
  "watch": ["src"],
  "ext": ".ts,.js",
  "ignore": [],
  "exec": "node --loader ts-node/esm ./src/index.ts"
}
```

## 🧪 Тестирование

Для запуска примера:

```bash
npm start
```

Вывод в консоли:

```
6250
```

## 📊 Логика расчета

Формула расчета:

```
1. Цена со скидкой = price × (1 - discount ÷ 100)
2. Если рассрочка: Итог = Цена со скидкой ÷ months
3. Если без рассрочки: Итог = Цена со скидкой
```

Пример для 100000 рублей со скидкой 25% на 12 месяцев:

```
100000 × (1 - 25/100) ÷ 12 = 100000 × 0.75 ÷ 12 = 6250
```

## 🤝 Вклад в проект

1. Форкните репозиторий
2. Создайте ветку для новой функциональности
3. Внесите изменения
4. Создайте Pull Request

## 📄 Лицензия

MIT License

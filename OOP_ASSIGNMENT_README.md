# OOP with JavaScript - Assignment Solutions

Complete implementation of 9 Object-Oriented Programming questions demonstrating core OOP concepts in JavaScript ES6+.

## 📋 Assignment Overview

This assignment covers:
- **Classes and Objects**
- **Inheritance and Polymorphism**
- **Encapsulation (Private Fields)**
- **Abstraction**
- **Prototype Methods**
- **Array Methods (map, filter, reduce)**
- **Error Handling**

---

## 📁 Files Structure

```
BridgeLabz-Training-3Y-Frontend-Dev/
├── Q1_student_result.js           # Classes + reduce() for averages
├── Q2_food_ordering.js             # map() + reduce() + error handling
├── Q3_product_discount.js          # Constructor functions + prototypes
├── Q4_employee_inheritance.js      # Inheritance + polymorphism
├── Q5_ride_sharing.js              # Multi-class system + validation
├── Q6_ecommerce_inventory.js       # Array methods + data operations
├── Q7_banking_app.js               # Private fields + encapsulation
├── Q8_movie_ticket.js              # Prototype chain demonstration
├── Q9_fitness_analytics.js         # Complete analytics with arrays
└── README.md                       # This file
```

---

## 🎯 Question-wise Breakdown

### Q1 - Student Result Processing
**Concepts**: Classes, reduce(), grade calculation

**Features**:
- `Student` class with name and marks array
- `calculateAverage()` using reduce()
- Grade assignment (A/B/C/F)
- Tested with 3 students

**Run**: `node Q1_student_result.js`

---

### Q2 - Online Food Ordering
**Concepts**: map(), reduce(), try-catch error handling

**Features**:
- Menu items database
- `calculateBill()` function using map() to get prices
- reduce() to calculate total
- Error handling for invalid items
- Multiple test cases (valid/invalid orders)

**Run**: `node Q2_food_ordering.js`

---

### Q3 - Product Discount System
**Concepts**: Constructor functions, prototype methods, abstraction

**Features**:
- `Product` constructor function
- `applyDiscount()` prototype method
- 3 products with different discounts
- Abstraction demonstration
- Prototype chain verification

**Run**: `node Q3_product_discount.js`

---

### Q4 - Employee Inheritance
**Concepts**: Inheritance, polymorphism, method overriding

**Features**:
- `Employee` base class
- `Manager` class extends Employee
- Overridden `work()` method (polymorphism)
- Runtime polymorphism demonstration
- instanceof verification

**Run**: `node Q4_employee_inheritance.js`

---

### Q5 - Ride-Sharing Application
**Concepts**: Class hierarchy, composition, error handling

**Features**:
- `User` base class (name, rating)
- `Driver` extends User (vehicle details)
- `Trip` class with calculateFare()
- Distance validation with errors
- Multiple trip scenarios

**Run**: `node Q5_ride_sharing.js`

---

### Q6 - E-Commerce Inventory System
**Concepts**: Array methods (filter, sort, reduce), data grouping

**Features**:
- `getLowStockProducts()` using filter()
- `sortProductsByPrice()` using sort()
- `calculateTotalInventoryValue()` using reduce()
- `groupByCategory()` using reduce() + object grouping
- Advanced analytics

**Run**: `node Q6_ecommerce_inventory.js`

---

### Q7 - Banking Application
**Concepts**: Private fields (#), encapsulation, data protection

**Features**:
- `BankAccount` class with private `#balance`
- `deposit()` and `withdraw()` methods
- Error handling for insufficient balance
- Transaction history
- Encapsulation demonstration

**Run**: `node Q7_banking_app.js`

---

### Q8 - Movie Ticket Booking System
**Concepts**: Prototype chain, inheritance, prototype methods

**Features**:
- `MovieTicket` base class
- `OnlineTicket` extends MovieTicket
- `printTicket()` added to prototype
- `getTotalAmount()` for convenience fee
- Prototype chain demonstration

**Run**: `node Q8_movie_ticket.js`

---

### Q9 - Fitness App Analytics
**Concepts**: filter(), reduce(), map(), error handling

**Features**:
- `FitnessAnalytics` class
- `getActiveUsers()` using filter() (steps > 7000)
- `getAverageCalories()` using reduce()
- `getUserSummary()` using map()
- Empty dataset error handling
- Comprehensive analytics report

**Run**: `node Q9_fitness_analytics.js`

---

## 🎓 Key OOP Concepts Covered

### 1. **Classes & Objects**
```javascript
class Student {
  constructor(name, marks) {
    this.name = name;
    this.marks = marks;
  }
}
```

### 2. **Inheritance**
```javascript
class Manager extends Employee {
  constructor(name, department, teamSize) {
    super(name, department);
    this.teamSize = teamSize;
  }
}
```

### 3. **Polymorphism**
```javascript
// Same method name, different behavior
employee.work() // → "John is working..."
manager.work()  // → "Jane is managing the team..."
```

### 4. **Encapsulation (Private Fields)**
```javascript
class BankAccount {
  #balance; // Private field
  
  getBalance() {
    return this.#balance; // Controlled access
  }
}
```

### 5. **Abstraction**
```javascript
// Complex logic hidden in simple method
product.applyDiscount(20); // User doesn't see calculation
```

### 6. **Prototype Methods**
```javascript
Product.prototype.applyDiscount = function(percent) {
  // Shared across all instances
};
```

---

## 🔧 Array Methods Used

### filter()
```javascript
// Get items matching condition
products.filter(p => p.stock <= 5)
```

### map()
```javascript
// Transform each element
users.map(u => `User ${u.name}: ${u.steps} steps`)
```

### reduce()
```javascript
// Reduce to single value
marks.reduce((sum, mark) => sum + mark, 0)
```

### sort()
```javascript
// Sort by price
products.sort((a, b) => a.price - b.price)
```

---

## 🧪 Testing Instructions

### Run All Files
```bash
# PowerShell
Get-ChildItem Q*.js | ForEach-Object { Write-Host "`n=== $($_.Name) ==="; node $_.FullName }

# Bash
for file in Q*.js; do echo -e "\n=== $file ==="; node "$file"; done
```

### Run Individual Files
```bash
node Q1_student_result.js
node Q2_food_ordering.js
node Q3_product_discount.js
# ... and so on
```

---

## 📊 Output Examples

### Q1 - Student Results
```
==================================================
Student Name: Rahul Sharma
Marks: [95, 92, 88, 96, 90]
Average Marks: 92.20
Grade: A
Status: ✅ PASS
==================================================
```

### Q7 - Banking
```
💳 ACCOUNT INFORMATION
Account Holder: Amit Kumar
Account Number: ACC123456789
Current Balance: ₹5,000
```

### Q9 - Fitness Analytics
```
🏃 Active Users (Steps > 7000): 2/3
User A: 8,000 steps | 300 calories | 💪 Good
User B: 12,000 steps | 500 calories | 🔥 Excellent
```

---

## 🎯 Learning Outcomes

After completing this assignment, you will understand:

✅ **Class Creation**: How to create classes with properties and methods  
✅ **Inheritance**: Extending classes and inheriting properties  
✅ **Polymorphism**: Same method, different behavior  
✅ **Encapsulation**: Private fields and controlled access  
✅ **Abstraction**: Hiding complexity behind simple interfaces  
✅ **Prototypes**: Prototype chain and shared methods  
✅ **Array Methods**: Practical use of map, filter, reduce  
✅ **Error Handling**: try-catch blocks and custom errors  
✅ **Data Validation**: Input validation and error messages  

---

## 💡 Best Practices Demonstrated

1. **Descriptive Naming**: Clear variable and method names
2. **Comments**: Comprehensive explanations of logic
3. **Error Handling**: Robust try-catch blocks
4. **Validation**: Input validation before processing
5. **Code Organization**: Logical separation of concerns
6. **DRY Principle**: Don't Repeat Yourself
7. **Single Responsibility**: Each method has one purpose
8. **Encapsulation**: Private fields for sensitive data

---

## 🔍 Common Patterns

### Constructor Pattern
```javascript
function Product(name, price) {
  this.name = name;
  this.price = price;
}
```

### Class Pattern
```javascript
class Employee {
  constructor(name, dept) {
    this.name = name;
    this.dept = dept;
  }
}
```

### Inheritance Pattern
```javascript
class Manager extends Employee {
  constructor(name, dept, team) {
    super(name, dept);
    this.team = team;
  }
}
```

---

## 🚀 Advanced Features

### Private Fields (Q7)
```javascript
class BankAccount {
  #balance; // Truly private
}
```

### Prototype Chain (Q8)
```javascript
MovieTicket.prototype.printTicket = function() {
  // Available to all instances and child classes
};
```

### Object Grouping (Q6)
```javascript
// Group array by property
products.reduce((grouped, product) => {
  grouped[product.category] = grouped[product.category] || [];
  grouped[product.category].push(product);
  return grouped;
}, {});
```

---

## 📚 Resources

- [MDN - Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
- [MDN - Inheritance](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain)
- [MDN - Array Methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [MDN - Private Fields](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/Private_class_fields)

---

## ✅ Completion Checklist

- [x] Q1: Student Result Processing (Classes + reduce)
- [x] Q2: Online Food Ordering (map + reduce + errors)
- [x] Q3: Product Discount System (Prototypes)
- [x] Q4: Employee Inheritance (Polymorphism)
- [x] Q5: Ride-Sharing Application (Multi-class)
- [x] Q6: E-Commerce Inventory (Array methods)
- [x] Q7: Banking Application (Private fields)
- [x] Q8: Movie Ticket Booking (Prototype chain)
- [x] Q9: Fitness Analytics (Complete system)

---

**Course**: BridgeLabz Training - 3Y Frontend Development  
**Topic**: Object-Oriented Programming with JavaScript  
**Date**: November 2025  
**Branch**: OOPS-with-JS

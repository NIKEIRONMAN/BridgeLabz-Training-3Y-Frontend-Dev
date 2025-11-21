# Assignment 6: Async Programming with JavaScript

This repository contains solutions for 10 comprehensive asynchronous programming questions using JavaScript ES6+ features.

## 📋 Table of Contents

- [Overview](#overview)
- [File Structure](#file-structure)
- [How to Run](#how-to-run)
- [Question Summaries](#question-summaries)
- [Key Concepts Covered](#key-concepts-covered)
- [Testing Notes](#testing-notes)

## 🎯 Overview

This assignment demonstrates mastery of asynchronous JavaScript programming, including:
- Promises and Promise chaining
- Async/await syntax
- Event Loop mechanics (microtasks vs macrotasks)
- Error handling in async code
- Promise combinators (Promise.all, Promise.race, Promise.allSettled)
- Callback hell vs modern async patterns
- Retry mechanisms
- Real-world API integration

## 📁 File Structure

```
BridgeLabz-Training-3Y-Frontend-Dev/
├── Q1_async_coffee_maker.js          # Promise chaining with .then()
├── Q2_task_scheduler.js               # Microtask vs Macrotask demonstration
├── Q3_bug_tracker.js                  # Callback to Promise migration
├── Q4_devops_delay.js                 # Promise.all() and Promise.race()
├── Q5_callback_hell.js                # Callback hell vs async/await
├── Q6_ecommerce_dashboard.js          # Fetch API integration
├── Q7_lazy_loader.js                  # Promise.allSettled() usage
├── Q8_order_processing.js             # Retry mechanism implementation
├── Q9_event_loop_debugging.js         # Event loop execution order
├── Q10_delivery_pipeline.js           # Complete async pipeline
└── README.md                          # This file
```

## 🚀 How to Run

### Prerequisites
- Node.js (v18 or higher recommended for native fetch support)
- For Q6 on older Node versions: `npm install node-fetch`

### Running Individual Files

```bash
# Navigate to the project directory
cd BridgeLabz-Training-3Y-Frontend-Dev

# Run any question file
node Q1_async_coffee_maker.js
node Q2_task_scheduler.js
node Q3_bug_tracker.js
# ... and so on
```

### Running in Browser Console

For Q6 (E-commerce Dashboard), you can also run it in the browser:
1. Create an HTML file:
```html
<!DOCTYPE html>
<html>
<head><title>Product Fetcher</title></head>
<body>
  <script src="Q6_ecommerce_dashboard.js"></script>
</body>
</html>
```
2. Open in browser and check the console

## 📝 Question Summaries

### Q1 - Async Coffee Maker ☕
**Concepts**: Promise chaining, .then(), .catch(), random failures

Simulates a 3-step coffee-making process using Promise chaining.
- Boiling water → Brewing coffee → Pouring into cup
- Random failure simulation (10% chance per step)
- Demonstrates clean Promise chain syntax

### Q2 - Task Scheduler 🔄
**Concepts**: Event loop, microtasks, macrotasks, execution order

Demonstrates why Promises execute before setTimeout callbacks.
- Comprehensive explanation of the event loop
- Visual breakdown of execution order
- Critical for understanding async behavior

### Q3 - Bug Tracker 🐛
**Concepts**: Callback to Promise migration, console.table()

Shows the modernization from callback-based to Promise-based code.
- Legacy callback function → Modern Promise function
- Benefits comparison
- Random failure handling

### Q4 - DevOps Delay 🚀
**Concepts**: Promise.all(), Promise.race(), concurrent operations

Tracks deployment to two servers with different response times.
- Promise.race() for fastest responder
- Promise.all() for complete deployment
- Random failure scenarios

### Q5 - Callback Hell Refactoring 🔨
**Concepts**: Callback hell, async/await, code readability

Side-by-side comparison of callback hell vs async/await.
- 5-stage build pipeline
- Shows pyramid of doom problem
- Clean async/await solution
- Extensive readability comparison

### Q6 - E-Commerce Dashboard 🛒
**Concepts**: Fetch API, async/await, try/catch, DOM manipulation

Fetches and displays products from Fake Store API.
- Both async/await and .then() implementations
- Console logging of products
- Bonus: Dynamic HTML card creation
- Robust error handling

### Q7 - Lazy Loader ⚡
**Concepts**: Promise.allSettled(), partial success handling

Loads multiple dashboard sections independently.
- Profile, Posts, Messages loading
- Handles individual failures gracefully
- Time tracking for performance analysis
- Detailed result reporting

### Q8 - Order Processing 🔄
**Concepts**: Retry logic, exponential backoff, loop + await

Implements a robust retry mechanism for unreliable API.
- 3 retry attempts with exponential backoff
- Clear attempt logging
- Graceful failure handling
- Best practices documentation

### Q9 - Event Loop Debugging 🔍
**Concepts**: Event loop visualization, execution prediction

Predict-and-verify exercise for understanding async execution.
- Detailed step-by-step breakdown
- Visual queue representation
- Comprehensive explanation
- Perfect for learning event loop mechanics

### Q10 - Delivery Pipeline 🍕
**Concepts**: Complete async pipeline, detailed event loop flow

Full food delivery simulation with 5 async stages.
- takeOrder → prepare → pack → dispatch → deliver
- Random delays (1-2s per step)
- Random failure scenarios (20% chance)
- Extensive event loop commentary
- Production-ready error handling

## 🧠 Key Concepts Covered

### 1. **Promises**
- Creating Promises
- Promise chaining (.then())
- Error handling (.catch())
- Promise combinators

### 2. **Async/Await**
- Async function syntax
- Await keyword usage
- Try/catch error handling
- Sequential vs parallel execution

### 3. **Event Loop**
- Call stack mechanics
- Microtask queue (Promises)
- Macrotask queue (setTimeout)
- Priority and execution order

### 4. **Error Handling**
- .catch() for Promises
- try/catch for async/await
- Error propagation
- Graceful degradation

### 5. **Promise Combinators**
- `Promise.all()` - All must succeed
- `Promise.race()` - First to finish
- `Promise.allSettled()` - All settle (success or failure)

### 6. **Real-World Patterns**
- Retry mechanisms
- Exponential backoff
- API integration
- Callback migration

## 🧪 Testing Notes

### Expected Behaviors

1. **Random Failures**: Many files include random failure simulation. Run multiple times to see different outcomes.

2. **Timing Variations**: Files with random delays will have different execution times each run.

3. **Q6 API Dependency**: Requires internet connection to fetch from Fake Store API.

### Testing Tips

```bash
# Run a file multiple times to see different random outcomes
for i in {1..5}; do echo "Run $i:"; node Q1_async_coffee_maker.js; echo ""; done

# Test all files sequentially
for file in Q*.js; do echo "Testing $file"; node "$file"; echo "---"; done
```

### Common Issues

**Q6 - Fetch not found (Node.js < 18)**
```bash
npm install node-fetch
# Add to Q6: const fetch = require('node-fetch');
```

**Async output interleaving in Q5**
- This is expected! Callback and async versions run concurrently
- The async version is delayed with setTimeout to show both clearly

## 📚 Learning Path

Recommended order for learning:

1. **Start with Q9** - Understand the event loop foundation
2. **Q2** - Reinforce microtask vs macrotask concepts
3. **Q1** - Learn Promise chaining
4. **Q3** - Understand callback to Promise migration
5. **Q5** - See why async/await is superior
6. **Q4, Q7** - Master Promise combinators
7. **Q6** - Real-world API integration
8. **Q8** - Advanced error handling patterns
9. **Q10** - Complete production-ready pipeline

## 🎓 Key Takeaways

1. **Promises vs Callbacks**: Promises provide better error handling and avoid callback hell
2. **Async/Await**: Makes async code look synchronous and easier to read
3. **Event Loop**: Understanding microtasks vs macrotasks is crucial for debugging
4. **Error Handling**: Always use try/catch with async/await and .catch() with Promises
5. **Promise Combinators**: Choose the right tool (all, race, allSettled) for the job
6. **Retry Logic**: Essential for production applications dealing with unreliable services

## 📖 Additional Resources

- [MDN Web Docs - Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [MDN Web Docs - Async/Await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
- [JavaScript.info - Event Loop](https://javascript.info/event-loop)
- [Fake Store API](https://fakestoreapi.com/)

## ✅ Assignment Completion Checklist

- [x] Q1: Coffee maker with Promise chaining
- [x] Q2: Event loop microtask vs macrotask
- [x] Q3: Callback to Promise migration
- [x] Q4: Promise.all() and Promise.race()
- [x] Q5: Callback hell vs async/await
- [x] Q6: Fetch API integration
- [x] Q7: Promise.allSettled() implementation
- [x] Q8: Retry mechanism with exponential backoff
- [x] Q9: Event loop execution prediction
- [x] Q10: Complete async delivery pipeline

---

**Author**: BridgeLabz Training - 3Y Frontend Development  
**Topic**: Async Programming with JavaScript (ES6+)  
**Date**: November 2025

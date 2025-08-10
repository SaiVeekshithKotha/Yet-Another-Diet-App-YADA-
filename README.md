# YADA: Yet Another Diet Assistant

## Overview

YADA (Yet Another Diet Assistant) is a comprehensive C++ diet and nutrition management application that helps users track their food consumption, manage diet profiles, and calculate nutritional information. The application provides an intuitive command-line interface for managing both basic and composite foods, logging daily consumption, and monitoring dietary goals.

## Features

### 🥗 Food Management

- **Basic Foods**: Manage individual food items with complete nutritional profiles
- **Composite Foods**: Create recipes and meals from combinations of basic foods
- **Smart Search**: Find foods by keywords with flexible matching
- **Auto-generated IDs**: Automatic ID assignment for new food entries

### 📊 Nutrition Tracking

- **Daily Logging**: Track food consumption with date, food ID, and servings
- **Calorie Calculation**: Automatic calorie computation for all food types
- **Nutritional Breakdown**: Complete macronutrient analysis (protein, carbs, fats, fiber)
- **Vitamins & Minerals**: Track micronutrient content

### 👤 Diet Profile Management

- **Personal Metrics**: Height, weight, age, gender tracking
- **BMR Calculation**: Support for both Mifflin-St Jeor and Harris-Benedict equations
- **Activity Levels**: Customizable activity multipliers (1.2 - 2.0)
- **Target Calories**: Automatic daily calorie requirement calculation
- **Macro Recommendations**: Balanced macronutrient distribution (40% carbs, 30% protein, 30% fat)

### 🔒 Data Integrity

- **File Validation**: Comprehensive format validation for data files
- **Error Handling**: Robust exception handling with meaningful error messages
- **Data Persistence**: Automatic saving of all changes to structured text files
- **Input Validation**: Range checking and format validation for all user inputs

## 🚀 Quick Start

### Prerequisites

- C++17 compatible compiler (GCC, Clang, or MSVC)
- CMake 3.10 or higher
- Make (optional, for convenience)

### Building the Application

```bash
# Clone the repository
git clone <repository-url>
cd dass-a3-food-manager

# Create build directory
mkdir build && cd build

# Generate build files
cmake ..

# Compile the application
make

# Run the application
./diet_manager
```

### Alternative Build (using CMake directly)

```bash
cmake --build build --target diet_manager
```

## 📋 Usage Guide

### Starting the Application

Run the executable from the project root directory (not the build directory):

```bash
./build/diet_manager
```

### Main Menu Options

1. **View Basic Foods** - Display all individual food items
2. **View Composite Foods** - Show all recipes and composite meals
3. **Add Basic Food** - Create new individual food entries
4. **Add Composite Food** - Build recipes from existing foods
5. **Log Food Consumption** - Record daily food intake
6. **View Daily Log** - Review consumption history
7. **View Diet Profile** - Display personal profile and targets
8. **Search Foods** - Find foods by keyword
9. **Exit** - Save changes and quit

### Adding Basic Foods

When adding basic foods, provide:

- **Name**: Descriptive food name
- **Keywords**: Comma-separated search terms
- **Nutritional Values**: Calories, protein, carbs, fat, saturated fat, fiber (all per serving)
- **Micronutrients**: Vitamins and minerals (comma-separated)

### Creating Composite Foods

1. Enter name and keywords for the composite food
2. Add components by specifying:
   - Food ID (from existing basic or composite foods)
   - Number of servings
3. Type 'done' when finished adding components

### Logging Food Consumption

1. Enter date in YYYY-MM-DD format
2. Provide food ID (basic or composite)
3. Specify number of servings consumed

## 📁 File Structure

```
dass-a3-food-manager/
├── CMakeLists.txt          # Build configuration
├── README.md              # This file
├── .gitignore            # Git ignore rules
├── build/                # Compiled binaries (generated)
├── data/                 # Data files
│   ├── basic_foods.txt   # Individual food database
│   ├── composite_foods.txt # Recipe database
│   └── daily_log.txt     # Consumption log
└── src/                  # Source code
    ├── main.cpp          # Application entry point
    ├── CLI/              # Command-line interface
    │   ├── CLIManager.h
    │   └── CLIManager.cpp
    ├── Database/         # Data management
    │   ├── FoodDatabase.h
    │   ├── FoodDatabase.cpp
    │   ├── DailyLog.h
    │   └── DailyLog.cpp
    ├── Food/             # Food class hierarchy
    │   ├── Food.h
    │   ├── Food.cpp
    │   ├── BasicFood.h
    │   ├── BasicFood.cpp
    │   ├── CompositeFood.h
    │   └── CompositeFood.cpp
    └── User/             # User profile management
        ├── DietProfile.h
        └── DietProfile.cpp
```

## 🏗️ Architecture & Design Patterns

### Object-Oriented Design Principles

#### 1. Inheritance Hierarchy

**Design Choice**: Classical inheritance with polymorphism

```cpp
namespace diet {
    class Food {                    // Abstract base class
    public:
        virtual double getCalories() const = 0;  // Pure virtual
        virtual void display() const = 0;
    };

    class BasicFood : public Food { /* Individual foods */ };
    class CompositeFood : public Food { /* Recipes */ };
}
```

**Why**: Enables polymorphic behavior where basic and composite foods can be treated uniformly while maintaining their specific behaviors.

#### 2. Command Pattern

**Design Choice**: Command pattern for menu operations

```cpp
class Command {
public:
    virtual void execute() = 0;
    virtual std::string getDescription() const = 0;
};

class ViewBasicFoodsCommand : public Command {
    void execute() override { cli.handleViewBasicFoods(); }
};
```

**Why**: Decouples menu interface from business logic, making it easy to add new features and maintain clean separation of concerns.

#### 3. RAII (Resource Acquisition Is Initialization) and Smart Pointers

**Design Choice**: Extensive use of `std::shared_ptr` and automatic resource management

```cpp
std::vector<std::shared_ptr<Food>> basicFoods;
auto food = std::make_shared<BasicFood>(id, name, keywords, ...);
```

**Why**: Prevents memory leaks, enables safe sharing of food objects between different containers (basic foods, composite food components).

### Design Patterns Implementation

#### 1. **Namespace Organization**

**Purpose**: All classes are wrapped in the `diet` namespace to:

- Prevent naming conflicts with standard library or other libraries
- Create clear project identity and logical grouping
- Enable future modularization and library usage

#### 2. **Exception Hierarchy**

**Design Choice**: Custom exception classes for different modules

```cpp
class FoodDatabase::DatabaseException : public std::runtime_error { };
class DietProfile::ProfileException : public std::runtime_error { };
class DailyLog::LogException : public std::runtime_error { };
```

**Why**: Provides specific error types for different failure scenarios, enabling targeted error handling and debugging.

#### 3. **Composition over Inheritance**

**Design Choice**: CompositeFood contains components rather than inheriting from them

```cpp
class CompositeFood : public Food {
private:
    std::vector<std::pair<std::shared_ptr<Food>, double>> components;
};
```

**Why**: Flexible composition allows recipes to contain any combination of basic or composite foods with varying serving sizes.

#### 4. **Template Usage and STL Integration**

**Design Choice**: Heavy use of STL containers and algorithms

```cpp
std::vector<std::shared_ptr<Food>> findFoodsByKeyword(const std::string& keyword) const;
std::unique_ptr<Command> commands;
```

**Why**: Leverages proven, optimized STL implementations while maintaining type safety and modern C++ best practices.

### Architectural Decisions

#### 1. **Layered Architecture**

```
┌─────────────────────────────────────┐
│           Presentation Layer        │ ← CLI Interface
├─────────────────────────────────────┤
│           Business Logic Layer      │ ← Food Management, Calculations
├─────────────────────────────────────┤
│           Data Access Layer         │ ← File I/O, Database Operations
└─────────────────────────────────────┘
```

#### 2. **Data Validation Strategy**

- **Input Validation**: At UI layer (CLIManager)
- **Business Rule Validation**: In domain objects (DietProfile, LogEntry)
- **Data Format Validation**: In data access layer (FoodDatabase)

#### 3. **File Format Design**

**Choice**: Semi-colon delimited text files with headers

```
# Format: id;name;keywords;calories;protein;carbs;fat;saturatedFat;fiber;vitamins;minerals
b_1;Apple;fruit,apple,red;95;0.3;25;0.2;0.03;4.4;A,C;potassium
```

**Why**: Human-readable, easily editable, cross-platform compatible, simple parsing logic.

## 🔧 Advanced Features

### Polymorphic Food System

The application treats all foods polymorphically, allowing seamless operations regardless of food type:

```cpp
std::shared_ptr<Food> food = db.findFoodById("c_1"); // Could be basic or composite
double calories = food->getCalories(); // Polymorphic call
food->display(); // Type-specific display
```

### Smart ID Generation

Automatic ID generation with conflict detection:

- Basic foods: `b_1`, `b_2`, `b_3`...
- Composite foods: `c_1`, `c_2`, `c_3`...

### Comprehensive Error Handling

- File access validation
- Data format verification
- Numerical range checking
- Business rule enforcement
- Graceful error recovery

### Memory Safety

- No raw pointers in application code
- RAII for all resources
- Exception-safe operations
- Automatic cleanup on program exit

## 🛠️ Developer Guide

### Code Organization Principles

1. **Single Responsibility**: Each class has a clearly defined purpose
2. **Open/Closed**: Easy to extend with new food types or commands
3. **Dependency Inversion**: High-level modules don't depend on low-level modules
4. **Interface Segregation**: Clients depend only on methods they use

### Adding New Features

#### Adding a New Food Type

1. Inherit from `Food` class
2. Implement pure virtual methods
3. Add factory method in `FoodDatabase`
4. Update file format parsers

#### Adding New Menu Commands

1. Create command class inheriting from `Command`
2. Implement `execute()` and `getDescription()`
3. Add to `CLIManager::initializeMenu()`

### Testing and Validation

The application includes multiple validation layers:

- **Compile-time**: Strong typing, const-correctness
- **Runtime**: Exception handling, input validation
- **Data integrity**: File format validation, business rules

## 📊 Data Format Specifications

### Basic Foods File (basic_foods.txt)

```
# Format: id;name;keywords;calories;protein;carbs;fat;saturatedFat;fiber;vitamins;minerals
b_1;Apple;fruit,apple,red;95;0.3;25;0.2;0.03;4.4;A,C;potassium
```

### Composite Foods File (composite_foods.txt)

```
# Format: id;name;keywords;components
# Components format: foodId:servings,foodId:servings,...
c_1;PBJ Sandwich;sandwich,peanut,jelly;b_3:1,b_5:1
```

### Daily Log File (daily_log.txt)

```
# Format: date;foodId;servings
2025-03-28;b_1;1
2025-03-28;c_1;1
```

## 🔬 Technical Specifications

### C++ Features Used

- **C++17 Standard**: Modern language features
- **RAII (Resource Acquisition Is Initialization)**: Automatic resource management
- **Smart Pointers**: Memory safety
- **STL Containers**: `vector`, `string`, `pair`
- **Exception Handling**: Structured error management
- **Polymorphism**: Virtual functions and inheritance
- **Templates**: STL integration
- **Namespaces**: Code organization

### Performance Characteristics

- **Memory**: Efficient shared pointer usage
- **I/O**: Buffered file operations
- **Search**: Linear search (suitable for typical dataset sizes)
- **Scalability**: Designed for personal use (hundreds of foods)

## 🤝 Contributing

**Contributors:**

- [Sai Veekshith Kotha](https://github.com/saiveekshithkotha)
- [Ananth Yegavakota](https://github.com/ananthy123)

### Code Style Guidelines

- Follow existing naming conventions
- Use const-correctness throughout
- Prefer RAII over manual resource management
- Include comprehensive error handling
- Document complex algorithms

### Adding Features

1. Design interfaces first
2. Implement with exception safety
3. Add appropriate validation
4. Update documentation
5. Test edge cases

## 📝 License

This project is part of an academic assignment and is intended for educational purposes.

## 🎯 Future Enhancements

Potential improvements for the application:

1. **Database Backend**: Replace text files with SQLite
2. **Web Interface**: Add REST API and web frontend
3. **Nutritional Analysis**: Advanced dietary recommendations
4. **Import/Export**: Support for standard nutrition databases
5. **Meal Planning**: Weekly meal planning features
6. **Mobile App**: Companion mobile application
7. **Social Features**: Sharing recipes and meal plans

---

**YADA** - Making diet tracking simple, robust, and extensible through thoughtful C++ design.

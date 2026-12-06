# 🛒 Shopping Budget Optimizer – Algorithm Explorer

## 1. Project Title

**Shopping Budget Optimizer Using Four Algorithmic Approaches**

## 2. Project Description

Shopping Budget Optimizer is a web-based application designed to help users select the best combination of products within a fixed shopping budget.

The application uses four different algorithmic approaches to solve the 0/1 Knapsack Problem:

1. Brute Force
2. Greedy Algorithm
3. Dynamic Programming
4. Backtracking

Users can enter their shopping budget, add products with their prices and values, and compare the results produced by different algorithms.

The main purpose of this project is to demonstrate how different algorithmic techniques solve a real-world optimization problem.

## 3. Problem Statement

When people go shopping with a limited budget, they often find it difficult to decide which products they should purchase to get the maximum value without exceeding their budget.

Selecting products manually may not always produce the best combination.

This project solves this problem by applying different algorithmic techniques to identify suitable product combinations within the given budget.

## 4. Objectives

- To develop a user-friendly shopping budget optimization website.
- To implement four different algorithmic approaches.
- To maximize the total product value within a fixed budget.
- To compare the performance of different algorithms.
- To display step-by-step explanations of algorithm execution.
- To understand time and space complexity through practical implementation.

## 5. Features

- Enter a shopping budget.
- Add products with product names, prices and values.
- Remove products from the product list.
- Validate user inputs.
- Display error messages for invalid inputs.
- Solve the shopping optimization problem using four algorithms.
- Display selected products and total spending.
- Show algorithm explanations.
- Display time and space complexity.
- Compare all four algorithms.

## 6. Algorithms Used

### 6.1 Brute Force Algorithm

The Brute Force approach checks all possible combinations of products to find the combination that provides the maximum value without exceeding the budget.

**Time Complexity:** O(2ⁿ)

**Space Complexity:** O(n)

### 6.2 Greedy Algorithm

The Greedy approach calculates the value-to-price ratio of each product and selects products based on the highest ratio first, while staying within the budget.

**Time Complexity:** O(n log n)

**Space Complexity:** O(n)

Note: Greedy is a fast approach, but it does not always guarantee the optimal solution for the 0/1 Knapsack Problem.

### 6.3 Dynamic Programming

Dynamic Programming solves the problem by dividing it into smaller subproblems and storing previously calculated results to avoid repeated calculations.

It finds the optimal product combination for the given budget.

**Time Complexity:** O(n × B)

**Space Complexity:** O(n × B)

Here, n represents the number of products and B represents the budget.

### 6.4 Backtracking Algorithm

Backtracking explores possible product combinations by including or excluding products. It stops exploring a branch when it cannot produce a better valid solution.

**Time Complexity:** O(2ⁿ) in the worst case.

**Space Complexity:** O(n)

## 7. Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Website styling and design |
| JavaScript | Logic and algorithm implementation |
| Visual Studio Code | Development environment |
| Git | Version control |
| GitHub | Source code hosting |
| Live Server | Running the website locally |

## 8. Frontend Architecture

The frontend is developed using HTML, CSS and JavaScript.

- **HTML:** Creates the input forms, product list, algorithm buttons and result sections.
- **CSS:** Provides the layout, colors, styling and responsive design.
- **JavaScript:** Handles input validation, product management, algorithm execution and result display.

## 9. Backend Architecture

This project is a frontend-based application.

JavaScript executes all four algorithms directly in the user's browser. A separate backend server is not required.

## 10. Database Integration

No database is used in this project.

Product details and shopping calculations are handled in the browser during the session.

## 11. API Documentation

This project does not use external APIs or backend API endpoints.

All operations are performed using JavaScript functions within the application.

## 12. Input and Output

### Input

- Shopping budget
- Product name
- Product price
- Product value

### Output

- Selected products
- Total spending
- Total product value
- Remaining budget
- Algorithm explanation
- Time and space complexity
- Comparison of algorithm results

## 13. Project Folder Structure

```text
Shopping-Budget-Optimizer/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

## 14. Installation and Setup

### Requirements

- A computer with macOS, Windows or Linux.
- Visual Studio Code.
- A modern web browser.
- Live Server extension in Visual Studio Code.

### Steps to Run the Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/Saradamba/Shopping-Budget-Optimizer.git
```

**Step 2: Open the project folder**

```bash
cd Shopping-Budget-Optimizer
```

**Step 3: Open the folder in Visual Studio Code**

```bash
code .
```

Alternatively, open the folder manually through Visual Studio Code.

**Step 4: Install Live Server**

Open the Extensions section in Visual Studio Code and search for Live Server. Install it.

**Step 5: Run the website**

Open `index.html`, right-click and select **Open with Live Server**.

The website will open in your default browser.

## 15. How to Use the Application

1. Open the Shopping Budget Optimizer website.
2. Enter your shopping budget.
3. Enter the product name.
4. Enter the product price.
5. Enter the product value.
6. Click the Add Product button.
7. Add multiple products.
8. Select an algorithm to view its result.
9. Click Compare All Algorithms to compare all four approaches.
10. View the selected products, total value and algorithm complexity.

## 16. Screenshots

Add screenshots of your actual application in this section.

- Homepage
- Product input section
- Brute Force result
- Greedy result
- Dynamic Programming result
- Backtracking result
- Algorithm comparison section

## 17. Deployment

The application can be deployed using GitHub Pages.

Deployment steps:

1. Upload the project files to a GitHub repository.
2. Open the repository on GitHub.
3. Go to Settings.
4. Select Pages.
5. Choose Deploy from a branch.
6. Select the `main` branch and root folder.
7. Click Save.
8. Wait for GitHub Pages to publish the website.
9. Copy the generated public website URL.

**Live Website:** To be updated after deployment.

**GitHub Repository:** https://github.com/Saradamba/Shopping-Budget-Optimizer

## 18. Future Enhancements

- Add product images and categories.
- Store shopping lists using a database.
- Add user login and registration.
- Provide downloadable shopping reports.
- Improve the visual comparison of algorithm performance.
- Add more optimization algorithms.
- Support online shopping product data.

## 19. Conclusion

The Shopping Budget Optimizer demonstrates how different algorithmic approaches can solve a real-world shopping problem.

By implementing Brute Force, Greedy, Dynamic Programming and Backtracking, the project helps users understand how algorithms work and how their efficiency differs.

This project provides practical knowledge of algorithm design, problem-solving, web development and performance analysis.

## 20. References

- W3Schools – https://www.w3schools.com/
- MDN Web Docs – https://developer.mozilla.org/
- GeeksforGeeks – https://www.geeksforgeeks.org/
- JavaScript Documentation – https://developer.mozilla.org/en-US/docs/Web/JavaScript
- Introduction to Algorithms – Thomas H. Cormen et al.

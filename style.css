
// ===================================
// FINTRACK - PERSONAL FINANCE MANAGER
// ===================================

// Get HTML elements
const form = document.getElementById("transaction-form");

const descriptionInput = document.getElementById("description");
const amountInput = document.getElementById("amount");
const typeInput = document.getElementById("type");
const categoryInput = document.getElementById("category");

const balanceDisplay = document.getElementById("balance");
const incomeDisplay = document.getElementById("income");
const expenseDisplay = document.getElementById("expense");

const transactionList = document.getElementById("transaction-list");
const filterInput = document.getElementById("filter");


// Budget Planner Elements

const budgetForm = document.getElementById("budget-form");

const budgetInput = document.getElementById("monthly-budget-input");

const budgetTotalDisplay = document.getElementById("budget-total");

const budgetSpentDisplay = document.getElementById("budget-spent");

const budgetRemainingDisplay = document.getElementById("budget-remaining");

const budgetPercentageDisplay = document.getElementById("budget-percentage");

const budgetProgress = document.getElementById("budget-progress");

const budgetMessage = document.getElementById("budget-message");

// Load saved budget

let monthlyBudget = Number(localStorage.getItem("monthlyBudget")) || 0;


// Load saved transactions
let transactions = [];

try {
    const savedTransactions = localStorage.getItem("transactions");
    transactions = savedTransactions ? JSON.parse(savedTransactions) : [];

    if (!Array.isArray(transactions)) {
        transactions = [];
    }
} catch (error) {
    console.error("Unable to load saved transactions:", error);
    transactions = [];
}

// Format currency in Indian Rupees
function formatMoney(amount) {
    return Number(amount).toLocaleString("en-IN", {
        style: "currency",
        currency: "INR"
    });
}

// Save transactions
function saveData() {
    localStorage.setItem(
        "transactions",
        JSON.stringify(transactions)
    );
}

// Add new transaction
form.addEventListener("submit", function(event) {

    event.preventDefault();

    const description = descriptionInput.value.trim();
    const amount = Number(amountInput.value);
    const type = typeInput.value;
    const category = categoryInput.value;

    // Validate inputs
    if (
        description === "" ||
        !Number.isFinite(amount) ||
        amount <= 0
    ) {
        alert("Please enter a valid description and amount.");
        return;
    }

    
const transaction = {
    id: Date.now() + Math.random(),
    description: description,
    amount: amount,
    type: type,
    category: category,
    date: new Date().toLocaleDateString("en-IN"),
    monthKey: new Date().getFullYear() + "-" +
              String(new Date().getMonth() + 1).padStart(2, "0")
};


    // Add transaction
    transactions.push(transaction);

    // Save and update
    saveData();
    updateDashboard();

    // Clear form
    form.reset();

});

// Calculate and update financial summary
function updateDashboard() {

    let totalIncome = 0;
    let totalExpense = 0;

    transactions.forEach(function(transaction) {

        const amount = Number(transaction.amount);

        if (transaction.type === "income") {
            totalIncome += amount;
        }

        else if (transaction.type === "expense") {
            totalExpense += amount;
        }

    });

    // Calculate remaining balance
    const totalBalance = totalIncome - totalExpense;

    // Update HTML summary cards
    balanceDisplay.textContent = formatMoney(totalBalance);

    incomeDisplay.textContent = formatMoney(totalIncome);

    expenseDisplay.textContent = formatMoney(totalExpense);

    // Update transaction history
    displayTransactions();
}

// Display transactions
function displayTransactions() {

    transactionList.innerHTML = "";

    const selectedFilter = filterInput.value;

    const filteredTransactions = transactions.filter(function(transaction) {

        return (
            selectedFilter === "all" ||
            transaction.type === selectedFilter
        );

    });

    // Check if transactions exist
    if (filteredTransactions.length === 0) {

        transactionList.innerHTML =
            '<p class="empty">No transactions found.</p>';

        return;
    }

    // Display newest transactions first
    filteredTransactions.slice().reverse().forEach(function(transaction) {

        const item = document.createElement("div");
        item.className = "transaction";

        const info = document.createElement("div");
        info.className = "transaction-info";

        const title = document.createElement("h3");
        title.textContent = transaction.description;

        const details = document.createElement("p");
        details.textContent =
            transaction.category + " • " + transaction.date;

        info.appendChild(title);
        info.appendChild(details);

        const right = document.createElement("div");
        right.className = "transaction-right";

        const amount = document.createElement("span");

        if (transaction.type === "income") {

            amount.className = "amount-income";

            amount.textContent =
                "+ " + formatMoney(Number(transaction.amount));

        } else {

            amount.className = "amount-expense";

            amount.textContent =
                "- " + formatMoney(Number(transaction.amount));

        }

        // Delete button
        const deleteButton = document.createElement("button");

        deleteButton.className = "delete-btn";
        deleteButton.textContent = "Delete";

        deleteButton.addEventListener("click", function() {

            deleteTransaction(transaction.id);

        });

        right.appendChild(amount);
        right.appendChild(deleteButton);

        item.appendChild(info);
        item.appendChild(right);

        transactionList.appendChild(item);

    });

}

// Delete transaction
function deleteTransaction(id) {

    transactions = transactions.filter(function(transaction) {

        return transaction.id !== id;

    });

    saveData();

    updateDashboard();

}

// Filter transactions
filterInput.addEventListener("change", function() {

    displayTransactions();

});

// Initialize dashboard when website opens
updateDashboard();


// ===================================
// BUDGET PLANNER
// ===================================

// Save monthly budget
budgetForm.addEventListener("submit", function(event) {

    event.preventDefault();

    const budgetValue = Number(budgetInput.value);

    if (!Number.isFinite(budgetValue) || budgetValue <= 0) {
        alert("Please enter a valid monthly budget.");
        return;
    }

    monthlyBudget = budgetValue;

    localStorage.setItem("monthlyBudget", monthlyBudget);

    updateBudgetPlanner();

    budgetForm.reset();

    alert("Monthly budget saved successfully!");

});


// Calculate monthly expenses
function updateBudgetPlanner() {

    const currentMonth =
        new Date().getFullYear() + "-" +
        String(new Date().getMonth() + 1).padStart(2, "0");

    let monthlyExpenses = 0;

    transactions.forEach(function(transaction) {

        if (
            transaction.type === "expense" &&
            transaction.monthKey === currentMonth
        ) {
            monthlyExpenses += Number(transaction.amount);
        }

    });

    const remainingBudget = monthlyBudget - monthlyExpenses;

    const percentage = monthlyBudget > 0
        ? (monthlyExpenses / monthlyBudget) * 100
        : 0;

    // Update budget cards

    budgetTotalDisplay.textContent =
        formatMoney(monthlyBudget);

    budgetSpentDisplay.textContent =
        formatMoney(monthlyExpenses);

    budgetRemainingDisplay.textContent =
        formatMoney(remainingBudget);

    budgetPercentageDisplay.textContent =
        Math.round(percentage) + "%";

    // Update progress bar

    budgetProgress.style.width =
        Math.min(percentage, 100) + "%";

    // Budget warnings

    if (monthlyBudget === 0) {

        budgetMessage.textContent =
            "Set your monthly budget to start tracking.";

        budgetMessage.style.color = "#64748b";

        budgetProgress.style.background = "#94a3b8";

    }

    else if (percentage >= 100) {

        budgetMessage.textContent =
            "Warning! You have exceeded your monthly budget.";

        budgetMessage.style.color = "#dc2626";

        budgetProgress.style.background = "#dc2626";

    }

    else if (percentage >= 80) {

        budgetMessage.textContent =
            "Careful! You are close to your budget limit.";

        budgetMessage.style.color = "#d97706";

        budgetProgress.style.background = "#f59e0b";

    }

    else {

        budgetMessage.textContent =
            "Great! You are managing your budget well.";

        budgetMessage.style.color = "#16a36a";

        budgetProgress.style.background = "#16a36a";

    }

}


// Update budget whenever transactions change

const previousUpdateDashboard = updateDashboard;

updateDashboard = function() {

    previousUpdateDashboard();

    updateBudgetPlanner();

};


// Initial budget display

updateBudgetPlanner();

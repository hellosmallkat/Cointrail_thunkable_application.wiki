# Contents
1. [Flow Chart](#flow-chart)
2. [Database](#database)
3. [Cloud Functions](#cloud-functions)
4. [App](#app)

# Flow chart
A full-stack diagram showing interactions among front end, backend, cloud functions and the web API that the app uses

<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/458c214c-9464-4868-8997-f4ceba44d3c5" height=700 width=1300>


# Database

## User Data
Database schema for user data:
```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "authId": {
      "type": "string"
    },
    "birthday": {
      "type": "string"
    },
    "budget": {
      "type": "number"
    },
    "categories": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "categoryTotals": {
      "type": "array",
      "items": {
        "type": "number"
      }
    },
    "expenses": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "amount": {
            "type": "string"
          },
          "date": {
            "type": "string",
            "format": "date-time"
          },
          "store": {
            "type": "string"
          }
        },
        "required": ["amount", "date", "store"]
      }
    },
    "gender": {
      "type": "string"
    },
    "imageURL": {
      "type": "string"
    },
    "name": {
      "type": "string"
    },
    "recurringExpenses": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "amount": {
            "type": "string"
          },
          "category": {
            "type": "string"
          },
          "date": {
            "type": "string",
            "format": "date-time"
          },
          "store": {
            "type": "string"
          }
        },
        "required": ["amount", "category", "date", "store"]
      }
    }
  },
  "required": ["authId", "birthday", "budget", "categories", "categoryTotals", "expenses", "gender", "imageURL", "name", "recurringExpenses"]
}

```

## Metrics

Backend schema for metrics gathered:
```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "Adoption": {
      "type": "object",
      "properties": {
        "Daily active Users": {
          "type": "string"
        },
        "Monthly Users": {
          "type": "string"
        },
        "Total number of users": {
          "type": "string"
        }
      },
      "required": ["Daily active Users", "Monthly Users", "Total number of users"]
    },
    "CTR": {
      "type": "object",
      "properties": {
        "usersCompletedGoldenPath": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      },
      "required": ["usersCompletedGoldenPath"]
    },
    "NPS": {
      "type": "object",
      "properties": {
        "ratings": {
          "type": "array",
          "items": {
            "type": "number"
          }
        }
      },
      "required": ["ratings"]
    }
  },
  "required": ["Adoption", "CTR", "NPS"]
}

```

# Cloud Functions 

## Initialize User

### Functionality

The provided code snippet is a Firebase Cloud Function that triggers when a new user account is created. Here’s a summary of its functionality:

Trigger: The function is executed automatically upon the creation of a new user in Firebase Authentication.

Purpose: It creates a new document in the Firestore database within the users collection.

User Document: The document contains the following fields with initial values:
- birthday: Empty string. 
- gender: Empty string. 
- imageURL: Empty string.
- name: Derived from the user’s email by taking the substring before the @ symbol.
- authId: The unique ID of the user from Firebase Authentication.
- budget: Initialized to 0.
- expenses: An empty array.
- recurringExpenses: An empty array.
- categories: An array with a single element "none".
- categoryTotals: An array with a single element 0.

Error Handling: If there is an error during the document creation, it logs an error message to the console.
This function ensures that each new user has a corresponding Firestore document with default values, which can later be updated with actual user data.

### Code
````
exports.createUser = functions.auth.user().onCreate(async (user) => {
  /**
   * Represents the user document data.
   *
   * @typedef {Object} UserDocumentData
   * @property {string} birthday - The user's birthday.
   * @property {string} gender - The user's gender.
   * @property {string} imageURL - The URL of the user's image.
   * @property {string} name - The user's display name.
   * @property {string} authId - The user's authentication ID.
   * @property {integer} budget - The user's budget.
   * @property {Array} expenses - An array of user expenses.
   * @property {Array} recurringExpenses - An array of user recurring expenses.
   * @property {Array} categories - An array of user categories.
   * @property {Array} categoryTotals - An array of user category totals.
   */
  // Create the user document data
  const userDocumentData = {
    birthday: "",
    gender: "",
    imageURL: "",
    name: (user.email).split("@")[0],
    authId: user.uid,
    budget: 0,
    expenses: [],
    recurringExpenses: [],
    categories: ["none"],
    categoryTotals: [0],
  };

  try {
    // Create the user document in Firestore
    await admin.firestore().collection("users").doc(user.uid).set(userDocumentData);
    console.log(`User document created for UID: ${user.uid}`);
  } catch (error) {
    console.error("Error creating user document: ", error);
  }
});
```` 
## Get User Data

### Functionality
The code is a Firebase Cloud Function that serves an HTTP request to retrieve and process a user’s data from Firestore. Here’s a summary of its operations:

Trigger: It’s triggered when an HTTP request is made to the function’s URL.

Purpose: This function expects a uid (user's unique ID) as a query parameter and using the uid, attempts to fect the user's document from the Firstore. 
When the data is retrieved, the valid expenses are sorted by date in descending order along with calculating the current total amount spent. It then sends back a JSON response containing the user’s data, including the formatted expenses and the total amount spent.

Exception Handling: If the user document doesn’t exist, it responds with a 404 Not Found error. If an error occurs during the process, it logs the error and responds with a 500 Internal Server Error.

### Code
```
exports.getUser = onRequest(async (req, res) => {
  // Retrieve the UID from the query parameters
  const uid = req.query.uid;

  if (!uid) {
    res.status(400).send("UID query parameter is required");
    return;
  }

  try {
    // Fetch the user document from Firestore
    const doc = await admin.firestore().collection("users").doc(uid).get();

    if (!doc.exists) {
      res.status(404).send("User not found");
      return;
    }

    const userData = doc.data();

    // Validate and parse expenses
    const validExpenses = (userData.expenses || []).filter((expense) =>
      expense.amount && !isNaN(Number(expense.amount)) && expense.date && expense.date.toDate,
    );

    // Sort expenses by date in descending order if valid
    const sortedExpenses = validExpenses.sort((a, b) => {
      const dateA = a.date.toDate();
      const dateB = b.date.toDate();
      return dateB - dateA;
    });

    // Format the dates and calculate the total expenses
    const expensesWithConvertedDates = sortedExpenses.map((expense) => ({
      ...expense,
      amount: Number(expense.amount), // Ensure amount is a number
      date: formatFirestoreTimestamp(expense.date), // Convert Timestamp to formatted date string
    }));
    
    // Format the date as a string
    const recurringExpenses = (userData.recurringExpenses || []).map((expense) => ({
      ...expense,
      amount: Number(expense.amount), // Ensure amount is a number
      date: formatFirestoreTimestamp(expense.date), // Convert Timestamp to formatted date string
    }));

    // Calculate the total amount spent on expenses
    const totalExpenses = expensesWithConvertedDates.reduce((total, expense) => total + expense.amount, 0);

    // Include the converted expenses and total amount in the response
    const userDataJSON = {
      ...userData,
      expenses: expensesWithConvertedDates,
      amountSpent: totalExpenses,
      recurringExpenses: recurringExpenses,
    };

    res.json(userDataJSON);
  } catch (error) {
    console.error("Error getting user document:", error);
    res.status(500).send("Internal Server Error", error);
  }
});
```

## Add Expense

### Functionality

The function addExpense is designed to handle HTTP requests for adding a new expense to a user’s document in Firestore. Here’s a summary of its process:

Trigger: It’s triggered when an HTTP request is made to the function’s URL.

Purpose: This function extracts the uid, amount, and store from the request’s query parameters and attempts to retrieve the user’s document from Firestore using the uid. It then updates the user’s document in Firestore by creating a new expense object with the provided amount, store, and current date and adds it to the array. It also includes a call to metricCompleteGoldenPathIfHasNot, which checks whether the user has completed a specific action and updates the metric accordingly.

Error Handling: It checks if all required parameters are provided, returning a 400 Bad Request error if any are missing. If the user document doesn’t exist, it responds with a 404 Not Found error. If any errors occur during the process, it logs the error and sends a 500 Internal Server Error response.

### Code

```
exports.addExpense = onRequest(async (req, res) => {
  // Retrieve the UID, amount, and store from the query parameters
  const uid = req.query.uid;
  const amount = req.query.amount;
  const store = req.query.store;

  if (!uid || !amount || !store) {
    res.status(400).send("UID and amount query parameters are required");
    return;
  }

  try {
    // Fetch the user document from Firestore
    const docRef = admin.firestore().collection("users").doc(uid);
    const doc = await docRef.get();

    if (!doc.exists) {
      res.status(404).send("User not found");
      return;
    }

    const newExpense = {
      amount: amount,
      date: admin.firestore.Timestamp.fromDate(new Date()),
      store: store,
    };

    // Update the user's document with the new expense
    await docRef.update({
      expenses: admin.firestore.FieldValue.arrayUnion(newExpense),
    });

    // Add a user's UID to the "metrics/CTR/users-completed-golden-path" array if it's not already present
    await metricCompleteGoldenPathIfHasNot(uid);

    // Send a success response including the expenses with converted dates and the total expenses
    res.json({
      message: `Expense added successfully for UID: ${uid}`,
    });
  } catch (error) {
    console.error("Error adding expense:", error);
    res.status(500).send("Internal Server Error");
  }
});
```

## Add Categories

### Functionality

The code defines a Firebase Cloud Function addCategories that adds new categories to a user’s document in Firestore. Here’s a summary of its functionality:

Trigger: It’s triggered when an HTTP request is made to the function’s URL. 

Purpose: This function retrieves the uid and category from the query parameters of the request and attempts to fetch the user’s document from Firestore using the uid. If the document exists, it updates the categories field by adding the new category. Upon successful update, it sends a JSON response indicating the categories were added successfully.

Error Handling: It checks if both uid and category are provided, returning a 400 Bad Request error if either is missing. If an error occurs during the process, it logs the error and responds with a 500 Internal Server Error.

### Code

```
exports.addCategories = onRequest(async (req, res) => {
  // Retrieve the UID and categories from the query parameters
  const uid = req.query.uid;
  const category = req.query.category;

  if (!uid || !categories) {
    res.status(400).send("UID and categories query parameters are required");
    return;
  }

  try {
    // Fetch the user document from Firestore
    const docRef = admin.firestore().collection("users").doc(uid);
    const doc = await docRef.get();

    if (!doc.exists) {
      res.status(404).send("User not found");
      return;
    }

    // Update the user's document with the new categories
    await docRef.update({
      categories: admin.firestore.FieldValue.arrayUnion([category]),
    });

    // Send a success response
    res.json({
      message: `Categories added successfully for UID: ${uid}`,
    });
  } catch (error) {
    console.error("Error adding categories:", error);
    res.status(500).send("Internal Server Error");
  }
});
```

## Add Category Totals

### Functionality

The function setCategoryTotals is a function that updates the total amount spent by a user in each category. This function ensures that the user’s spending by category is accurately tracked and updated in the database. Here’s a summary of its main actions:

Purpose: It checks if the uid (user ID) and categoryTotals are provided in the request’s query parameters. It converts the categoryTotals from a comma-separated string into an array of numbers and retrieves the user’s document from Firestore using the uid. It then updates the user’s document with the new categoryTotals array. On successful update, it sends a JSON response confirming that the category totals have been set.

Error Handling: If the user document does not exist, it returns a 404 error. If an error occurs, it logs the error and returns a 500 internal server error response.

### Code
```
// updates the amount the user spent in each category
exports.setCategoryTotals = onRequest(async (req, res) => {
  // Retrieve the UID and category totals from the query parameters
  const uid = req.query.uid;
  const categoryTotals = req.query.categoryTotals;

  if (!uid || !categoryTotals) {
    res.status(400).send("UID and category totals query parameters are required");
    return;
  }

  // Convert categoryTotals to an array of numbers
  const categoryTotalsArray = categoryTotals.split(",").map(Number);

  try {
    // Fetch the user document from Firestore
    const docRef = admin.firestore().collection("users").doc(uid);
    const doc = await docRef.get();

    if (!doc.exists) {
      res.status(404).send("User not found");
      return;
    }

    // Overwrite the user's document with the new category totals
    await docRef.update({
      categoryTotals: categoryTotalsArray,
    });

    // Send a success response
    res.json({
      message: `Category totals set successfully for UID: ${uid}`,
    });
  } catch (error) {
    console.error("Error setting category totals:", error);
    res.status(500).send("Internal Server Error");
  }
});
```
## Add Subscriptions

### Functionality

The function addSubscription is designed to add a new recurring expense to a user’s document in Firestore. This function ensures that new recurring expenses are properly recorded and tracked in the user’s expense management system. Here’s a summary of its operation:

Purpose: It checks if all required parameters (uid, store, date, amount, category) are provided in the request and attempts to fetch the user’s document from Firestore using the uid. It then converts the provided date from MM/DD/YYYY format to a JavaScript Date object with a time set to 11:59:00 PM using that to create a new subscription object with the store, converted date, amount, and category. It updates the user’s document in Firestore by adding the new subscription object to the recurringExpenses array. If successful, it sends a JSON response indicating that the subscription was added successfully.

Error Handling: If the user is not found, it sends a 404 error response. If an error occurs during the process, it logs the error and sends a 500 error response indicating an internal server error.

### Code
```
// function to add a recurring expense
exports.addSubscription = onRequest(async (req, res) => {
  // Get the parameters from the request
  const uid = req.query.uid;
  const store = req.query.store;
  const date = req.query.date;
  const amount = req.query.amount;
  const category = req.query.category;

  if (!uid || !amount || !store || !date || !category) {
    res.status(400).send("parameters are required");
    return;
  }

  try {
    // Fetch the user document from Firestore
    const docRef = admin.firestore().collection("users").doc(uid);
    const doc = await docRef.get();

    if (!doc.exists) {
      res.status(404).send("User not found");
      return;
    }

    // Convert the date from MM/DD/YYYY to the desired format with a constant time stamp of 11:59:00 PM
    const dateParts = date.split("/");
    const newDate = new Date(dateParts[2],dateParts[0] - 1, Number(dateParts[1])+1, 3, 59);

    // Create a new subscription object
    const newSubsciption = {
      store: store,
      date: admin.firestore.Timestamp.fromDate(newDate), 
      amount: amount,
      category: category,
    };

    // Update the user's document with the new subscription
    await docRef.update({
      recurringExpenses: admin.firestore.FieldValue.arrayUnion(newSubsciption),
    });

    res.json({
      message: `subscription added successfully for UID: ${uid}`,
    });
  } catch (error) {
    console.error("Error adding subscription:", error);
    res.status(500).send("Internal Server Error");
  }
});
```

## Check Subscriptions Function

### Functionality

The provided code is a Cloud Function designed to manage recurring expenses in an expense tracker application. This function ensures that recurring expenses are properly tracked and updated in the user’s expense list. Here’s a summarized breakdown of its functionality:

Purpose: It starts by checking if a user ID (UID) is provided in the request. It then attempts to fetch the user document from Firestore using the provided UID retrieving the user’s data, including recurring expenses, expenses, categories, and category totals. It initializes these as arrays if they don’t exist. With the data, it converts categories and category totals into arrays for easier processing and filters out overdue expenses by comparing their dates with the current date. For each overdue expense, it checks if the expense is already in the expenses list if not, it adds the new expense to the expenses list and removes it from the recurring expenses list. It then sets the next occurrence of the recurring expense for the following month. The category totals are then updated with the amount of the newly added expense(s).It then sends a JSON response with a message confirming the check and a list of overdue expenses.

Error Handling: Includes a try-catch block to handle any errors during the process and responds with a 500 error if an internal server error occurs.

### Code

```
// checks is any recurring expense payments were do and if so add them to expense list
exports.checkRecurringExpenses = onRequest(async (req, res) => {
  // Get the UID from the query
  const uid = req.query.uid;

  // Check if the UID is provided
  if (!uid) {
    res.status(400).send("UID is required");
    return;
  }


  try {
    // Fetch the user document from Firestore
    const docRef = admin.firestore().collection("users").doc(uid);
    const doc = await docRef.get();

    if (!doc.exists) {
      res.status(404).send("User not found");
      return;
    }

    // get user data
    const user = doc.data();
    const recurringExpenses = user.recurringExpenses || [];
    const expenses = user.expenses || [];
    const currentDate = new Date();
    const categories = user.categories || [];
    const categoryTotals = user.categoryTotals || [];

    // convert categories and categoryTotals to arrays
    const catArray = [];
    const catTotals = [];

    for (let category of categories) {
      catArray.push(category);
    }
    for (let total of categoryTotals) {
      catTotals.push(parseInt(total));
    }

    // check for overdue expenses
    const overdueExpenses = recurringExpenses.filter(expense => {
      return expense.date.toDate() < currentDate;
    });

    for (let expense of overdueExpenses) {
      const { store, date, amount, category } = expense;

      if (!expenses.find(exp => exp.store === store && exp.date === date)) {

        // add expense to expenses
        const newExpense = {
          amount: amount,
          date: date,
          store: store,
        };
      
        await docRef.update({
          expenses: admin.firestore.FieldValue.arrayUnion(newExpense),
          recurringExpenses: admin.firestore.FieldValue.arrayRemove(expense),
        });

        // set subscription for next month
        const jsDate = date.toDate(); // Convert Firestore timestamp to JavaScript Date
        const month = jsDate.getMonth();
        const day = jsDate.getDate();
        const year = jsDate.getFullYear();

        const newDate = new Date(year, month + 1, day, 3, 59);
        expense.date = admin.firestore.Timestamp.fromDate(newDate);
        
        await docRef.update({
          recurringExpenses: admin.firestore.FieldValue.arrayUnion(expense),
        });

        // update category totals
        catTotals[catArray.indexOf(category)] += parseInt(amount);

        await docRef.update({
          categoryTotals: catTotals,
        });
      }
    }
    res.json({
      message: `Checked recurring expenses for UID: ${uid}`,
      overdueExpenses: overdueExpenses,
    });
  } catch (error) {
    console.error("Error checking recurring expenses:", error);
    res.status(500).send("Internal Server Error");
  }
});
```

# App

## Sign Up/In Screen

### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/9ae36708-8189-4898-a34d-3f204496ef26" width="223" height="385">
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/aa1048be-c6f4-4972-b741-111e21901b15" width="223" height="385">

### Overview

When the sign-in/up screen opens, it first checks for stored credentials. If an email and password are saved, it auto-fills the fields for a quicker login experience. If not, the screen awaits user input. Users can easily toggle between the sign-in and sign-up screens to suit their needs.

During the sign-up process, the code performs validations on the provided email and password. It ensures the email format is correct and that the password meets the strength requirements, including a match between the password and confirmation fields. Upon successful validation, the Firebase sign-up function is called to register a new user account. A message prompts the user to verify their email address to complete the registration. Once verified, the createUser cloud function is triggered to finalize the user creation process. The code is designed to provide helpful error messages, guiding users on how to resolve any issues encountered.

For signing in, the system verifies that both the email and password fields are populated before calling Firebase’s sign-in function to authenticate the user. Post-authentication, the user is directed to their profile screen, marking the completion of the login process.

Note on Security: All password handling is conducted using secure methods, ensuring that user credentials are encrypted and safely managed.

### Code

<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/429826b9-3e2f-4c6e-ab0c-9abaf45831a5" width="600" height="150">

## Profile Screen
### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/ce06141e-b339-4944-b6be-dee4dd603f38" height=400 width=200>
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/ae5ec8fb-71a5-487b-a883-926f1364a3ea" height=400 width=200>

### Overview

This screen works by, when the screen opens a request to the getUser cloud function is made and the returned data is stored in an app variable. A function setUserData is then called to populate the screen fields with the data stored from the database. The code also gives the user the ability to change/add information. One functionality is adding categories to categorize expenses. When a category is added by the user, a request is made to the addCategory and addCategoryTotals functions to update the database after the category has been checked. When the user hits save, the getUserdata function is called again to update the app's data and setUser is called to update the data being displayed.

### Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/97d772e0-6392-44dd-80fe-1f673e3d3881" height=150 width=700>

## Expense Screen
### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/44896574-3a1e-47ed-8566-d2cd08b0fd7c" height=400 width=200>
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/611b576a-a23a-4871-a793-1c8cce6a0fd3" height=400 width=200>

### Overview

This screen works by, when the screen opens a request to the getUser cloud function is made and the returned data is stored in an app variable as a JSON object. This data is then used to populate the screen with properties being taken from the JSON object. The name is taken to display a welcome message to the user as well as the total amount spent is displayed and used to calculate how much of the budget is left. If the user has no money to spend left, a function will display the amount 0 or negative amount in red. The user can also add expenses on this screen and upon verification that an amount, store, and category has been entered correctly, a call to the add expense function is made and a list displaying the expenses is updated.

### Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/fe2da8fc-954c-4cfe-a73c-4a7685853bf0" height=200 width=1000>

#### Expense from Pic Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/f2329c37-36e1-46fe-8aea-97bc61308c54" height=300 width=600>

This function takes the picture gather from the user and sends the receipt picture to firebase storage so the image can be turned to text which can then be parsed to extract the store, total cost, and ideal category.

## Trend Screen
### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/651dcf7c-c654-48bc-a712-b1c70bccead5" width="200" height="400">

### Overview

This screen visualizes the amount a user spent in each category and gives the option of displaying the data as a pie chart or bar graph. The pie graph is represented as percentages while the bar and list show the totals spent in each category. The graphs are generated by functions that create a unique API link that populates the specified graph.

### Code
#### Code Overview
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/fff92d46-949e-4811-83d4-9840e091e0aa" width="800" height="400">

#### Pie Chart Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/2a44dcc8-3341-44a6-b9d7-467491378f37" width="700" height="1000"> 

This function generates the API URL that is needed to generate a pie chart depicting the user data. It first takes the amount spent in each category and using the total, calculates the percent and writes that to the URL that is storing the base link. Then, based on the number of unique categories, generates a random RGB color, formatting it the the API's specification, and writes that to the URL. Finally, the category names are written to the string as labels.

#### Bar Graph Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/57ac1d49-f047-4581-8590-e6db0f42eeae" width="600" height="500">

This function is similar to the Pie Chart function in that it generates the bar chart API link based on the user's date but the format is different. The function starts by setting the API link to the basic URL. The function then takes the category names and writes them to the string as labels first and then traverses the category totals list writing the amounts as the data.

## Subscriptions Screen
### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/27259667-9ee6-41df-a76e-b49afb050e19" width="200" height="400">
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/4b46aa9b-f468-4598-acb2-81711651d27c" width="200" height="400">

### Overview

This screen works by, when the screen opens a request to the getUser cloud function is made and the returned data is stored in an app variable as a JSON object. This data is then used to populate the screen with properties being taken from the JSON object by calling a setUserData function. These properties are then used to populate a list displaying the store name, cost, and date of payment due. When the code registers the edit button is clicked the group for adding a subscription is made visible. When the code registers save being clicked, it makes sure all fields for adding a subscription are valid and uses the entries to call the addSubscription cloud function to update the database. The getUserData function is called again to update the data being displayed to the user.

### Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/3ae6c7f1-e3fb-4612-8f31-d8b6e0cdff8e" width="800" height="220">

## AI Screen
### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/731ba142-582f-4c15-b021-23be03baf508" width="220" height="385">

### Overview
This screen allows the user to ask AI expense-related questions. This works by when the generate tips button is clicked, the response is sent as the body of the generateTipsAPI URL. This calls a cloud function that makes sure the question is expense-related and sends the response back to the user displayed in the text box.

### Code Overview
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/f0e18565-8207-4966-992d-a04857d4059a" width="1000" height="140">

#### Generate Tip Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/30e5e334-7d13-40b4-a8b7-db08929f1a5a" width="588" height="400">

This function takes the question from the user and first makes sure it is not empty before sending an API Post to the generateTip cloud function. The function then gets an appropriate answer before sending it as the response of the post back to thinkable. The response is then shown to the user.

## Settings Screen
### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/d91139f8-e4c5-474c-b48f-8450a6c87f1c" width="220" height="385">

### Overview
This screen, while not complete, aims to allow the user more customization for a better, more personalized experience. This screen works by storing font style, background color or image, and font color. When a change is made, the field is stored as an app variable and when a different screen loads, it checks these variables to adhere to the settings.

### Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/611d763e-f495-4c8b-b13d-deaadfb86ae9" width="1000" height="150">

## Sign Out Screen
### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/a3510bb1-5f35-4770-b6b7-eec28ada75f8" width="220" height="385">

### Overview

On this screen, when the code recognizes that the NPS score rating button is clicked the code sends an HTTP request to the NPS cloud function with the rating value as the query parameter which saves the rating in the database. When the score is sent, another function is triggered that hides the rating group and makes a message saying thank you for the rating visible. 

If the reset password button is clicked, the Firebase reset password function is triggered allowing the user to reset the password through their session email. 

If the sign-out button is clicked, the Firebase Sign-out function runs taking the user back to the login screen and ending the session.

### Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/75cdff1c-2508-4aed-a5d0-1affd65c4c11" width="750" height="100">
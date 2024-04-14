# Contents
1. [Flow Chart](#flow-chart)
2. [Database](#database)
3. [Cloud Functions](#cloud-functions)
4. [App](#app)

# Flow chart
A full-stack diagram showing interactions among front end, backend, cloud functions and the web API that the app uses

<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/458c214c-9464-4868-8997-f4ceba44d3c5" height=900 width=1300>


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

### Code

## Add Subscriptions

### Functionality

### Code

## Golden Path

### Functionality

### Code

## Search Function

### Functionality

### Code

# App

## Sign Up/In Screen

### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/82f20497-49f4-4801-a34c-1752bd5fc2c6" width="200" height="400">
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/1d5313ba-0c30-42ac-88bc-b96044c64c01" width="200" height="400">


### Code

<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/429826b9-3e2f-4c6e-ab0c-9abaf45831a5" width="600" height="150">

### Overview

When the screen opens, it checks if there is a stored password and email available, and if so auto-fills the fields. If not it awaits user input. There is an option to toggle between the sign-in and sign-up screen based on user needs. 

When the sign-up button is clicked, a check is performed on the email, making sure it is valid, and the password, making sure the fields match and that it is a strong password. If all conditions are met, Firebase sign-up is called to create a new user. The user code then displays a message telling the user to check their email to complete verification. Once it is verified, the cloud function to createUser is called. At any point, if there is an error, a message will pop up saying what to do to fix the error. 

When the sign-in button is clicked, it makes sure the email and password fields are filled and fires Firebase's sign-in function to check the authenticity. Once the user has been verified, the user is then brought to the profile screen.

## Profile Screen

### Screen

### Code

## Expense Screen

### Screen

### Code

## Trend Screen

### Screen

### Code

## Subscriptions Screen

### Screen

### Code

## Sign Out Screen

### Screen

<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/c6d4ddb9-83b9-4836-9f2d-45791f5af657" width="200" height="400">




### Code
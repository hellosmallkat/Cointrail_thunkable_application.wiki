# Cloud Functions 
The majority of the computations are done through cloud functions especially as they act as the communication between the front end which is Thunkable and the backend which includes Firebase Storage and the Firestore Database

1. [Initialize User](#initialize-user)
2. [Get User Data](#get-user-data)
3. [Add Expense](#add-expense)
4. [Add Categories](#add-categories)
5. [Add Category Totals](#add-category-totals)
6. [Add Subscriptions](#add-subscriptions)
7. [Check Subscriptions](#check-subscriptions)
8. [Add Expense From Receipt](#add-expense-from-receipt)
9. [Sort Lists](#sort-lists)
10. [Add User Information](#add-user-information)
11. [Generate Tip](#generate-tip)
12. [Welcome Email](#welcome-email)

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

## Check Subscriptions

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

## Add Expense From Receipt
### Functionality
This code is a Cloud Function that processes receipt images uploaded to Firebase Storage to extract expense data and update a user’s financial records. This function automates the process of adding expenses to a user’s financial tracking application based on receipt images.
 
Trigger: The function is triggered when an image is uploaded to Firebase Storage.

Purpose: It uses Google Cloud Vision API to detect text in the uploaded receipt image. The function then extracts the text from the receipt and uses it to generate a prompt for an AI service, OpenAI’s GPT-3.5, to identify the total amount, store, and category from the receipt. The AI service processes the prompt and returns formatted expense data and if valid expense data is returned, the function updates the user’s Firestore document with the new expense and category.

Error Handling: The function includes error handling for cases where no text is found in the image or the AI service’s response is invalid. It also logs various steps for debugging purposes. 

### Code
```
// function to read receipt details
// takes in an image of a receipt
// returns unparsed information


exports.onAddExpenseFromReceiptHandler = functions.storage
    .object()
    .onFinalize(async (object) => {
      console.log("onAddExpenseFromReceiptHandler Function start");


      const imageBucket = `gs://${object.bucket}/${object.name}`;
      const uid = object.name.split("/")[0];
      console.log(`Processing file: ${object.name}`);


      const client = new vision.ImageAnnotatorClient();


      // Start Vision API processing
      console.log("Vision API processing start");
      const [textDetections] = await client.textDetection(imageBucket);
      const [annotation] = textDetections.textAnnotations;
      console.log("Vision API processing end");


      const receiptInformation = annotation ? annotation.description : "";
      if (receiptInformation === "") {
        console.log("No text found in image");
        return;
      }


      // Firestore read operation
      console.log("Firestore read start");
      const userDoc = await admin.firestore().collection("users").doc(uid).get();


      const userData = userDoc.data();
      const expenseCategories = userData.categories || [];
      console.log("Firestore read end");


      const prompt = `
      My Receipt:
      ${receiptInformation}


      Here are all my categories:
      ${expenseCategories.map((category) => `- ${category}`).join("\n")}


      Please identify the total amount from the receipt, which may be listed next to labels such as 'TOTAL', 'VISA', or 'CREDIT'. Once found, determine the store and the appropriate category. Format your response with the store name, category, and total amount (without the dollar sign in front of it) as follows:
      {store}, {category}, {amount}
      
      If the receipt information does not contain what a receipt should contain, please respond with "CANCEL".
      `;


      // OpenAI processing
      console.log("OpenAI processing start");
      const completion = await openai.chat.completions.create({
        messages: [{role: "system", content: prompt}],
        model: "gpt-3.5-turbo",
      });


      const chatGPTOutput = completion.choices[0].message.content.split(",");
      console.log("OpenAI processing end");

      if (chatGPTOutput[0] === "CANCEL") {
        console.log("Receipt information does not contain what a receipt should contain, canceling function");
        return;
      }

      const store = chatGPTOutput[0] || "";
      const expenseCategory = chatGPTOutput[1] || "";
      const amount = chatGPTOutput[2] || "";


      if (!store || !expenseCategory || !amount) {
        console.log("Invalid response, canceling function");
        return;
      }


      const categoryToAdd = expenseCategory.trim();


      // Firestore write operation
      console.log("Adding receipt's expense to user's document");
      if (!expenseCategories.includes(categoryToAdd)) {
        await admin.firestore().collection("users").doc(uid).update({
          categories: admin.firestore.FieldValue.arrayUnion(categoryToAdd),
          categoryTotals: admin.firestore.FieldValue.arrayUnion(0),
        });
        console.log("Added category to user's document");
      } else {
        // Add expense to user's document
        const newExpense = {
          amount: amount,
          date: admin.firestore.Timestamp.fromDate(new Date()),
          store: store,
        };

        await admin.firestore().collection("users").doc(uid).update({
          expenses: admin.firestore.FieldValue.arrayUnion(newExpense),
        });
        console.log("Added expense to user's document");
      }
    });
```

## Sort Lists
### Functionality
This code is designed to sort any list in the database based on the input from the user, which list, and how to sort it.

Purpose: The function retrieves the user’s data from Firestore and if the user exists, it sorts either recurringExpenses or expenses based on sortType (price, name, or date). Once the lists have been sorted, it updates the lists in the Firebase so that when the data is next called, the list(s) have been sorted to the user's specifications.

Error handling: It requires uid, sortType, and list as query parameters and checks for the presence of the parameters returning an error if they are missing.

### Code
```
// function to sort list based on user input
exports.sortList = onRequest(async (req, res) => {
  // get the query parameters
  const uid = req.query.uid;
  const sortType = req.query.sortType;
  const list = req.query.list;


  if (!uid) {
    res.status(400).send("UID query parameter is required");
    return;
  }


  // Fetch the user document from Firestore
  const doc = await admin.firestore().collection("users").doc(uid).get();


  if (!doc.exists) {
    res.status(404).send("User not found");
    return;
  }


  const user = doc.data();


  // sort the list based on the user input
  if (list === "subscriptions") {
    if (sortType === "price") {
      user.recurringExpenses.sort((a, b) => b.amount - a.amount);
    } else if (sortType === "name") {
      user.recurringExpenses.sort((a, b) => a.store.localeCompare(b.store));
    } else if (sortType === "date") {
      user.recurringExpenses.sort((a, b) => a.date.toDate() - b.date.toDate());
    } else {
      res.status(400).send("Invalid sort type");
      return;
    }
  } else if (list === "transactions") {
    if (sortType === "price") {
      user.expenses.sort((a, b) => b.amount - a.amount);
    } else if (sortType === "name") {
      user.expenses.sort((a, b) => a.store.localeCompare(b.store));
    } else if (sortType === "date") {
      user.expenses.sort((a, b) => a.date.toDate() - b.date.toDate());
    } else {
      res.status(400).send("Invalid sort type");
      return;
    }
  } else {
    res.status(400).send("Invalid list type");
    return;
  }


  // Update the user document with the new sorted list
  await admin.firestore().collection("users").doc(uid).update({
    recurringExpenses: user.recurringExpenses,
    expenses: user.expenses,
  });


  // Send the response
  res.json({
    message: "List sorted successfully",
  });
});
```

## Add User Information
### Functionality
This code is designed to be part of the backend system that manages user data for Coin Trail, allowing for the updating of user-profiles through web requests. It uses asynchronous operations (async/await) to handle the database interactions.

Purpose: The function retrieves the user document from Firestore using the uid and if the user exists, it updates the user’s name, birthday, gender, and budget with the provided query parameters.

Error Handling: It checks for the presence of a uid query parameter and returns an error if it’s missing.It handles errors by sending appropriate HTTP response codes and messages, such as “User not found” or “Internal Server Error”.

### Code
```
// function to add profile information to the database
exports.addUserData = onRequest(async (req, res) => {
  // get the query parameters
  const uid = req.query.uid;
  const userName = req.query.userName;
  const birthday = req.query.birthday;
  const budget = req.query.budget;
  const gender = req.query.gender;


  if (!uid) {
    res.status(400).send("UID query parameter is required");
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


    // Update the user document with the new data
    await docRef.update({
      name: userName,
      birthday: birthday,
      gender: gender,
      budget: budget,
    });


    res.json({
      message: "User data updated successfully",
    });
  } catch (error) {
    console.error("Error getting user document:", error);
    res.status(500).send("Internal Server Error", error);
  }
});
```

## Generate Tip
### Functionality
This code is designed to generate an answer to a response given from the user be it a question to be answered or a request for tips.

Functionality: It’s an HTTP-triggered function that requires a user ID (uid) and a tip request (tipRequest) as inputs. It then fetches user data from Firestore based on the uid and calculates the total expenses and remaining budget. The function constructs a prompt with the user’s financial data and sends it to an AI service,OpenAI’s GPT-3.5, to generate a financial tip. The generated tip is then sent back to the user in JSON format.

Error Handling: The function includes error handling for missing parameters and checks if the user exists in the database. It also specifies that the AI’s response should be clear, concise, and limited to two sentences. If the request is unrelated or inappropriate, the AI is instructed to decline to provide an answer.

### Code
```
exports.generateTips = onRequest(async (req, res) => {
  console.log("req: ", req);
  // get the query parameters
  const uid = req.query.uid;
  if (!uid) {
    console.log("UID query parameter is required");
    res.status(400).send("UID query parameter is required");
    return;
  }
  console.log("body:", req.body);
  const tipRequest = req.body.tipRequest;
  if (!tipRequest) {
    console.log("Tip request is required");
    res.status(400).send("Tip request is required");
    return;
  }
  // Fetch the user document from Firestore
  const doc = await admin.firestore().collection("users").doc(uid).get();
  if (!doc.exists) {
    console.log("User not found");
    res.status(404).send("User not found");
    return;
  }
  const user = doc.data();
  const categories = user.categories || [];
  const categoryTotals = user.categoryTotals || [];
  const expenses = user.expenses || [];
  const totalExpenses = expenses.reduce((total, expense) => total + expense.amount, 0);
  const totalBudget = user.budget;
  const remainingBudget = totalBudget - totalExpenses;

  const prompt = `
    My Budget: $${totalBudget}
    My Expenses: $${totalExpenses}
    Remaining Budget: $${remainingBudget}
    My Categories:
    ${categories.map((category) => `- ${category}`).join("\n")}
    My Category Totals:
    ${categories.map((category, index) => `- ${category}: $${categoryTotals[index]}`).join("\n")}
    Using the data above and the ask asked below, please provide a tip for me to better manage my expenses.
    My Ask: "${tipRequest}"
    If any question is asked that is unrelated to expense tips or if the question is inappropriate, please respond with "I'm sorry, I cannot provide an answer for that ask."
    Make sure to respond in a clear and concise manner and within 2 sentences. 
  `;
  // OpenAI processing
  const completion = await openai.chat.completions.create({
    messages: [{role: "system", content: prompt}],
    model: "gpt-3.5-turbo",
  });
  const tip = completion.choices[0].message.content;
  // Send the response
  res.json({
    tip: tip,
  });
});

```

## Welcome Email 
### Functionality
The following function is a cloud function designed to send a welcome email to a new user giving some details about the app and what is to come.

Trigger: The function is triggered automatically when a new user is created (functions.auth.user().onCreate).

Purpose: To send a welcome email to the new user’s email address. Using the uid, the function gets the user's email and creates a new field in the database under mail that stores the contents of this email. When the database recognizes a field with the format TO: and Message: it automatically tries to send the email to the recipient.

Email Content: The email includes a subject line welcoming the user to Coin Trail and outlines the app’s functionalities and upcoming features.

Email Format: The email is formatted in both plain text and HTML, with the HTML version including headings, lists, and a link to contact support.

Logging: After sending the email, it logs the result and a timestamp to the database.

### Code
```

// Email Function
exports.userWelcomeMail = functions.auth.user().onCreate((user) => {
  admin.firestore().collection("mail").add({
    "to": [user.email],
    "message": {
      "subject": "Welcome to Expense Tracker! Explore functionalities here.",
      "text": `Hi. \n\nIt's nice to have you on-board.`,
      "html": `<!DOCTYPE HTML>

<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Welcome to Expense Tracker</title>
  </head>
<body>
<h1>Hi user,</h1>
<p>Welcome to Expense Tracker, your one-stop shop for taking charge of your finances! We're thrilled to have you on board and excited to help you manage your money with ease.</p>

<h2>What You Can Do with Expense Tracker:</h2>
<ul>
  <li>Track Every Penny: Effortlessly log your expenses with details and categorize them for a clear picture of where your money goes.</li>
  <li>Stay Secure: Rest assured, your financial data is protected. Login is required to access your information, keeping your privacy a priority.</li>
  <li>Organize Your Way: Create custom categories and recurring expenses for a system that works for you.</li>
  <li>Visualize Your Spending: See your expenses beautifully represented in pie charts, making budgeting and financial planning a breeze.</li>
  <li>Scan and Save: Skip the manual entry hassle! Use your phone's camera to scan receipts and instantly add those expenses to your tracker (feature under development).</li>
</ul>

<h2>What's Coming Soon:</h2>
<p>We're constantly working to improve your experience! Here's a sneak peek at some exciting features on the horizon:</p>
<ul>
  <li>Budgeting Made Easy: Set up and monitor your budget, with helpful alerts to keep you on track and avoid overspending.</li>
  <li>Say Goodbye to Manual Entry: Connect your credit cards to automatically import transactions and save precious time. </li>
  <li>Travel Like a Pro: Track international expenses with ease. Multi-currency support is coming soon!</li>
  <li>Unlock Your Spending Habits: Gain valuable insights with reports and personalized analysis to optimize your financial future.</li>
</ul>

  <h2>Get Started:</h2>
<p>Start your journey to financial freedom! Download Expense Tracker on the App Store or Google Play.</p>
<p>We're here to help you every step of the way. If you have any questions, don't hesitate to contact our support team at <a href="mailto:[Support Email Address]">expensetracker180@gmail.com</a>.</p>

<p>Happy Tracking!</p>
<p>The Expense Tracker Team</p>

  </body>
</html>`,
    },
  })
      .then((result) => {
        console.log(
            "onboarding email result: ", result,
            "\ntime-stamp: ", Date.now);
      });
});
```
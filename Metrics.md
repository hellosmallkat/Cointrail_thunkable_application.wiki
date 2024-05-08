# Overview 

Metrics played a significant part in the design of this app. Some metrics are gathered from actual code embedded in the app while others are gathered through Google Firestore Analytics.

Metrics:
1. [NPS](#nps)
2. [CTR](#ctr) 
3. [Adoption](#adoption)
4. [Retention](#retention)
5. [DAU](#dau)

# NPS

NPS or net promoter score, is whether by asking users a question after using the app, on a scale of 1-10, how likely are you to recommend this app to another? The score is then calculated by subtracting the number of detractors from the number of promoters and multiplying that by 100.

To gather the rating, the cloud function addrating is called on the sign-out screen.

```
// adds NPS metric to the database
exports.addRating = onRequest(async (req, res) => {
  // gets user rating
  const rating = req.query.rating;

  if (!rating || rating < 1 || rating > 10) {
    res.status(400).send("rating query parameter is required and should be between 1 and 10");
    return;
  }
  try {
    const metricsDocRef = admin.firestore().collection("metrics").doc("NPS");
    const doc = await metricsDocRef.get();

    if (!doc.exists) {
      throw new Error("Document does not exist");
    }

    await metricsDocRef.update({
      ratings: admin.firestore.FieldValue.arrayUnion(rating),
    });

    res.status(200).send("Rating added successfully");
  } catch (error) {
    console.error("Error updating metrics document:", error);
    res.status(500).send("Error updating metrics document");
  }
});
```

# CTR

The CTR represents the percentage of users that have completed the golden path, in the case of this app having added an expense is considered completion. This score is calculated by taking the number of users that have completed the golden path, dividing it by the number of people that created an account and multiply it by one hundred. 

To gather the rating, when a user adds an expense, they are added to the CTR completion array if they are not in it already.

```
/**
 * Adds a user's UID to the "metrics/CTR/users-completed-golden-path" array if it's not already present.
 */
/**
 * Completes the golden path metric if the user has not already completed it.
 * @param {string} uid - The user ID.
 * @return {Promise<void>} - A promise that resolves when the metric is completed.
 * @throws {Error} - If the metrics document does not exist or if there is an error updating the metrics document.
 */
async function metricCompleteGoldenPathIfHasNot(uid) {
  try {
    const metricsDocRef = admin.firestore().collection("metrics").doc("CTR");
    const doc = await metricsDocRef.get();

    if (!doc.exists) {
      throw new Error("Document does not exist");
    }

    const usersCompletedGoldenPath = doc.data().usersCompletedGoldenPath || [];

    if (usersCompletedGoldenPath.includes(uid)) {
      return;
    }

    await metricsDocRef.update({
      "usersCompletedGoldenPath": admin.firestore.FieldValue.arrayUnion(uid),
    });
  } catch (error) {
    console.error("Error updating metrics document:", error);
    throw error;
  }
}
```
# Adoption
Adoption is the number of users that have downloaded the app to use it. This metric can be gathered through Firebase's database or authentication by getting the number of users as that is accurate to the total number of people that have ever created an account.

# Retention
Retention is another metric that can be gathered through Firebase Analytics under the retention overview tab.

# DAU
DAU, daily active users, is another metric that can be gathered through Firebase's Authentication under the Daily Active Users tab.
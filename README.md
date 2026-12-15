# Customer Feedback Analysis and Automated Response

## What this project does
1. Loads a clothing review dataset (Kaggle: "Women's E-Commerce Clothing Reviews") and cleans it.
2. Finds the bad reviews (1 or 2 stars) and the most common complaint words.
3. Uses Google Gemini AI to write apology emails for the 3 worst reviews.

## How I cleaned the data
- Removed the extra column `Unnamed: 0`.
- Removed rows that have no review text.
- Filled missing titles with empty text.
- Removed duplicate rows.
- Made the text lowercase, changed "n't" to " not", removed special characters and numbers, and removed extra spaces. The clean text is saved in a new column, and the original text is kept for the AI.

## My rules
- **Critical review:** Rating is 1 or 2.
- **Common words (exploration):** I split all critical reviews into words, removed very common words (like "the", "and") and product words (like "dress"), then counted the rest with `Counter`.
- **Complaint keywords:** some common words (like "love", "cute") are not complaints, so I made a list of words that clearly describe a problem (size, quality, returns). The function `find_complaint_keywords()` counts how many critical reviews mention each one, using `Counter`.
- **3 reviews for the AI:** 1-star reviews only. I picked the 3 longest, because they have the most detail.

## Gen AI
- Model: Google Gemini `gemini-3-flash-preview` (through the `google-genai` library).
- The AI acts as a customer support agent and writes a short apology email that mentions the customer's specific problems and suggests a return, refund or exchange. It is told not to make up names, order numbers or other facts.
- If the model is no longer available, change the model name in the `write_email` function to a current one from the Gemini docs.

## How to get a Gemini API key
1. Go to https://aistudio.google.com/app/apikey and sign in with a Google account.
2. Click **Create API key** (choose the default project if asked).
3. Click the **copy icon** next to the new key.

**Keep your key private.** Do not write it in the notebook, the README, or any file you submit or share. The notebook asks for it when it runs and keeps it hidden.

## How to run
1. Open `Customer_Feedback_Analysis_and_Automated_Response.ipynb` in Google Colab.
2. Upload the CSV file in the Files panel on the left.
3. Click **Runtime > Run all**.
4. When a box appears (Step 6), click inside it, paste your key with Ctrl+V and press Enter.
5. The notebook then automatically sends the 3 selected reviews to Gemini and prints an AI-generated apology email under each review in Step 6.

## If you get "API key not valid"
- The key was not copied fully, had extra spaces, or something else was pasted. Copy it again with the copy icon and rerun the API key cell.
- If it still fails, delete the key in AI Studio, create a new one and try again.

## Results
- 23,486 reviews loaded; 22,640 left after removing rows with no review text and duplicates.
- 2,370 critical reviews (1 or 2 stars), about 10.5% of the cleaned data.
- Gemini drafted personalised apology emails for the 3 longest 1-star reviews.

**Recommendation:** answer critical reviews faster with AI-drafted replies that a support agent checks before sending.

## Data
Women's E-Commerce Clothing Reviews (Kaggle), real anonymised customer reviews. The CSV is included in this repo.

## Author
**S P Chandan Kandikattu** - [LinkedIn](https://www.linkedin.com/in/chandan-kandikattu/) | [GitHub](https://github.com/spchandankandikattu)

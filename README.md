 # SEC Filing Agent

I created this Python-based SEC agent to help interns, beginner investors, and anyone learning about investing get started using code on their journey. I personally use this tool in my own investing journey as well. Please read this README to understand why certain data is pulled and how the output works.

How It Works: EDGAR

*💸 (Electronic Data Gathering, Analysis, and Retrieval) is the SEC system that makes pulling public filing data possible. You can learn more about how it works on the official SEC website.

👇 Verifying Data & Industry Differences

I include both the ID and the URL so it is easy to verify the numbers—especially since report values and line items differ depending on the industry. Always double-check the source!

<img width="326" height="196" alt="2DB36904-BF0C-4B25-8F69-5B1767F3B352_4_5005_c" src="https://github.com/user-attachments/assets/22e7f6ba-c6bf-4619-93c2-271865257b7f" />

🤓 Handling `NaN` Values

I have dedicated logic in the code just for handling `NaN` (missing or not-a-number) values. Always check how missing fields are handled before drawing conclusions!

💸 Example

<img width="616" height="182" alt="D02C2FBD-DF8E-41AC-A9EF-0D8FDDF4F4E1_4_5005_c" src="https://github.com/user-attachments/assets/9e7afa51-12e1-44be-8c3a-cda1d121be66" />

👩🏾‍💻 Looking Up a 10-K via URL

If you look up the 10-K filing directly via its URL, you will see it's there, just not under the title where the document has Gross Profit :

<img width="1562" height="152" alt="FAA7DBD6-78BC-4D1E-9DEE-FC6C554E7136_4_5005_c" src="https://github.com/user-attachments/assets/6c189aa4-eaf4-4f94-993c-7f6689ab1d61" />




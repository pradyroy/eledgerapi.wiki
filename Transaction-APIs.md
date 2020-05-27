### These are all Transaction APIs in this Project:
***
* `GET: http://localhost:8080/transaction/lenderId/{lenderId}`

   This GET API is used to get the transactions list using lenderId.

   **Request Parameter:**

   String: {lenderId}

   **Response Body:**
     > [
  {
    "balance": 0,
    "borrowId": "string",
    "createdDate": "2020-05-27T10:39:26.437Z",
    "lenderId": "string",
    "updatedDate": "2020-05-27T10:39:26.438Z",
    "walletId": 0
  }
]

***
* `GET: http://localhost:8080/transaction/lenderId/{lenderId}/borrowId/{borrowerId}`

   This GET API is used to get the transaction using lenderId and borrowId from database.

   **Request Parameter:**

   String: {lenderId}

   String: {borrowerId}

   **Response Body:**
  > {
       "balance": 0,
       "borrowId": "string",
       "createdDate": "2020-05-27T10:39:26.437Z",
       "lenderId": "string",
       "updatedDate": "2020-05-27T10:39:26.438Z",
       "walletId": 0
     }
   
***
* `GET: http://localhost:8080/transaction/transactions`

   This GET API is used to get the list of all wallets from Database.

   **Response Body:**
  > [
     {
       "balance": 0,
       "borrowId": "string",
       "createdDate": "2020-05-27T10:39:26.437Z",
       "lenderId": "string",
       "updatedDate": "2020-05-27T10:39:26.438Z",
       "walletId": 0
     }
    ]
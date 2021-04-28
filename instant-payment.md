curl --location --request POST 'http://10.150.200.116:7080/portalserver/services/rest/v1/payments/input/instant-payment?country=JOR' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Cookie: anonymousUserId=b3b4ddf7-d2ea-44df-924c-e346ce7ad508; JSESSIONID=ozhtsi4neuti14jhn7gqke9x3; userLanguage=en-US; BBXSRF=d3d468d1-a1fb-493c-b6d2-185cb6da158e; BBXSRF=dc6c2d81-eb3c-46b8-aeef-cdf200a162d8' \
--header 'X-BBXSRF: d3d468d1-a1fb-493c-b6d2-185cb6da158e' \
--data-raw '{
  "instructedAmount": {
    "currency": "JOR",
    "value": 850.5
  },
  "debtor": {
    "name": "John Doe",
    "address": "1 Park Street, NewYork",
    "isPrivate": true,
    "casRecordId": "CwYMBA4IBw",
    "alias": {
      "type": "MOBILE",
      "value": "+994515000000"
    },
    "account": {
      "IBAN": "JO42ABCJ0000000000233085564510"
    }
  },
  "creditor": {
    "name": "John Doe",
    "address": "1 Park Street, NewYork",
    "isPrivate": true,
    "alias": {
      "type": "MOBILE",
      "value": "+994515000000"
    },
    "account": {
      "IBAN": "JO42ABCJ0000000000233085564510"
    }
  },
  "debtorAgent": {
    "bic": "ABCJJOA0"
  },
  "creditorAgent": {
    "bic": "ABCJJOA0"
  },
  "transactionTypeCode": 11110,
  "purpose": 5814,
  "regulatoryReporting": "GOODS PURCHASE",
  "remittanceInformation": "remi info",
  "instructionForNextAgent": "sender to receiver information",
  "merchantQRDetails": {
    "GUID": "JOQR",
    "verificationCode": "a18827fccd22bf97856758902a32401bdc63ac88c191ff75ed8f2592623bee33",
    "merchantData": {
      "merchantCategoryCode": "MCC",
      "merchantId": "Merchant ID",
      "merchantName": "Jack Smith",
      "merchantCity": "New York",
      "merchantLocation": "location",
      "countryCode": "JO",
      "storeLabel": "ABC DEF",
      "terminalLabel": "092018092"
    },
    "paymentData": {
      "billNumber": "B0001",
      "referenceLabel": "REFID",
      "convenienceIndicator": "01",
      "convenienceFeeFixedAmount": "string",
      "convenienceFeePercentage": "string",
      "dateTime": "2018-12-10T12:04:02Z"
    },
    "customerData": {
      "mobileNumber": 51234567,
      "loyaltyNumber": "Loyalty Number",
      "customerLabel": "CONSUMERID"
    }
  }
}'
# Database Schema

## User
* username varchar pkey

## Expense
* id pkey
* category varchar
* name? varchar
* value Int
* user varchar fkey
* createdAt Time
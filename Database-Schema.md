# Database Schema

## User
* username varchar pkey

## Expense
* id pkey
* category varchar
* name? Int (fkey)
* value Int
* user Int fkey
* createdAt Time
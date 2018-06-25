# Database Schema

## User
* username varchar pkey

## Category
* name pkey

## Expense
* id pkey
* category name fkey
* name? varchar
* value Int
* user varchar fkey
* createdAt Time

# MongoDB Setup and Beginner Practice (Windows)

A simple, step-by-step guide to installing MongoDB on Windows and practising basic MongoDB commands using CMD and MongoDB Shell (`mongosh`).

---

## 1. What is MongoDB?

MongoDB is a **NoSQL, document-oriented database**.

- SQL databases commonly store data in tables, rows and columns.
- MongoDB stores data in **collections** and **documents**.
- A MongoDB document looks similar to a JSON object.
- MongoDB stores documents internally in BSON format.

### SQL vs MongoDB

| SQL | MongoDB |
|---|---|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| SQL query | MongoDB query |

---

## 2. My Installation Details

The following setup was completed on this Windows PC:

| Component | Installed version / status |
|---|---|
| Windows | Windows 10.0.26300.10253 |
| MongoDB Community Server | 9.0.9 |
| MongoDB Shell (`mongosh`) | 2.14.4 |
| MongoDB Windows Service | Running |
| Local MongoDB address | `127.0.0.1:27017` |

> Note: The MongoDB Server and MongoDB Shell are separate programs. `mongod` runs the database server; `mongosh` is the command-line shell used to connect to and work with the server.

---

## 3. Install MongoDB Using CMD / Winget

Open **Command Prompt as Administrator** for installation.

### Step 1: Check Winget

```cmd
winget --version
```

Example output:

```text
v1.30.320
```

### Step 2: Install MongoDB Server

```cmd
winget install --id MongoDB.Server --exact
```

The installed Server package in this setup was:

```text
MongoDB 9.0.9 2008R2Plus SSL (64 bit)
```

### Step 3: Install MongoDB Shell

```cmd
winget install --id MongoDB.Shell --exact
```

### Step 4: Check installed MongoDB packages

```cmd
winget list MongoDB
```

Example output:

```text
Name                                  Id             Version Source
--------------------------------------------------------------------
MongoDB 9.0.9 2008R2Plus SSL (64 bit) MongoDB.Server 9.0.9   winget
MongoDB Shell                         MongoDB.Shell  2.14.4  winget
```

---

## 4. Configure MongoDB PATH

If `mongod` is not recognized, Windows may not know where its executable is located.

### Step 1: Find `mongod.exe`

```cmd
where /r "C:\Program Files\MongoDB" mongod.exe
```

Example output:

```text
C:\Program Files\MongoDB\Server\9.0\bin\mongod.exe
```

### Step 2: Confirm the Server works

```cmd
"C:\Program Files\MongoDB\Server\9.0\bin\mongod.exe" --version
```

Example output:

```text
db version v9.0.9
```

### Step 3: Add MongoDB to PATH using Windows settings

1. Press `Win + R`.
2. Type `sysdm.cpl` and press Enter.
3. Open the **Advanced** tab.
4. Click **Environment Variables**.
5. Under **System variables**, select `Path` and click **Edit**.
6. Click **New**.
7. Add this folder:

```text
C:\Program Files\MongoDB\Server\9.0\bin
```

8. Click **OK** on all open windows.
9. Close and reopen Command Prompt.

**Important:** Avoid using `setx /M PATH "%PATH%;..."` to edit a long Windows PATH. It can truncate PATH values and requires administrator permissions.

### Step 4: Verify PATH

```cmd
mongod --version
mongosh --version
```

Example version details:

```text
db version v9.0.9
```

```text
2.14.4
```

---

## 5. Check the MongoDB Windows Service

Run this in **CMD**:

```cmd
sc query MongoDB
```

Example output:

```text
SERVICE_NAME: MongoDB
        TYPE               : 10  WIN32_OWN_PROCESS
        STATE              : 4  RUNNING
        WIN32_EXIT_CODE    : 0  (0x0)
```

- `RUNNING` means the MongoDB service is running.
- `STOPPED` means the service is installed but not currently running.

To start the service (use Administrator CMD):

```cmd
net start MongoDB
```

To stop it (use Administrator CMD):

```cmd
net stop MongoDB
```

> `Get-Service *mongo*` is a PowerShell command, not a CMD command. In CMD, use `sc query MongoDB`.

---

## 6. Connect to MongoDB

Open a new CMD window and run:

```cmd
mongosh
```

Example connection output:

```text
Connecting to: mongodb://127.0.0.1:27017/
Using MongoDB: 9.0.9
Using Mongosh: 2.14.4
```

If you see a prompt such as `test>`, you are connected to MongoDB.

### About the access-control warning

During setup, MongoDB displayed:

```text
Access control is not enabled for the database.
Read and write access to data and configuration is unrestricted
```

This means authentication is not enabled. It may be acceptable for a local learning setup, but do not expose this database to other computers or the public internet without configuring authentication and network security.

---

# MongoDB Practical Commands

Run the following database commands **inside `mongosh`**, not directly in ordinary CMD.

## 7. Select or Create a Database

```javascript
// Select the database named testMongo.
// MongoDB creates it when data is first stored in it.
use testMongo
```

Example output:

```text
switched to db testMongo
```

**Important:** `use testMongo` selects the database. It does not necessarily create a physical database immediately. MongoDB normally stores it after you add data.

## 8. Create a Collection

```javascript
// Create a collection named shop.
db.createCollection("shop")
```

Example output:

```javascript
{ ok: 1 }
```

A **collection** is a group of documents, similar to a table in a relational database.

## 9. Insert One Document

```javascript
// Insert one document into the shop collection.
db.shop.insertOne({
    name: "Shuvo",
    product: "Laptop",
    price: 50000,
    city: "Vadodara"
})
```

Example output:

```javascript
{
  acknowledged: true,
  insertedId: ObjectId("...")
}
```

- `acknowledged: true` means MongoDB accepted the insert.
- `insertedId` is the unique ID assigned to the new document.

## 10. Insert a Nested Document with an Array

This is the practice task using the `Doom` collection.

```javascript
// Insert one customer document into the Doom collection.
// The products field contains an array of product objects.
db.Doom.insertOne({
  name: "Shivanshu",
  id: 101,
  products: [
    { p1: "Laptop",  price: 100000, color: "Silver" },
    { p2: "Mobile",  price: 50000,  color: "Black" },
    { p3: "Tab",     price: 62000,  color: "Blue" },
    { p4: "Speaker", price: 10000,  color: "White" }
  ]
})
```

Example output:

```javascript
{
  acknowledged: true,
  insertedId: ObjectId("...")
}
```

**Easy explanation:**

- `Doom` is the collection name.
- `name` stores the customer's name.
- `id` stores the customer's ID.
- `products` is an array.
- Each `{ ... }` inside `products` is a separate product object.
- Each product object stores a product name, price and colour.

> In this example, `p1`, `p2`, `p3` and `p4` are field names. The product names are their values. A more consistent design for future projects is shown below:

```javascript
// A cleaner structure: every product uses the same field names.
db.Doom.insertOne({
  name: "Shivanshu",
  id: 101,
  products: [
    { name: "Laptop",  price: 100000, color: "Silver" },
    { name: "Mobile",  price: 50000,  color: "Black" },
    { name: "Tab",     price: 62000,  color: "Blue" },
    { name: "Speaker", price: 10000,  color: "White" }
  ]
})
```

Use only one of the two insert examples if you want to avoid inserting the same customer twice.

## 11. View Documents

```javascript
// Show all documents in the Doom collection.
db.Doom.find()
```

```javascript
// Show documents in a more readable, formatted style.
db.Doom.find().pretty()
```

```javascript
// Find only the document where the name is Shivanshu.
db.Doom.find({ name: "Shivanshu" })
```

Example shape of the result:

```javascript
{
  _id: ObjectId("..."),
  name: "Shivanshu",
  id: 101,
  products: [
    { p1: "Laptop", price: 100000, color: "Silver" },
    { p2: "Mobile", price: 50000, color: "Black" },
    { p3: "Tab", price: 62000, color: "Blue" },
    { p4: "Speaker", price: 10000, color: "White" }
  ]
}
```

The actual `_id` value is generated by MongoDB, so it will be different on your computer.

## 12. Useful Database Commands

```javascript
// Show all databases that contain stored data.
show dbs

// Show the currently selected database.
db

// Show collections in the current database.
show collections

// Count documents in the Doom collection.
db.Doom.countDocuments()

// Find documents where the customer's ID is 101.
db.Doom.find({ id: 101 })
```

## 13. Update a Document

```javascript
// Change the customer's name from Shivanshu to Shuvo.
db.Doom.updateOne(
  { id: 101 },
  { $set: { name: "Shuvo" } }
)
```

Example output:

```javascript
{
  acknowledged: true,
  matchedCount: 1,
  modifiedCount: 1
}
```

- `matchedCount` is the number of documents matching the filter.
- `modifiedCount` is the number of documents changed.

## 14. Delete a Document

```javascript
// Delete the document whose ID is 101.
db.Doom.deleteOne({ id: 101 })
```

Example output:

```javascript
{
  acknowledged: true,
  deletedCount: 1
}
```

**Warning:** `deleteOne()` permanently removes the matching document. Practise with sample data.

## 15. Exit MongoDB Shell

```javascript
// Exit mongosh and return to CMD.
exit
```

---

## 16. Quick Command Cheat Sheet

| Command | Purpose |
|---|---|
| `mongod --version` | Check MongoDB Server version |
| `mongosh --version` | Check Shell version |
| `sc query MongoDB` | Check Windows service |
| `mongosh` | Connect to MongoDB |
| `show dbs` | List databases |
| `use testMongo` | Select a database |
| `show collections` | List collections |
| `db.createCollection("shop")` | Create a collection |
| `db.shop.insertOne({...})` | Insert one document |
| `db.shop.find()` | Find documents |
| `db.shop.find({ product: { $regex: "top" } })` | Find products whose names contain `top` |
| `db.shop.updateOne(...)` | Update one document |
| `db.shop.deleteOne(...)` | Delete one document |
| `exit` | Exit the shell |

---

## 17. Important Notes

1. Use **CMD** for Windows commands such as `winget`, `sc query` and `net start`.
2. Use **mongosh** for MongoDB commands such as `use`, `db.createCollection()` and `insertOne()`.
3. A database is stored after data is written to it; selecting it alone does not guarantee it appears in `show dbs`.
4. MongoDB automatically creates an `_id` field if you do not provide one.
5. Keep MongoDB local and secure. Configure authentication before allowing access from other machines or the internet.
6. Comments beginning with `//` explain the code. They are not executed as database commands.

**End of beginner setup and practice guide.**

---

## 18. Check Whether a Field Exists: `$exists`

The `$exists` operator checks whether a field is present in a document.

### Example 1: Find documents that have a `products` field

```javascript
// Find documents where the products field exists.
db.Doom.find({
  products: { $exists: true }
})
```

This should find the Shivanshu document because it contains the `products` field.

### Example 2: Find documents that do not have an `email` field

```javascript
// Find documents where the email field is missing.
db.Doom.find({
  email: { $exists: false }
})
```

This finds documents that do not contain an `email` field.

**Remember:** `$exists: true` checks whether the field is present. A field whose value is `null` still exists.

---

## 19. Check a Field's Data Type: `$type`

The `$type` operator finds documents where a field has a particular BSON data type.

### Example 1: Find documents where `name` is a string

```javascript
// Find documents where the name field contains a string value.
db.Doom.find({
  name: { $type: "string" }
})
```

This should find the Shivanshu document because `name` is stored as text.

### Example 2: Find documents where `id` is a number

```javascript
// Find documents where the id field contains a numeric value.
db.Doom.find({
  id: { $type: "number" }
})
```

This should find the Shivanshu document because `id` is stored as the number `101`.

### More useful `$type` examples

```javascript
// Find documents where products is an array.
db.Doom.find({ products: { $type: "array" } })

// Find documents where _id is an ObjectId.
db.Doom.find({ _id: { $type: "objectId" } })
```

### Common `$type` names

| Type name | Example value |
|---|---|
| `"string"` | `"Shuvo"` |
| `"number"` | `101` or `99.5` |
| `"bool"` | `true` |
| `"array"` | `["Laptop", "Mobile"]` |
| `"object"` | `{ name: "Shuvo" }` |
| `"date"` | `new Date()` |
| `"objectId"` | `ObjectId("...")` |

**Difference:** `$exists` checks whether a field is present. `$type` checks the data type stored in that field.

---

## 20. Search Text with Regular Expressions (`$regex`)

A **regular expression** (regex) is a pattern for matching text. Use MongoDB's `$regex` operator when you remember only part of a name or want to find values that start or end with certain letters.

The examples use the `shop` document from section 9, where `product` is `"Laptop"` and `city` is `"Vadodara"`.

### Example 1: Find a product by part of its name

```javascript
// Look for the exact product name "top".
db.shop.find({ product: "top" })

// Look for "top" anywhere in the product name.
db.shop.find({ product: { $regex: "top" } })
```

The first query skips `"Laptop"` because it checks the whole value. The second finds it because the last three letters are `top`.

### Example 2: Ignore uppercase and lowercase differences

```javascript
db.shop.find({
  product: { $regex: "lap", $options: "i" }
})
```

Regex searches are case-sensitive by default. The `i` option lets lowercase `lap` match the capitalized `Lap` in `"Laptop"`.

### Example 3: Match the beginning or end of a city name

```javascript
// Find cities that start with "Vad".
db.shop.find({ city: { $regex: "^Vad" } })

// Find cities that end with "ara".
db.shop.find({ city: { $regex: "ara$" } })
```

Both queries match `"Vadodara"`. Place `^` before the text to match the beginning and `$` after it to match the end.

**Try it:** Change `"ara$"` to `"^ara"` and run the query again. Does it still find `"Vadodara"`? The city ends with `ara` and starts with `Vad`, so this time the sample document won't match.

See the [MongoDB `$regex` reference](https://www.mongodb.com/docs/manual/reference/operator/query/regex/) for more patterns and options.

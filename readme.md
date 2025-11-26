1/ Create database "contact"
![Create database](image.png)
2/ Create table listcontact
![Create table listcontact](image-1.png)
3/ Insert data into table listcontact
![Insert data into table listcontact](image-2.png)
4/ Select data from table listcontact
![Select data from table listcontact](image-3.png)
5/display listcontact by id
![alt text](image-4.png)
6/Display contacts with age > 18
![alt text](image-5.png)

7/ db.contactlist.find({
  age: { $gt: 18 },
  $or: [
    { first_name: { $regex: "ah", $options: "i" } },
    { last_name: { $regex: "ah", $options: "i" } }
  ]
})

8/ db.contactlist.updateOne(
  { last_name: "Kefi", first_name: "Seif" },
  { $set: { first_name: "Anis" } }
)

9/db.contactlist.deleteMany({ age: { $lt: 5 } })

10/ db.contactlist.find()

In this page you will learn how to export the model you have designed as a Mongo Schema and apply it in your MongoDB instance.

- The model that will be used for this guide will contain a single collection, `User`.

  ![user-collection](https://github.com/Lemoncode/mongo-modeler/assets/33926302/ecbd79b9-5fc2-4c63-b91f-9b367ca520bb)

- In order to export the Mongo Schema, click 'Export' button in the toolbar. The modal shown below will prompt, where you have to select 'Mongo Schema' option.

  ![image](https://github.com/Lemoncode/mongo-modeler/assets/33926302/1b95b5b8-ba8f-4c1d-a96d-7d8c4207b915)

- In this case, the content of the generated file will this. Please copy the content to your clipboard.

  ```js
  db.createCollection("User", {
    validator: {
      $jsonSchema: {
        bsonType: "object",
        title: "User",
        required: ["_id", "name", "address"],
        properties: {
          "_id": { bsonType: "objectId" },
	  "name": { bsonType: "object", title: "name", properties: { "firstName": { bsonType: "string" }, "lastName": { bsonType: "string" }, }, },
	  "address": { bsonType: "string" },
	  "emails": { bsonType: "array", items: { bsonType: "string" } },
        },
      },
    },
  });
  ```

- Now, let's go to our MongoDB instance. Open MongoDB shell, `mongosh`, create a new database, paste the contents of your clipboard and press enter. After this, the model designed will be created in the database.

  ![image](https://github.com/Lemoncode/mongo-modeler/assets/33926302/888ca1aa-6d4b-40d3-b582-3b12f67d3b15)

- In MongoDB Compass we can check the new collection and its schema.

  ![image](https://github.com/Lemoncode/mongo-modeler/assets/33926302/aa52be7f-76c6-4a13-8e50-75471d221982)

- Let's create a new document. If the document fails the validation, it will not be created.

  ![image](https://github.com/Lemoncode/mongo-modeler/assets/33926302/fcc8a4d6-d6f5-4291-a291-a4c1e99e8586)

- If the document follows the designed schema, it will be created

 ![image](https://github.com/Lemoncode/mongo-modeler/assets/33926302/63eafee2-d2f2-4a9d-9bd5-574640a59657)

 ![image](https://github.com/Lemoncode/mongo-modeler/assets/33926302/b099bb31-c72a-4ee9-8060-c5db402cedde)






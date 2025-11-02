1. tutorial link:
   https://youtu.be/BNYwj0ZvU1U?si=R36Be1x7O74SjAYw

   git clone https://github.com/machadop1407/fullstack-graphql-crud-tutorial.git

   node -v
   v22.15.1

2. cmd:
   cd server
   npm init --yes \&\& npm pkg set type="module"
   npm install @apollo/server graphql
   node server.js
   
3. http://localhost:4000/:
   query GetUsers {
     getUsers {
       age
       name
     }
   }
   
4. cmd:
   cd ../client
   npx create-vite
   React
   JavaScript
   cd vite-project
   npm install
   npm run dev
   npm install @apollo/client graphql
   
5. error for cannot find class in "apollo/client
   change "@apollo/client": "^4.0.7" to "@apollo/client": "^3.10.4" in package.json
   delete node\_modules folder and package-lock.json
   run "npm install", "npm run dev"

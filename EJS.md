# Getting Started
* `npm init`
* `npm install express cors ejs body-parser`
* `app.use(bodyparser())`
* set view engine to ejs

# Inject values
* create variables/object within the app.get -> response.render
* inject into index by using `<%= *variable name* %>`

# Iterate over arrays
* create array within the response.render inside app.get
* in .ejs file use:
   ```
     <% for(var i in array) { %>
         <%= i.name %>
     <% } %>
   ```
# 


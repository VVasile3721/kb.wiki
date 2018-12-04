# General
## MVC
- Model - View - Controller
  - `/routes`

    ```javascript
    users/profile/:id = Users.getProfile(id)
    ```
  - `/controllers`

    ```javascript
    class Users{
        function getProfile(id){
            profile = this.UserModel.getProfile(id)
            renderView('users/profile', profile)
    }
    ```
  - `/models`

    ```javascript
    class UserModel{
        function getProfile(id){
            data = this.db.get('SELECT * FROM users WHERE id = id')
            return data;
    }
    ```
  - `/views`
    - `/users`
      - `/profile`

        ```html
        <h1>{{profile.name}}</h1>
        <ul>
            <li>Email: {{profile.email}}</li>
            <li>Phone: {{profile.phone}}</li>
        </ul>
        ```
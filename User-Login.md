### Example

```
User user = new User();
                user.setPassword(password);
                user.setUsername(username);

                Cloud.login(user, new LoginListener() {
                    @Override
                    public void success(User user) {
                        // the user is authenticated and user data are stored on the user object
                    }

                    @Override
                    public void error(String error) {
                        // an error occurred
                    }
                });
```


           
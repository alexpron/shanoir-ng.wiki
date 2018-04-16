1 webpack.dev.js
```yml
KEYCLOAK_BASE_URL: 'http://localhost:8080/auth',
LOGOUT_REDIRECT_URL: 'http://localhost:8083/shanoir-ng/index.html',
...
devServer: {
    historyApiFallback: true,
    stats: 'minimal',
    port: 8083
}
```
2 url of keycloak.js
```http://localhost:8080/auth/js/keycloak.js```
* Must be configured in index.html as a ```<script>``` tag
* In the future, there will probably be an angular cli file where this configuration will be deported


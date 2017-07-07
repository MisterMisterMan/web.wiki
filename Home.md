First of all we need to create a package.json to manage all our dependencies in one folder named node_modules.
It is required to have nodejs and npm installed already.
Hint: If your a using a proxy, add the following settings (replace default) to npm `npm config set proxy http://user:pw@proxy.address.com:8080/`

To managing all dependencies within the application we are going to use angular-cli.
1. `npm install -g @angular/cli`
2. `ng new project-name`
3. `cd project-name`
4. `npm install`
5. `ng serve`

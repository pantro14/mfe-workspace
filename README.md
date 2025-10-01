# MfeWorkspace

Project to test Angular Native Federation. it consists of a host app named: "shell" and a remote app named: "orders".
the shell will load the orders by means of lazy loading component routing.

## Start the projects:

Run the commands

```
ng serve orders --port 4201
ng serve shell --port 4200
```

You can check the host app by using:

```
http://localhost:4201/remoteEntry.json
```

## Steps to create this project:

```
#1. Create the angular workspace
ng new mfe-workspace --create-application=false
#2. install native federation
npm install @angular-architects/native-federation --save-dev
#3. create and init the shell app
ng generate application shell --routing --style=scss
ng g @angular-architects/native-federation:init --project shell --port 4200 --type dynamic-host
#4. create and init the host app
ng generate application orders --routing --style=scss
ng g @angular-architects/native-federation:init --project orders --port 4201 --type remote
```

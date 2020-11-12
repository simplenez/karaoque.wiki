# Getting started

## Initial setup
You need to have node and npm installed.  Consider using nvm to manage the different versions of node. 

Clone the project directory. From the command prompt be in the project path and run the following - 

Run `npm ci` to install from package-lock.json (faster).  Or run 'npm i' to install from package.json.

## Development server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The app will automatically reload if you change any of the source files.

Note: For some reason if 'ng serve' doesn't work or is unrecognizable by command prompt - Run 'npm install -g @angular/cli'(installing angular cli) first. Close and reopen command prompt back and you should be able to run 'ng serve'.

To stop: press `Ctrl + c` then y.

## Code scaffolding

Run `ng g c components/component-name --flat -is --skipTests` to generate a new component. You can also use `ng g directive|pipe|service|class|guard|interface|enum|module`.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory. Use the `--prod` flag for a production build.

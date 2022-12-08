To Contribute go on and clone the project.

File directories:
- `./Electron/**/*` - is where we put all electron processes.
- `./FrontEndApp/**/*` - is a VueJs application for our render process.
- `./Modules/**/*` - is where we put all bible SQLite modules with a certain format.

To start the project in development you can run the command below. Every change you make on the `./Electron` directory will restart the electron to refresh the js files.
```bash
yarn start
```


To Test the app on your local you can run the following:
```bash
yarn app:build:nightly 
```
make sure you are running the nightly build so that it will not override some stuff on your official believer's sword on your computer. It was named nightly because naming the same name as the official app on your computer will override some data.


After making a change make you can create a Pull Request(PR) to review the changes you made.
Things I do before merging to the main branch:
- [ ] review code for best practices and anomaly checks.
- [ ] test the code by actually building it and trying it out.
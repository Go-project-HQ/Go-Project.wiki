#Installation
##Install the necessary technologies: 

Download and install the latest version of Go: https://golang.org/dl/<br>
Download node from here: https://nodejs.org/en/download/

NodeJS V 6.9.1 LTS or greater is required.<br>
Git is also required for cloning and getting packages in Go.

##Get the project folder with source code:

Either download zip or git clone the repository using the https url

URL: https://github.com/Go-project-HQ/Go-Project.git

##Set your go path: 

####For Linux Run:
```
export GOPATH=$HOME/path/to/project
```
####For Windows Run:
```
set GOPATH=c:\path\to\project
```
##Install necessary dependencies:

With GOPATH set, in a terminal or CMD with Git enabled, run:
```
go get github.com/rhinoman/couchdb-go
```

##Setup Angular 2
You need to install node_modules for the Angular 2 app and compile the Typescript.

Navigate to bin/angular folder in project folder:

####If on Windows, run the following commands in NodeJS cmd

#####To install the required packages Run:
```
npm install
```
#####To compile the Typescript Run:
```
npm start
```

Compiling the Typescript will run the Angular app in the browser in development mode. Close this window as it is being served on the wrong port.

In very small number of cases on Windows, command "npm start" fails. If this happens, you need to manually install the following npm packages:

```
npm install -g concurrently
```
```
npm install -g lite-server 
```
```
npm install -g typescript
```

##Compile and Run Go Server:
####Navigate to bin directory in Project directory:

Build main.go into bin from src/main.

#####Run the following command from bin directory:

```
go build ../src/main/main.go
```

#####Run the compiled binary file called main in the bin directory:

####On Windows Run:
```
main.exe
```
####On Linux Run:
```
./main
```
(Now server is running)

##Use Web App
In your browser navigate to localhost:8080

Webpage should now load from Go server
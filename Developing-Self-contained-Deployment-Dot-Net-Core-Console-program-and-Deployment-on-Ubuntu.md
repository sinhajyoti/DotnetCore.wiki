# Pre-requisites:
Ensure that you have dotnet core SDK installed. If not, then refer [Install CORE SDK](https://www.microsoft.com/net/core#windowscmd)
# Create the sample console application using Dotnet Core CLI
### Step 1: create a sample console app
Create a folder called CoreConsole2 and open command prompt (make sure to change in to that directory)  
run `dotnet new -t console`

**Note:** Working sample code base with `publish` information is available at [my repository](https://github.com/sinhajyoti/DotnetCore)  

### Step 2: Edit the Project.json file:
   **Before edit:**  
                `{`  
 `"version": "1.0.0-*",`  
 `"buildOptions":`   
   `{`  
  `"debugType": "portable",`    
    `"emitEntryPoint": true`  
   `},`  
  `"dependencies": {},`  
  `"frameworks": {`  
    `"netcoreapp1.1": {`  
      `"dependencies": {`  
        `"Microsoft.NETCore.App": {`  
            `"type": "platform",`  
            `"version": "1.1.0"`  
        `}`  
      `},`  
      `"imports": "dnxcore50"`   
   `}`  
  `}`  
`}`  

**After edit:**  

`{`  
  `"version": "1.0.0-*",`  
  `"buildOptions": {`  
   `"debugType": "portable",`  
    `"emitEntryPoint": true` 
  `},`  
  `"dependencies": {},`  
  `"frameworks": {`  
    `"netcoreapp1.1": {`  
      `"dependencies": {`  
        `"Microsoft.NETCore.App": {`  
          `"version": "1.1.0"`  
        `}`  
      `},`  
      `"imports": "dnxcore50"`  
    `}`  
  `},`  
  `"runtimes":{`  
  `"win7-x64":{},`  
  `"ubuntu.16.04-x64":{}`  
  `}`  
`}` 

Pay attention to the added section of `runtimes` in *after edit* version to support target host OS. Also, in *after edit* version of project.json file, Microsoft.NETCore.App does not contain `Platform` information anymore to make sure dependencies are added as self-contained deploy NOT platform specific deploy.  

### Step 3: Restore all the dependencies
run `dotnet restore`

`dotnet restore` should fetch all the dependencies required for 1.)Windows 7 deployment and 2.) Ubuntu 16.04 deployment

### Step 4: Build and run the application  

run `dotnet build`  

run `dotnet run`  

It shall show "Hello World" as output on console. That verifies that it works well on Windows OS. Let's publish the code...

# Deploy the Core Console App on Ubuntu 16.04
### Step 1: Publish the build  

run `dotnet publish --configuration Release --runtime ubuntu-16.04-x64`  

The `dotnet publish` command shall create a new folder for each `<<runtime>>` under `bin\release\netcoreapp1.1` folder. For example, after the completion of publish command, you shall see a new folder created for `ubuntu-16.04-x64`.  
You can find a publish folder under this new `<<runtime>>` folder.

### Step 2: Deploy the build on Ubuntu 16.04
Ensure that you have Ubuntu VM or Server already created for you. Copy the `Publish` folder from your repository on to the Ubuntu server.  

### Step 3: Grant the required execute permission  
On Ubuntu, there might be a problem while executing the console app, if it does not have required executable permission on file. On ubuntu machine, locate the CoreConsole2 file(with absolutely no extension) in your `publish` folder  

run `$ sudo chmod +x CoreConsole2`  

### Step 4: Run the console app
Simply locate the `Coreconsole2` and drag it over to `$` prompt, you should be all greeted with **"Hello World"**  

run `$ <path to publish folder>CoreConsole2`  

Cheers!!!  


 


 

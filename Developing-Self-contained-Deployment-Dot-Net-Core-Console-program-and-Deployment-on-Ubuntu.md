# Prerequisites:
Ensure that you have dotnet core SDK installed. If not, then refer [Install CORE SDK](https://www.microsoft.com/net/core#windowscmd)
# Create the sample console application using Dotnet CLI
### Step 1: create a sample console app
run **dotnet new -t console**
### Step 2: Edit the Project.json file as following:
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
 

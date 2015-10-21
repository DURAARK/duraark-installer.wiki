The first step when using the [WorkbenchUI](https://github.com/duraark/workbench-ui) to integrate DURAARK's functionality into a workflow is to upload the files you want to work with to the system. This is done in

1. Upload file(s)
2. Create a new session
3. Associate the uploaded files with the created session

To perform these steps we provide a REST interface. The following description is a reference example on how to use this REST interface. We showcase the procedure with the ```curl``` command line application (with most Linux users will recognize) and the graphical ```Postman``` application, which you can easily use on Windows (on Linux, too) to reproduce the next steps. The example with the two applications should give enought insight in the process to adapt it to your favorite REST tool or programming language of choice. All major programming languages provide the possibility to communicate with a REST API.

### Step 1 - Upload file(s)

```curl -i -F file=@/tmp/Nygade_Scan1005-1006.ifc http://localhost/api/v0.7/sessions/uploads/upload```

### Step 2 - Create a new session

```curl -H "Content-Type: application/json" -X POST -d '{"label":"CURL","address":"CURL street 21","description":"test"}' http://localhost/api/v0.7/sessions/sessions```

### Step 3 - Associate the uploaded files with the created session

```curl -H "Content-Type: application/json" -X POST -d '{"sessionId": 3, "files":[{"path":"/duraark-storage/uploads/upload-a83b055b-4d3e-4906-bcff-0abac0928a45/Nygade_Scan1005-1006.ifc"}]}' http://localhost/api/v0.7/sessions/sessions/addFilesToSession```
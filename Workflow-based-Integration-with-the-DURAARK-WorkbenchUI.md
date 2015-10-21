The first step when using the [WorkbenchUI](https://github.com/duraark/workbench-ui) to integrate DURAARK's functionality into a workflow is to upload the files you want to work with to the system. This is done in

1. Upload file(s)
2. Create a new session
3. Associate the uploaded files with the created session

To perform these steps we provide a REST interface. The following description is a reference example on how to use this REST interface. We showcase the procedure with the ```curl``` command line application (with most Linux users will recognize) and the graphical ```Postman``` application, which you can easily use on Windows (on Linux, too) to reproduce the next steps. The ```curl``` executable can be installed via [this link on Windows](http://www.confusedbycode.com/curl/). For Linux use the package manager of your distribution to install it. The example with the two applications should give enought insight in the process to adapt it to your favorite REST tool or programming language of choice. All major programming languages provide the possibility to communicate with a REST API.

### Step 1 - Upload file(s)

In this example we are going to create a session with two files, a BIM model (Nygade_Scan1005-1006.ifc) and a corresponding point cloud scan (Nygade_Scan1005-1006.e57), which are both located in the ```C:\tmp``` folder. The corresponding ```curl``` command line to upload the files is:

```curl -F file=@C:\tmp\Nygade_Scan1005-1006.e57 -F file=@C:\tmp\Nygade_Scan1005-1006.ifc http://localhost/api/v0.7/sessions/uploads/upload```

A successful upload returns the following output:

```
{
  "files": [
    {
      "path": "/duraark-storage/uploads/upload-68b7dce7-060f-4303-acf0-198845996681/Nygade_Scan1005-1006.e57",
      "type": "e57",
      "size": 54495,
      "atime": "2015-10-21T11:44:42.534Z",
      "mtime": "2015-10-21T11:44:42.534Z",
      "ctime": "2015-10-21T11:44:42.534Z"
    },
    {
      "path": "/duraark-storage/uploads/upload-68b7dce7-060f-4303-acf0-198845996681/Nygade_Scan1005-1006.ifc",
      "type": "ifc-spf",
      "size": 54495,
      "atime": "2015-10-21T11:44:42.534Z",
      "mtime": "2015-10-21T11:44:42.534Z",
      "ctime": "2015-10-21T11:44:42.534Z"
    }
  ]
}
```

The output indicates that two files were uploaded to a certain ```path``` each. Metadata about the file like the ```size``` and the ```type``` are also returned.

If the upload command does not work you can get more information on what is going on when using the ```-i -v``` flag for the curl command like so:

```curl -i -v -F file=@C:\tmp\Nygade_Scan1005-1006.e57 -F file=@C:\tmp\Nygade_Scan1005-1006.ifc http://localhost/api/v0.7/sessions/uploads/upload```

The output of the command then includes more information useful for debugging.

### Step 2 - Create a new session

```curl -H "Content-Type: application/json" -X POST -d '{"label":"CURL","address":"CURL street 21","description":"test"}' http://localhost/api/v0.7/sessions/sessions```

### Step 3 - Associate the uploaded files with the created session

```curl -H "Content-Type: application/json" -X POST -d '{"sessionId": 3, "files":[{"path":"/duraark-storage/uploads/upload-a83b055b-4d3e-4906-bcff-0abac0928a45/Nygade_Scan1005-1006.ifc"}]}' http://localhost/api/v0.7/sessions/sessions/addFilesToSession```
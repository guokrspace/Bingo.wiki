## Routing
The core of the web service is [Gorrila Mux](http://www.gorillatoolkit.com). 

     // Register Routes
    Routes := mux.NewRouter()
    Routes.HandleFunc("/api/vproduct/{id:[0-9]+}", vproduct.RetrieveVProduct).Methods("GET")
    Routes.HandleFunc("/api/vproduct", vproduct.CreateVProduct).Methods("POST")

## FastCGI
* The Go code
    listener, _ := net.Listen("tcp", ":8080")
    //srv := new(FastCGIServer)
    fcgi.Serve(listener, Routes)
* The Nginx Configuration
    location ~ /api/(.*) {
        include         fastcgi.conf;
        fastcgi_pass    127.0.0.1:8080;
    }

## Handles of the request 
The trick thing is that the react webapp submit form data as JSON string in the body. So the handles is different from the conventional way of r.FormValue("key").

    body,err := ioutil.ReadAll(r.Body)

    if err != nil {
        ret.Status = -1
        fmt.Println(err.Error)
        goto ENDING
    }

    err = json.Unmarshal(body, &vproduct)
    if err != nil {
         ret.Status = -2
         fmt.Println(err.Error)
         goto ENDING
    }
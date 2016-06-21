## Routing
The core of the web service is [Gorrila Mux](http://www.gorillatoolkit.com). 

     // Register Routes
    Routes := mux.NewRouter()
    Routes.HandleFunc("/api/vproduct/{id:[0-9]+}", vproduct.RetrieveVProduct).Methods("GET")
    Routes.HandleFunc("/api/vproduct", vproduct.CreateVProduct).Methods("POST")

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
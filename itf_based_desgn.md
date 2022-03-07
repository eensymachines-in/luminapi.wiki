#### All the documentation related to the new ITF base design 
-------

No extension for `*mgo.Collection is required`

```go
type DevRegColl struct {
    *mgo.Collection
}

```

We have a callback function from the data query to the client code. Url handler will have the session and collection pointer. There in the same context the data query will be called and the error would be cascaded. 

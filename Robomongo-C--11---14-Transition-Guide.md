  

**1. `std::unique_ptr<T>` instead of `new/delete`:**

a. Use
    
        std::unique_ptr<DBClient> _dbclient;
instead of 
    
        DBClient* _dbclient;   // assuming this is an owning pointer (not a raw pointer)
     
b. Use
    
       DBClient* getClient() const { return _dbclient.get(); }  // C++11
    
instead of
          
       DBClient* getClient() const { return _dbclient; }        // before C++11
    

// todo ...

**2. New range-for: `for(auto const& name : _namesVector)`**

    
        for (auto const& database: _databases)
            database.clone(); 
        

instead of 

        for (QList<MongoDatabase *>::const_iterator it = _databases.begin(); it != _databases.end(); ++it)
            it->clone();

**3. `auto`**

`auto db = new Database;`

// todo

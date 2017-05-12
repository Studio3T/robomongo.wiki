
## C++11 Transition

With C++11 Major release, C++ is almost like a new language. Here are some of the C++11 features that we use for new code and we incrementally refactor our existing code with.  

### 1. Using smart pointer `std::unique_ptr<T>` instead of `T* (owning pointer)`:

**a) Principle**

        // C++11
        std::unique_ptr<DBClient> _dbclient {new DBClient};   // Automatically deleted (even in exception cases)

        // Before C++11
        DBClient* _dbclient = new DBClient;                   // Should be manually deleted by programmer 
                                                              // Possible memory leak when exception thrown
  
**b) Usage**

// C++11  

       DBClient* getClient() const { return _dbclient.get(); } 
    
// Before C++11
          
       DBClient* getClient() const { return _dbclient; }      
    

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

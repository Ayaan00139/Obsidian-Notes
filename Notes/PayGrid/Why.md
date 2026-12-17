# **Why Did We Implement The Balance This Way? :**
![[Pasted image 20261216055819.png|824]]

# **Why Do We Have Money In Cents:**
![[Pasted image 20261216060204.png|822]]

# **Why We Used Migrate?**
![[Pasted image 20261216072050.png|820]]
![[Pasted image 20261216072122.png|818]]
![[Pasted image 20261216072830.png|820]]

# **Why We Implemented Graceful Shutdown?**
![[Pasted image 20261216072216.png|817]]

# **Why `ReadHeaderTimeout: 5 * time.Second`  in http.Server?**
![[Pasted image 20261216072419.png|848]]

# **Why run `srv.ListenAndServe()` in a goroutine (`go func()`**
![[Pasted image 20261216072501.png|849]]

# **Why one database per service (`wallet`, `auth`, `transfer`) instead of one shared DB?**
![[Pasted image 20261216072531.png|857]]

# **Why double-entry ledger (`entries` table) instead of a single `balance` column?**
![[Pasted image 20261216072606.png]]

# **Why Postgres?** 
![[Pasted image 20261216073524.png]]
![[Pasted image 20261217023034.png]]  **==🔴So AUTO ROLLBACK if something goes wrong==**

# **Why manually index foreign keys in entries**

Question-> Why Did We Write These Lines...
![[Pasted image 20261216082255.png]]
Cause->
![[Pasted image 20261216082305.png|686]]

# **Why We Used SQLc? :**
![[Pasted image 20261217032901.png|779]]

# **Why we used `DEFERRABLE INITIALLY DEFERRED` in Postgres Triggers? :**
![[Pasted image 20261217041024.png|496]]
![[Pasted image 20261217041124.png|853]]

# **Why A connection Pool For Postgres? :**
![[Pasted image 20261217054212.png|856]]

# **Why `bigint` for `entries.id` instead of `uuid`?**
![[Pasted image 20261217062819.png]]

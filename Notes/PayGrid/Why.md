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

# ** Why inject `lookup` (`os.LookupEnv` vs. test map): **
![[Pasted image 20261219033547.png|860]]

# **Why collect `problems []string` instead of returning an error immediately?**
![[Pasted image 20261219033609.png|867]]

# **Why does `get()` call `strings.TrimSpace` and treat `""` as unset?**
![[Pasted image 20261219033638.png|875]]

# **Why is `Parse[T any]` a standalone generic function instead of a method?**
![[Pasted image 20261219033659.png]]

# **Why use `io.Writer` in `logging.New(w io.Writer, o Options)`**
![[Pasted image 20261219062428.png]]

# **Why use `logging.With(ctx, ...)` instead of `logger.With(...)` for `request_id`**
![[Pasted image 20261219062451.png]]

# **Why do `WithAttrs` and `WithGroup` exist on `contextHandler`?**
![[Pasted image 20261219062520.png]]

# **Why load & validate `Config` at startup instead of calling `os.Getenv()` everywhere?**
![[Pasted image 20261221085100.png|926]]

# **Why `WriteJSON` marshals into `[]byte` first instead of `json.NewEncoder(w).Encode(v)`**
![[Pasted image 20261221233357.png|968]]

# **Why `DecodeJSON` takes `dst any` (a pointer) instead of creating the struct inside?**
![[Pasted image 20261221233426.png|1033]]

# **Why `ValidationError.Err()` returns an explicit untyped `nil` when empty?**
![[Pasted image 20261221233506.png|1026]]

# **Why wrap with `%w` instead of `%v` in `fmt.Errorf`?**
![[Pasted image 20261221233528.png|1015]]

# **Why `mux.HandleFunc("/", httpx.NotFound)` instead of `http.NotFound` — and why it kills `405`?**
![[Pasted image 20261221233554.png|1013]]

# **Why `ErrorLog: slog.NewLogLogger(...)` + one `logger` per `cmd/<service>/main.go`**
![[Pasted image 20261221234249.png|1023]]
![[Pasted image 20261221234224.png|1023]]

# **WHY DOES A SYSTEM ACCOUNT RETURN "WALLET NOT FOUND"?:**
![[Pasted image 20261223232557.png|1052]]

# **WHY CHECK ((kind = 'wallet') = (owner_id IS NOT NULL))? :**
![[Pasted image 20261223232637.png|1059]]

# **WHY SWAP THE INDEX FOR (account_id, id)? :**
![[Pasted image 20261223232701.png|1093]]

# **WHY "ON CONFLICT ... DO NOTHING" IN THE SEED? :**
![[Pasted image 20261223232725.png|1082]]

# **Why keyset pagination instead of OFFSET? : **
![[Pasted image 20261224000222.png|1010]]

# **Why a Store layer when sqlc already generates the functions? :**
![[Pasted image 20261224163119.png|1017]]

# **Why fetch limit+1 entries? :**
![[Pasted image 20261224164308.png]]

# **Why split Handler and Service? :**
![[Pasted image 20261224174804.png|965]]

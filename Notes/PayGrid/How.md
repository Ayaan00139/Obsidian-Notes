# **How Sqlc Works:**
![[Pasted image 20261217033159.png|996]]

# **How Is A Canceled Request Handeled: **
![[Pasted image 20261217065503.png|1004]]

# **How Does Cursor Pagination (`id < @before_id`) Work?**
![[Pasted image 20261217065734.png|1007]]

# **How Are Atomic Ledger Transactions Handled? (`WithTx`)**
![[Pasted image 20261217065808.png|999]]

# **How Does The Transaction Flow Work? :**
![[Pasted image 20261216081352.png|913]]
![[Pasted image 20261216081448.png|913]]
![[Pasted image 20261216081508.png|914]]

# **How Does an Atomic (all or nothing) Transaction Work?: **
![[Pasted image 20261217073259.png|1027]]

# **How Does The Middle-ware Chain Work? :**
![[Pasted image 20261219014956.png|1054]]

# **How Does ENV Config Work? :**
![[Pasted image 20261219015137.png|956]]

# **How does logging works in our project? :**
![[Pasted image 20261219033418.png|1020]]

# **How Do we Find Specific Logs? :**
![[Pasted image 20261219043131.png|944]]

# **How does `contextHandler` make `slog` print tags from `ctx`?**
![[Pasted image 20261219062550.png|923]]

# **How Do Errors Work? :**
![[Pasted image 20261221092029.png|1038]]

## How `DecodeJSON` enforces strict input (`MaxBytesReader`, `DisallowUnknownFields`, `dec.Decode`(`&struct{}{}))`:
![[Pasted image 20261221234426.png|1033]]

# **How `AccessLog` spies on status codes (`statusRecorder` + `WriteHeader` + `Write`)**
![[Pasted image 20261221234457.png|1022]]

# **How `RequestID` + `AccessLog` + `Recover` work together in `httpx.Chain`**
![[Pasted image 20261221234526.png|1024]]

# **How does request data received from client reach the body? :**
![[Pasted image 20261223231943.png|1058]]


# **HOW DOES "make migrate-up" PICK WHAT TO RUN? :**
![[Pasted image 20261223232133.png|1078]]

# **HOW IS "ONE WALLET PER OWNER PER CURRENCY" ENFORCED?:**
![[Pasted image 20261223232518.png|1091]]

# **How does a handler return errors? :**
![[Pasted image 20261224174724.png|1087]]






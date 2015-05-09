## Client-Server Protocol

The server is designed with flexibility in mind.

### Login

Send `USER xxx username password`

### Invite a player

`INVT gametype username`

---Response: `INVT id gametype username`---

**Accept Invite:**

From server: `INVT id gametype username`

Send: `INVY id`

**Reject Invite:**

From server: `INVT id gametype username`

Send: `INVN id`


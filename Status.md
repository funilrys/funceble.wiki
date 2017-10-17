Here you can find pieces of information about the current returned status.

# ACTIVE

- `whois` let us read the date of expiration
- `nslookup` don't return `server can't find domain-name.me: NXDOMAIN`
- HTTP status code is one of the following `[100, 101, 200, 201, 202, 203, 204, 205, 206]`

# INACTIVE

- `whois` don't let us read the date of expiration

**AND**

- `nslookup` return `server can't find domain-name.me: NXDOMAIN`

# INVALID

- Domain extension has an invalid format or is unregistered in **[IANA](https://www.iana.org/domains/root/db) Root Zone Database**.

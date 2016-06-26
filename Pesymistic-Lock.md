pesymistic_upgrade[upgrade](https://gist.github.com/przodownikR1/9f4e6ff5960a99449a7efcd4023e551b)

source : Hibernate Recipes 2 edition


**LockMode.NONE:** This is the default lock mode. If an object is requested with this lock
mode, a READ lock is obtained if it is necessary to read the state from the database
instead of pulling it from a cache.
•	 **LockMode.READ**: In this lock mode, an object is read from the database. The object’s
version is checked, just as in memory.
•	 **LockMode.UPGRADE:** Objects loaded in this lock mode are materialized using an SQL
select ... for update. It is equivalent to LockModeType.READ in Java Persistence.
•	 **LockMode.UPGRADE_NOWAIT:** This lock mode attempts to obtain an upgrade lock using
an Oracle-style select for update nowait. Once obtained, the semantics of this
lock mode are the same as UPGRADE.
•	 **LockMode.FORCE:** This lock mode results in a forced version increment. It is
equivalent to LockModeType.Write in Java Persistence.
•	 **LockMode.WRITE:** A WRITE lock is obtained when an object is updated or inserted.
This lock mode is for internal use only and isn’t a valid mode for load() or lock().
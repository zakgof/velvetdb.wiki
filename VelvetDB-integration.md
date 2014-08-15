# Storage

VelvetDB does not provide storage means, but you can use existing persistence backends to integrate with persistence.

VelvetDB is designed to work on top of any key-value storage.
In turn, you can use key-value storage based on JDBC and work with any JDBC-compliant RDBMS.

Get a java.sql.Connection and get velvet instance like this:

IVelvet velvet = new Velvet(new GenericKvsVelvet(new SqlKvs(jdbcConnection)))

# Serialization

VelvetDB uses it's own serialization system by default, however users are able to use any serialization framework including Java serialization or Kryo.

#Caching

VelvetDB works on top of KVS with can be very efficient with caching like Memcached or EhCache.

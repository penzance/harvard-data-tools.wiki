The majority of the logic in the data pipeline is safe to run concurrently; multiple pipelines can be safely run against different different data sources at the same time. However we do need to globally synchronize on the identity step since the Redshift identity map table is common to all data sources. Thus, we must ensure that only one pipeline runs the following series of steps at a time:
* Unload the `pii.identity_map` from Redshift.
* Perform the IdentityMap and IdentityScrub operations, updating the contents of the identity map.
* Load the `pii.identity_map` table back into Redshift.

## Leases for Mutual Exclusion
Traditionally, access to a contested resource is performed using some form of locking; a thread attempts to acquire a lock, possibly waiting until that lock is released by another thread, after which it is guaranteed to be the only thread running a critical section of code. Once the thread exits the critical section it releases the lock, allowing another thread to acquire it.

In a distributed system this model is insufficient, since the process holding a lock may crash or become inaccessible before releasing the lock. Instead, we use a leasing model, where the lock data structure is extended with a timeout value, after which any other thread is free to acquire the lease. It is the responsibility of the thread that currently holds the lock to renew the lease periodically while it is still in use. As an optimization, a thread can also explicitly release the lock once it has completed its critical section rather than waiting for the lease to expire.

Since system clocks will drift between machines, it is important that lease times are designed to be significantly greater than the expected time drift (we assume some form of time synchronization such as NTP is in use). For the identity lease, we acquire the lease for an hour-long period, and try to renew at least once every half hour. Even with this safety margin, it is possible that a system could unexpectedly lose its lease, so the lease renewal step must include a failure mode where the lease is unavailable to renew.

## Leasing in the Identity Step
We can add leasing to the above identity algorithm with the following additional steps:
* Acquire the identity lease, potentially waiting until it is available.
* _Unload the `pii.identity_map` from Redshift_.
* Renew the identity lease, and fail if it is unavailable.
* _Perform the IdentityMap and IdentityScrub operations, updating the contents of the identity map_.
* Renew the identity lease, and fail if it is unavailable.
* _Load the `pii.identity_map` table back into Redshift_.
* Release the identity lease.

In addition, any steps performed while the lease is active (those emphasized in italics above) are modified to run with a background thread that periodically renews and checks the lease. That way if any task runs for more than the lease period (which is possible for larger data dumps), we ensure that the lease is maintained throughout.

## Lease implementation
The lease implementation in the Harvard Data Tools platform can be found in the [`edu.harvard.data.leases` package](https://github.com/penzance/harvard-data-tools/tree/master/java/data_client/src/main/java/edu/harvard/data/leases). The main data structure is defined by the [`Lease`](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/leases/Lease.java) interface, and a standard background renewal thread is defined by [`LeaseRenewalThread`](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/leases/LeaseRenewalThread.java)

[Next: Workflow](Definitions)
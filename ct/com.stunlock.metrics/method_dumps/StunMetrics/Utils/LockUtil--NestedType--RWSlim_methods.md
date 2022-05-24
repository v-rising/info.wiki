Type: RWSlim


	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.LockUtil/RWSlim
	static StunMetrics.Utils.LockUtil/RWSlim/ReadLock EnterReadLock(System.Threading.ReaderWriterLockSlim lock)

		if (lock != 0)

		    lock.EnterReadLock()
		endif
        
		return lock



	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.LockUtil/RWSlim
	static StunMetrics.Utils.LockUtil/RWSlim/WriteLock EnterWriteLock(System.Threading.ReaderWriterLockSlim lock)

		if (lock != 0)

		    lock.EnterWriteLock()
		endif
        
		return lock



	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.LockUtil/RWSlim
	static StunMetrics.Utils.LockUtil/RWSlim/UpgradeableReadLock EnterUpgradeableReadLock(System.Threading.ReaderWriterLockSlim lock)

		if (lock != 0)

		    lock.EnterUpgradeableReadLock()
		endif
        
		return lock



Type: SpinLock


	Generated Pseudocode:

	Declaring Type: StunShared.SpinLock
	System.Void Enter(System.Boolean& taken)
		System.Int32 1 = 1

		System.Int32 int32 = System.Threading.Interlocked.CompareExchange()

		if (int32 != 0)
		    ulong local6 = 0
		    System.Int32 1 = 1

		    System.Int32 int322 = System.Threading.Interlocked.CompareExchange()

		    if (int322 != 0)
		        local6 += 1
		        System.Int32 25 = 25

		        System.Threading.Thread.SpinWait(25) //(Int32 iterations)
		        ulong local11 = 0

		        System.Threading.Thread.Sleep(local11) //(Int32 millisecondsTimeout)
		        System.Int32 1 = 1

		        System.Int32 int323 = System.Threading.Interlocked.CompareExchange()

		        if (int323 == 0)
		        endif
                
		        return
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: StunShared.SpinLock
	System.Void Exit()
		return



	Generated Pseudocode:

	Declaring Type: StunShared.SpinLock
	static System.Void .cctor()
		ulong local0 = 0

		System.Int32 processorCount = System.Environment.ProcessorCount
		System.Boolean local2 = processorCount > 1
		StunShared.SpinLock._ProcessorCountBiggerThanOne = local2
		return



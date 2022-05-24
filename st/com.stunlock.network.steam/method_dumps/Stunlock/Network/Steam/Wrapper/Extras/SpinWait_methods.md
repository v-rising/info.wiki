Type: SpinWait


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.SpinWait
	System.Boolean get_NextSpinWillYield()

		if (constant1 > 10)
		    return True
		endif
        
		ulong local1 = 0

		System.Int32 processorCount = System.Environment.ProcessorCount
		System.Boolean local3 = processorCount == 1
		return local3



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.SpinWait
	System.Void SpinOnce()

		if (constant1 > 10)
		else
		    ulong local2 = 0

		    System.Int32 processorCount = System.Environment.ProcessorCount
		    System.Boolean local4 = processorCount == 1
		endif
        

		if (local4 != False)
            goto INSN_18446FFCC
        endif
		System.Int64 local5 = 4

		System.Threading.Thread.SpinWait(local5) //(Int32 iterations)

		INSN_18446FFCC:
		System.UInt64 local8 = (System.UInt64) local5 / 20
		local8 += local8
		local5 -= local8

		if (local5 == 19)
            goto INSN_184470000
        endif

		INSN_184470000:
		System.Int64 local11 = 1

		System.Threading.Thread.Sleep(local11) //(Int32 millisecondsTimeout)

		if (constant10 != 0x7FFFFFFF)
            goto INSN_184470024
        endif
		return

		INSN_184470024:
		 += 1
		this.m_count = constant10
		return



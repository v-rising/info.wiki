Type: SWIGPendingException


	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGPendingException
	static System.Void Set(System.Exception e)
		ulong local3 = 0
		System.Object exceptionsLock = VivoxCoreInstancePINVOKE/SWIGPendingException.exceptionsLock

		System.Threading.Monitor.Enter()

		if ( != 0)

		    System.Threading.Monitor.Exit(exceptionsLock) //(Object obj)
		endif
        

		if (constant25 != 0)
            goto INSN_183CFBCFF
        endif
		return

		INSN_183CFBCFF:



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGPendingException
	static System.Exception Retrieve()
		ulong local1 = 0
		System.Int32 numExceptionsPending = VivoxCoreInstancePINVOKE/SWIGPendingException.numExceptionsPending
		VivoxCoreInstancePINVOKE/SWIGPendingException.numExceptionsPending = local1
		System.Object exceptionsLock = VivoxCoreInstancePINVOKE/SWIGPendingException.exceptionsLock

		System.Threading.Monitor.Enter(exceptionsLock, local1) //(Object obj, Boolean& lockTaken)

		if ( != 0)

		    System.Threading.Monitor.Exit(exceptionsLock) //(Object obj)
		endif
        

		if (constant32 != 0)
            goto INSN_183CFBBC4
        endif
		return numExceptionsPending

		INSN_183CFBBC4:



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGPendingException
	static System.Void .cctor()
		System.Object object = new System.Object()

		object..ctor()
		 += 8
		VivoxCoreInstancePINVOKE/SWIGPendingException.numExceptionsPending = object



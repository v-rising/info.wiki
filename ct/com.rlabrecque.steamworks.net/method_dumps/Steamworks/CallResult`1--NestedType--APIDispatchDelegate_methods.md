Type: APIDispatchDelegate


	Generated Pseudocode:

	Declaring Type: Steamworks.CallResult`1/APIDispatchDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: Steamworks.CallResult`1/APIDispatchDelegate
	System.Void Invoke(T param, System.Boolean bIOFailure)
		  = this.

		if ( != 0)
		     += 32
		else
		    System.Int64 local3 = 1
		endif
        
		ulong local4 = 0

		if (local3 == 0)
            goto INSN_183E25942
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_183E256FE
        endif
		throw new System.ExecutionEngineException()

		INSN_183E256FE:

		if (local7 == 0)
            goto INSN_183E25737
        endif

		if ( != 2)
            goto INSN_183E25722
        endif

		INSN_183E25722:

		INSN_183E25737:

		if ( == 0)
            goto INSN_183E25908
        endif

		if ( == local6)
            goto INSN_183E25722
        endif
		  = local7.

		if (constant6 != 1)
            goto INSN_183E25722
        endif

		if ( == 0)
            goto INSN_183E25722
        endif

		if (local7 == 0)
            goto INSN_183E2584B
        endif

		if (local7 == 0)
            goto INSN_183E2581A
        endif
		ulong local8 = 0

		if (local8 >= bIOFailure)
            goto INSN_183E257C7
        endif
		local8 += local8

		if ("{il2cpp array field il2cppMethodInfo->}" == )
            goto INSN_183E257FE
        endif
		local8 += 1

		INSN_183E257C7:
		  = local8.
		System.Int64 local9 = 0xFFFF

		INSN_183E257FE:
		 += constant12
		local9 += 312
		local9 += 

		INSN_183E2581A:
		local8 += 20
		local8 += local8

		INSN_183E2584B:

		if (local9 == 0)
            goto INSN_183E258DB
        endif
		ulong local10 = 0

		if (local10 >= constant16)
            goto INSN_183E25899
        endif
		local10 += local10

		if (constant19 == local9)
            goto INSN_183E258BE
        endif
		local10 += 1

		INSN_183E25899:
		  = local9.
		System.Int64 local11 = 0xFFFF

		INSN_183E258BE:
		local11 += 312
		local11 += 

		INSN_183E258DB:
		local11 += 312
		 += local11
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183E25908:
		local4 += 1

		INSN_183E25942:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.CallResult`1/APIDispatchDelegate
	System.IAsyncResult BeginInvoke(T param, System.Boolean bIOFailure, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: Steamworks.CallResult`1/APIDispatchDelegate
	System.Void EndInvoke(System.IAsyncResult result)



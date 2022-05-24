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
            goto INSN_18236BE72
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_18236BC2E
        endif
		throw new System.ExecutionEngineException()

		INSN_18236BC2E:

		if (local7 == 0)
            goto INSN_18236BC67
        endif

		if ( != 2)
            goto INSN_18236BC52
        endif

		INSN_18236BC52:

		INSN_18236BC67:

		if ( == 0)
            goto INSN_18236BE38
        endif

		if ( == local6)
            goto INSN_18236BC52
        endif
		  = local7.

		if (constant6 != 1)
            goto INSN_18236BC52
        endif

		if ( == 0)
            goto INSN_18236BC52
        endif

		if (local7 == 0)
            goto INSN_18236BD7B
        endif

		if (local7 == 0)
            goto INSN_18236BD4A
        endif
		ulong local8 = 0

		if (local8 >= bIOFailure)
            goto INSN_18236BCF7
        endif
		local8 += local8

		if ("{il2cpp array field il2cppMethodInfo->}" == )
            goto INSN_18236BD2E
        endif
		local8 += 1

		INSN_18236BCF7:
		  = local8.
		System.Int64 local9 = 0xFFFF

		INSN_18236BD2E:
		 += constant12
		local9 += 312
		local9 += 

		INSN_18236BD4A:
		local8 += 20
		local8 += local8

		INSN_18236BD7B:

		if (local9 == 0)
            goto INSN_18236BE0B
        endif
		ulong local10 = 0

		if (local10 >= constant16)
            goto INSN_18236BDC9
        endif
		local10 += local10

		if (constant19 == local9)
            goto INSN_18236BDEE
        endif
		local10 += 1

		INSN_18236BDC9:
		  = local9.
		System.Int64 local11 = 0xFFFF

		INSN_18236BDEE:
		local11 += 312
		local11 += 

		INSN_18236BE0B:
		local11 += 312
		 += local11
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18236BE38:
		local4 += 1

		INSN_18236BE72:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.CallResult`1/APIDispatchDelegate
	System.IAsyncResult BeginInvoke(T param, System.Boolean bIOFailure, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: Steamworks.CallResult`1/APIDispatchDelegate
	System.Void EndInvoke(System.IAsyncResult result)



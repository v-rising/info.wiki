Type: DispatchDelegate


	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1/DispatchDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1/DispatchDelegate
	System.Void Invoke(T param)
		  = this.

		if ( != 0)
		else
		    System.Int64 local2 = 1
		endif
        
		ulong local3 = 0

		if (local2 == 0)
            goto INSN_18500E1EE
        endif
		System.Int64 local4 = 0xFFFF

		if ( != local4)
            goto INSN_18500DFBE
        endif
		throw new System.ExecutionEngineException()

		INSN_18500DFBE:

		if (local5 == 0)
            goto INSN_18500DFF1
        endif

		if ( != 1)
            goto INSN_18500DFDF
        endif

		INSN_18500DFDF:

		INSN_18500DFF1:

		if ( == 0)
            goto INSN_18500E1C0
        endif

		if ( == local4)
            goto INSN_18500DFDF
        endif
		  = local5.

		if (constant6 != 1)
            goto INSN_18500DFDF
        endif

		if ( == 0)
            goto INSN_18500DFDF
        endif

		if (local5 == 0)
            goto INSN_18500E105
        endif

		if (local5 == 0)
            goto INSN_18500E0D7
        endif
		ulong local6 = 0

		if (local6 >= il2cppMethodInfo)
            goto INSN_18500E087
        endif
		local6 += local6

		if ( == null)
            goto INSN_18500E0BB
        endif
		local6 += 1

		INSN_18500E087:
		  = local6.
		System.Int64 local7 = 0xFFFF

		INSN_18500E0BB:
		 += constant12
		local7 += 312
		local7 += 

		INSN_18500E0D7:
		local6 += 20
		local6 += local6

		INSN_18500E105:

		if (local7 == 0)
            goto INSN_18500E197
        endif
		ulong local8 = 0

		if (local8 >= )
            goto INSN_18500E159
        endif
		local8 += local8
		local8 += 1

		INSN_18500E159:
		  = local7.
		System.Int64 local9 = 0xFFFF
		local7 += local7
		local9 += 312
		local9 += 

		INSN_18500E197:
		local9 += local9

		INSN_18500E1C0:
		local3 += 1

		INSN_18500E1EE:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1/DispatchDelegate
	System.IAsyncResult BeginInvoke(T param, System.AsyncCallback callback, System.Object object)
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1/DispatchDelegate
	System.Void EndInvoke(System.IAsyncResult result)



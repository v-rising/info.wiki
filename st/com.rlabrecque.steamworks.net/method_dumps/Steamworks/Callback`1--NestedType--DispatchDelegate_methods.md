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
            goto INSN_18171710E
        endif
		System.Int64 local4 = 0xFFFF

		if ( != local4)
            goto INSN_181716EDE
        endif
		throw new System.ExecutionEngineException()

		INSN_181716EDE:

		if (local5 == 0)
            goto INSN_181716F11
        endif

		if ( != 1)
            goto INSN_181716EFF
        endif

		INSN_181716EFF:

		INSN_181716F11:

		if ( == 0)
            goto INSN_1817170E0
        endif

		if ( == local4)
            goto INSN_181716EFF
        endif
		  = local5.

		if (constant6 != 1)
            goto INSN_181716EFF
        endif

		if ( == 0)
            goto INSN_181716EFF
        endif

		if (local5 == 0)
            goto INSN_181717025
        endif

		if (local5 == 0)
            goto INSN_181716FF7
        endif
		ulong local6 = 0

		if (local6 >= il2cppMethodInfo)
            goto INSN_181716FA7
        endif
		local6 += local6

		if ( == null)
            goto INSN_181716FDB
        endif
		local6 += 1

		INSN_181716FA7:
		  = local6.
		System.Int64 local7 = 0xFFFF

		INSN_181716FDB:
		 += constant12
		local7 += 312
		local7 += 

		INSN_181716FF7:
		local6 += 20
		local6 += local6

		INSN_181717025:

		if (local7 == 0)
            goto INSN_1817170B7
        endif
		ulong local8 = 0

		if (local8 >= )
            goto INSN_181717079
        endif
		local8 += local8
		local8 += 1

		INSN_181717079:
		  = local7.
		System.Int64 local9 = 0xFFFF
		local7 += local7
		local9 += 312
		local9 += 

		INSN_1817170B7:
		local9 += local9

		INSN_1817170E0:
		local3 += 1

		INSN_18171710E:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1/DispatchDelegate
	System.IAsyncResult BeginInvoke(T param, System.AsyncCallback callback, System.Object object)
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1/DispatchDelegate
	System.Void EndInvoke(System.IAsyncResult result)



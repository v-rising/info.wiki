Type: RefFuncDelegate`2


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`2
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`2
	TResult Invoke(TObj& value)
		  = this.
		ulong local2 = 0

		if ( != 0)
		else
		    System.Int64 local3 = 1
		endif
        

		if (local3 == 0)
            goto INSN_1840753A8
        endif
		System.Int64 local5 = 0xFFFF

		if ( != local5)
            goto INSN_18407517E
        endif
		throw new System.ExecutionEngineException()

		INSN_18407517E:

		if (local6 == 0)
            goto INSN_1840751A8
        endif

		if ( != 1)
            goto INSN_184075198
        endif

		INSN_184075198:

		INSN_1840751A8:

		if ( == 0)
            goto INSN_18407536D
        endif

		if ( == local5)
            goto INSN_184075198
        endif
		  = local6.

		if (value != 1)
            goto INSN_184075198
        endif

		if ( == 0)
            goto INSN_184075198
        endif

		if (local6 == 0)
            goto INSN_1840752B9
        endif

		if (local6 == 0)
            goto INSN_184075287
        endif
		ulong local7 = 0

		if (local7 >= il2cppMethodInfo)
            goto INSN_184075237
        endif
		local7 += local7

		if ( == null)
            goto INSN_18407526B
        endif
		local7 += 1

		INSN_184075237:
		  = local7.
		System.Int64 local8 = 0xFFFF

		INSN_18407526B:
		value += value
		local8 += 312
		local8 += 

		INSN_184075287:
		local8 += 20
		local8 += local8

		INSN_1840752B9:

		if (local8 == 0)
            goto INSN_184075345
        endif
		ulong local10 = 0

		if (local10 >= constant12)
            goto INSN_184075307
        endif
		local10 += local10

		if (constant14 == local8)
            goto INSN_184075329
        endif
		local10 += 1

		INSN_184075307:
		  = local10.
		System.Int64 local11 = 0xFFFF

		INSN_184075329:
		value += value
		local11 += 312
		local11 += 

		INSN_184075345:
		local11 += 312
		 += local11
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18407536D:
		local2 += 1
		return local11

		INSN_1840753A8:
		return value



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`2
	System.IAsyncResult BeginInvoke(TObj& value, System.AsyncCallback callback, System.Object object)
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.RefFuncDelegate`2
	TResult EndInvoke(TObj& value, System.IAsyncResult result)
		return 



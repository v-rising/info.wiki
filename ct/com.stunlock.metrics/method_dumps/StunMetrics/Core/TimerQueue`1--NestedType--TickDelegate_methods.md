Type: TickDelegate


	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.TimerQueue`1/TickDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this. = constant1
		this. = method
		this. = object



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.TimerQueue`1/TickDelegate
	System.Void Invoke(StunMetrics.DataId timerId, T tagData)
		  = this.

		if ( != 0)
		     += 32
		else
		    System.Int64 local3 = 1
		endif
        
		ulong local4 = 0

		if (local3 == 0)
            goto INSN_183F1027B
        endif
		System.Int64 local5 = 0xFFFF

		if ( != local5)
            goto INSN_183F0FEEE
        endif
		throw new System.ExecutionEngineException()

		INSN_183F0FEEE:

		if (local6 == 0)
            goto INSN_183F0FF69
        endif
		  = .

		if ( != 2)
            goto INSN_183F0FF35
        endif
		System.Byte generation = timerId.Generation

		INSN_183F0FF35:
		System.Byte generation2 = timerId.Generation

		INSN_183F0FF69:

		if ( == 0)
            goto INSN_183F1022D
        endif
		System.Int64 local9 = 0xFFFF

		if ( == local9)
            goto INSN_183F101F9
        endif
		  = local9.

		if (constant7 != 1)
            goto INSN_183F101F9
        endif

		if ( == 0)
            goto INSN_183F101F9
        endif

		if (local9 == 0)
            goto INSN_183F100E1
        endif

		if (local9 == 0)
            goto INSN_183F1008B
        endif
		ulong local10 = 0

		if (local10 >= il2cppMethodInfo)
            goto INSN_183F10017
        endif
		local10 += local10
		local10 += 1

		INSN_183F10017:
		  = local10.
		  = .
		local10 += local10
		local9 += 312
		local9 += 

		INSN_183F1008B:
		local10 += 20
		System.Byte generation3 = timerId.Generation
		local10 += local10
		  = .

		INSN_183F100E1:

		if (local9 == 0)
            goto INSN_183F101AE
        endif
		ulong local14 = 0

		if (local14 >= constant17)
            goto INSN_183F10149
        endif
		local14 += local14

		if (constant19 == local9)
            goto INSN_183F10192
        endif
		local14 += 1

		INSN_183F10149:
		  = .
		  = local9.

		INSN_183F10192:
		generation3 += generation3
		generation3 += 

		INSN_183F101AE:
		  = .
		local14 += 312
		 += local14
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183F101F9:
		  = .

		INSN_183F1022D:
		  = .
		local4 += 1

		INSN_183F1027B:
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.TimerQueue`1/TickDelegate
	System.IAsyncResult BeginInvoke(StunMetrics.DataId timerId, T tagData, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.TimerQueue`1/TickDelegate
	System.Void EndInvoke(System.IAsyncResult result)



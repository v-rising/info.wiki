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
            goto INSN_184E1DE0B
        endif
		System.Int64 local5 = 0xFFFF

		if ( != local5)
            goto INSN_184E1DA7E
        endif
		throw new System.ExecutionEngineException()

		INSN_184E1DA7E:

		if (local6 == 0)
            goto INSN_184E1DAF9
        endif
		  = .

		if ( != 2)
            goto INSN_184E1DAC5
        endif
		System.Byte generation = timerId.Generation

		INSN_184E1DAC5:
		System.Byte generation2 = timerId.Generation

		INSN_184E1DAF9:

		if ( == 0)
            goto INSN_184E1DDBD
        endif
		System.Int64 local9 = 0xFFFF

		if ( == local9)
            goto INSN_184E1DD89
        endif
		  = local9.

		if (constant7 != 1)
            goto INSN_184E1DD89
        endif

		if ( == 0)
            goto INSN_184E1DD89
        endif

		if (local9 == 0)
            goto INSN_184E1DC71
        endif

		if (local9 == 0)
            goto INSN_184E1DC1B
        endif
		ulong local10 = 0

		if (local10 >= il2cppMethodInfo)
            goto INSN_184E1DBA7
        endif
		local10 += local10
		local10 += 1

		INSN_184E1DBA7:
		  = local10.
		  = .
		local10 += local10
		local9 += 312
		local9 += 

		INSN_184E1DC1B:
		local10 += 20
		System.Byte generation3 = timerId.Generation
		local10 += local10
		  = .

		INSN_184E1DC71:

		if (local9 == 0)
            goto INSN_184E1DD3E
        endif
		ulong local14 = 0

		if (local14 >= constant17)
            goto INSN_184E1DCD9
        endif
		local14 += local14

		if (constant19 == local9)
            goto INSN_184E1DD22
        endif
		local14 += 1

		INSN_184E1DCD9:
		  = .
		  = local9.

		INSN_184E1DD22:
		generation3 += generation3
		generation3 += 

		INSN_184E1DD3E:
		  = .
		local14 += 312
		 += local14
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_184E1DD89:
		  = .

		INSN_184E1DDBD:
		  = .
		local4 += 1

		INSN_184E1DE0B:
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.TimerQueue`1/TickDelegate
	System.IAsyncResult BeginInvoke(StunMetrics.DataId timerId, T tagData, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.TimerQueue`1/TickDelegate
	System.Void EndInvoke(System.IAsyncResult result)



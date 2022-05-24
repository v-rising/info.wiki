Type: DisposeTimerDelegate


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timers/DisposeTimerDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timers/DisposeTimerDelegate
	System.Void Invoke(StunMetrics.DataId timerId, System.Int64 duration, StunMetrics.TimeUnit unit)
		System.Delegate[] delegates = this.delegates
		System.Int32 local5 = unit.value__

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        
		ulong local8 = 0

		if (local7 == 0)
            goto INSN_182591BEC
        endif
		System.Int64 local10 = 0xFFFF

		if ( != local10)
            goto INSN_1825918AE
        endif
		throw new System.ExecutionEngineException()

		INSN_1825918AE:

		if (local11 == 0)
            goto INSN_182591900
        endif
		System.Byte generation = timerId.Generation

		if ( != 3)
            goto INSN_1825918DC
        endif

		INSN_1825918DC:

		INSN_182591900:

		if ( == 0)
            goto INSN_182591BAD
        endif
		System.Int64 local13 = 0xFFFF

		if ( == local13)
            goto INSN_182591B7B
        endif
		  = local13.

		if (constant7 != 1)
            goto INSN_182591B7B
        endif

		if ( == 0)
            goto INSN_182591B7B
        endif

		if (local13 == 0)
            goto INSN_182591A69
        endif

		if (local13 == 0)
            goto INSN_182591A15
        endif
		ulong local14 = 0
		System.Byte generation2 = timerId.Generation

		if (local14 >= local5)
            goto INSN_1825919A7
        endif
		local14 += local14

		if (constant14 == )
            goto INSN_1825919F9
        endif
		local14 += 1

		INSN_1825919A7:
		  = local14.

		INSN_1825919F9:
		 += constant15
		local13 += 312
		local13 += 

		INSN_182591A15:
		local14 += 20
		System.Byte generation3 = timerId.Generation
		local14 += local14

		INSN_182591A69:

		if (local13 == 0)
            goto INSN_182591B34
        endif
		System.Byte generation4 = timerId.Generation
		ulong local18 = 0

		if (local18 >= constant19)
            goto INSN_182591AC9
        endif
		local18 += local18

		if (constant21 == local13)
            goto INSN_182591B18
        endif
		local18 += 1

		INSN_182591AC9:
		  = local13.

		INSN_182591B18:
		duration += duration
		generation3 += 

		INSN_182591B34:
		System.Byte generation5 = timerId.Generation
		local18 += 312
		 += local18
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182591B7B:
		System.Byte generation6 = timerId.Generation

		INSN_182591BAD:
		local8 += 1

		INSN_182591BEC:
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timers/DisposeTimerDelegate
	System.IAsyncResult BeginInvoke(StunMetrics.DataId timerId, System.Int64 duration, StunMetrics.TimeUnit unit, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timers/DisposeTimerDelegate
	System.Void EndInvoke(System.IAsyncResult result)



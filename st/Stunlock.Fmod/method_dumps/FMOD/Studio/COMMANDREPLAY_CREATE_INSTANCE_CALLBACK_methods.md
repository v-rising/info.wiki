Type: COMMANDREPLAY_CREATE_INSTANCE_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.Studio.COMMANDREPLAY_CREATE_INSTANCE_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.COMMANDREPLAY_CREATE_INSTANCE_CALLBACK
	FMOD.RESULT Invoke(System.IntPtr replay, System.Int32 commandindex, System.IntPtr eventdescription, System.IntPtr& instance, System.IntPtr userdata)
		System.Delegate[] delegates = this.delegates
		ulong local7 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local9 = 1
		endif
        

		if (local9 == 0)
            goto INSN_1815B7583
        endif
		System.Int64 local11 = 0xFFFF
		System.Delegate local12 = delegates[1]
		System.Delegate local13 = delegates[0]

		if (local12.method_info != local11)
            goto INSN_1815B72EE
        endif
		throw new System.ExecutionEngineException()

		INSN_1815B72EE:

		if (local14 == 0)
            goto INSN_1815B7321
        endif

		if ( != 5)
            goto INSN_1815B751B
        endif

		INSN_1815B7321:

		if (local13 == 0)
            goto INSN_1815B751B
        endif
		System.Int64 local16 = 0xFFFF

		if (local12.method_info == local16)
            goto INSN_1815B751B
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (replay != 1)
            goto INSN_1815B751B
        endif

		if (constant12 == 0)
            goto INSN_1815B743F
        endif

		if (constant12 == 0)
            goto INSN_1815B742C
        endif
		ulong local18 = 0

		if (local18 >= local20)
            goto INSN_1815B73C7
        endif
		local18 += local18

		if (local18 == local20)
            goto INSN_1815B7410
        endif
		local18 += 1

		INSN_1815B73C7:
		  = local18.

		INSN_1815B7410:
		 += constant19
		 += 312
		 += constant17

		INSN_1815B742C:
		 += 20
		 += constant19
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815B743F:

		if (constant21 == 0)
            goto INSN_1815B74DD
        endif
		ulong local23 = 0

		if (local23 >= local24)
            goto INSN_1815B7487
        endif
		local23 += local23

		if (local23 == local24)
            goto INSN_1815B74C1
        endif
		local23 += 1

		INSN_1815B7487:
		  = local23.

		INSN_1815B74C1:
		 += constant25
		 += 312
		 += constant23

		INSN_1815B74DD:

		INSN_1815B751B:
		local7 += 1
		return constant25

		INSN_1815B7583:
		return eventdescription



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.COMMANDREPLAY_CREATE_INSTANCE_CALLBACK
	System.IAsyncResult BeginInvoke(System.IntPtr replay, System.Int32 commandindex, System.IntPtr eventdescription, System.IntPtr& instance, System.IntPtr userdata, System.AsyncCallback callback, System.Object object)
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.COMMANDREPLAY_CREATE_INSTANCE_CALLBACK
	FMOD.RESULT EndInvoke(System.IntPtr& instance, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()



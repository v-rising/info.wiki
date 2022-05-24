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
            goto INSN_182FD2EA3
        endif
		System.Int64 local11 = 0xFFFF
		System.Delegate local12 = delegates[1]
		System.Delegate local13 = delegates[0]

		if (local12.method_info != local11)
            goto INSN_182FD2C0E
        endif
		throw new System.ExecutionEngineException()

		INSN_182FD2C0E:

		if (local14 == 0)
            goto INSN_182FD2C41
        endif

		if ( != 5)
            goto INSN_182FD2E3B
        endif

		INSN_182FD2C41:

		if (local13 == 0)
            goto INSN_182FD2E3B
        endif
		System.Int64 local16 = 0xFFFF

		if (local12.method_info == local16)
            goto INSN_182FD2E3B
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (replay != 1)
            goto INSN_182FD2E3B
        endif

		if (constant12 == 0)
            goto INSN_182FD2D5F
        endif

		if (constant12 == 0)
            goto INSN_182FD2D4C
        endif
		ulong local18 = 0

		if (local18 >= local20)
            goto INSN_182FD2CE7
        endif
		local18 += local18

		if (local18 == local20)
            goto INSN_182FD2D30
        endif
		local18 += 1

		INSN_182FD2CE7:
		  = local18.

		INSN_182FD2D30:
		 += constant19
		 += 312
		 += constant17

		INSN_182FD2D4C:
		 += 20
		 += constant19
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FD2D5F:

		if (constant21 == 0)
            goto INSN_182FD2DFD
        endif
		ulong local23 = 0

		if (local23 >= local24)
            goto INSN_182FD2DA7
        endif
		local23 += local23

		if (local23 == local24)
            goto INSN_182FD2DE1
        endif
		local23 += 1

		INSN_182FD2DA7:
		  = local23.

		INSN_182FD2DE1:
		 += constant25
		 += 312
		 += constant23

		INSN_182FD2DFD:

		INSN_182FD2E3B:
		local7 += 1
		return constant25

		INSN_182FD2EA3:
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



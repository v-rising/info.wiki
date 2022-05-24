Type: CHANNELCONTROL_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.CHANNELCONTROL_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.CHANNELCONTROL_CALLBACK
	FMOD.RESULT Invoke(System.IntPtr channelcontrol, FMOD.CHANNELCONTROL_TYPE controltype, FMOD.CHANNELCONTROL_CALLBACK_TYPE callbacktype, System.IntPtr commanddata1, System.IntPtr commanddata2)
		System.Delegate[] delegates = this.delegates
		System.Int32 local7 = callbacktype.value__
		ulong local8 = 0
		System.Int32 local9 = controltype.value__

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local11 = 1
		endif
        

		if (local11 == 0)
            goto INSN_182FD2A13
        endif
		System.Int64 local13 = 0xFFFF
		System.Delegate local14 = delegates[1]
		System.Delegate local15 = delegates[0]

		if (local14.method_info != local13)
            goto INSN_182FD277E
        endif
		throw new System.ExecutionEngineException()

		INSN_182FD277E:

		if (local16 == 0)
            goto INSN_182FD27B1
        endif

		if ( != 5)
            goto INSN_182FD29AB
        endif

		INSN_182FD27B1:

		if (local15 == 0)
            goto INSN_182FD29AB
        endif
		System.Int64 local18 = 0xFFFF

		if (local14.method_info == local18)
            goto INSN_182FD29AB
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (channelcontrol != 1)
            goto INSN_182FD29AB
        endif

		if (constant12 == 0)
            goto INSN_182FD28CF
        endif

		if (constant12 == 0)
            goto INSN_182FD28BC
        endif
		ulong local20 = 0

		if (local20 >= local22)
            goto INSN_182FD2857
        endif
		local20 += local20

		if (local20 == local22)
            goto INSN_182FD28A0
        endif
		local20 += 1

		INSN_182FD2857:
		  = local20.

		INSN_182FD28A0:
		 += constant19
		 += 312
		 += constant17

		INSN_182FD28BC:
		 += 20
		 += constant19
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FD28CF:

		if (constant21 == 0)
            goto INSN_182FD296D
        endif
		ulong local25 = 0

		if (local25 >= local26)
            goto INSN_182FD2917
        endif
		local25 += local25

		if (local25 == local26)
            goto INSN_182FD2951
        endif
		local25 += 1

		INSN_182FD2917:
		  = local25.

		INSN_182FD2951:
		 += constant25
		 += 312
		 += constant23

		INSN_182FD296D:

		INSN_182FD29AB:
		local8 += 1
		return constant25

		INSN_182FD2A13:
		return local7



	Generated Pseudocode:

	Declaring Type: FMOD.CHANNELCONTROL_CALLBACK
	System.IAsyncResult BeginInvoke(System.IntPtr channelcontrol, FMOD.CHANNELCONTROL_TYPE controltype, FMOD.CHANNELCONTROL_CALLBACK_TYPE callbacktype, System.IntPtr commanddata1, System.IntPtr commanddata2, System.AsyncCallback callback, System.Object object)
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: FMOD.CHANNELCONTROL_CALLBACK
	FMOD.RESULT EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()



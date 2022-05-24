Type: FILE_OPEN_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.FILE_OPEN_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.FILE_OPEN_CALLBACK
	FMOD.RESULT Invoke(System.IntPtr name, System.UInt32& filesize, System.IntPtr& handle, System.IntPtr userdata)
		System.Delegate[] delegates = this.delegates
		ulong local6 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local8 = 1
		endif
        

		if (local8 == 0)
            goto INSN_182FF4224
        endif
		System.Int64 local10 = 0xFFFF
		System.Delegate local11 = delegates[1]
		System.Delegate local12 = delegates[0]

		if (local11.method_info != local10)
            goto INSN_182FF3FAE
        endif
		throw new System.ExecutionEngineException()

		INSN_182FF3FAE:

		if (local13 == 0)
            goto INSN_182FF3FDC
        endif

		if ( != 4)
            goto INSN_182FF41C1
        endif

		INSN_182FF3FDC:

		if (local12 == 0)
            goto INSN_182FF41C1
        endif
		System.Int64 local14 = 0xFFFF

		if (local11.method_info == local14)
            goto INSN_182FF41C1
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (name != 1)
            goto INSN_182FF41C1
        endif

		if ( == 0)
            goto INSN_182FF41C1
        endif

		if (constant9 == 0)
            goto INSN_182FF40EA
        endif

		if (constant9 == 0)
            goto INSN_182FF40D7
        endif
		ulong local16 = 0

		if (local16 >= local18)
            goto INSN_182FF4077
        endif
		local16 += local16

		if (local16 == local18)
            goto INSN_182FF40BB
        endif
		local16 += 1

		INSN_182FF4077:
		  = local16.

		INSN_182FF40BB:
		name += name
		 += 312
		 += constant14

		INSN_182FF40D7:
		 += 20
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FF40EA:

		if (constant18 == 0)
            goto INSN_182FF4188
        endif
		ulong local20 = 0

		if (local20 >= local21)
            goto INSN_182FF4137
        endif
		local20 += local20

		if (local20 == local21)
            goto INSN_182FF416C
        endif
		local20 += 1

		INSN_182FF4137:
		  = local20.

		INSN_182FF416C:
		name += name
		 += 312
		 += constant20

		INSN_182FF4188:

		INSN_182FF41C1:
		local6 += 1
		return constant22

		INSN_182FF4224:
		return handle



	Generated Pseudocode:

	Declaring Type: FMOD.FILE_OPEN_CALLBACK
	System.IAsyncResult BeginInvoke(System.IntPtr name, System.UInt32& filesize, System.IntPtr& handle, System.IntPtr userdata, System.AsyncCallback callback, System.Object object)
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: FMOD.FILE_OPEN_CALLBACK
	FMOD.RESULT EndInvoke(System.UInt32& filesize, System.IntPtr& handle, System.IAsyncResult result)
		local4 = result
		return local4
		throw new System.NullReferenceException()



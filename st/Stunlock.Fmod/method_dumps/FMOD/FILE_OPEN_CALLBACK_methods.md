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
            goto INSN_1815D8934
        endif
		System.Int64 local10 = 0xFFFF
		System.Delegate local11 = delegates[1]
		System.Delegate local12 = delegates[0]

		if (local11.method_info != local10)
            goto INSN_1815D86BE
        endif
		throw new System.ExecutionEngineException()

		INSN_1815D86BE:

		if (local13 == 0)
            goto INSN_1815D86EC
        endif

		if ( != 4)
            goto INSN_1815D88D1
        endif

		INSN_1815D86EC:

		if (local12 == 0)
            goto INSN_1815D88D1
        endif
		System.Int64 local14 = 0xFFFF

		if (local11.method_info == local14)
            goto INSN_1815D88D1
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (name != 1)
            goto INSN_1815D88D1
        endif

		if ( == 0)
            goto INSN_1815D88D1
        endif

		if (constant9 == 0)
            goto INSN_1815D87FA
        endif

		if (constant9 == 0)
            goto INSN_1815D87E7
        endif
		ulong local16 = 0

		if (local16 >= local18)
            goto INSN_1815D8787
        endif
		local16 += local16

		if (local16 == local18)
            goto INSN_1815D87CB
        endif
		local16 += 1

		INSN_1815D8787:
		  = local16.

		INSN_1815D87CB:
		name += name
		 += 312
		 += constant14

		INSN_1815D87E7:
		 += 20
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815D87FA:

		if (constant18 == 0)
            goto INSN_1815D8898
        endif
		ulong local20 = 0

		if (local20 >= local21)
            goto INSN_1815D8847
        endif
		local20 += local20

		if (local20 == local21)
            goto INSN_1815D887C
        endif
		local20 += 1

		INSN_1815D8847:
		  = local20.

		INSN_1815D887C:
		name += name
		 += 312
		 += constant20

		INSN_1815D8898:

		INSN_1815D88D1:
		local6 += 1
		return constant22

		INSN_1815D8934:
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



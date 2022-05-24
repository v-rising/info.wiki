Type: FILE_SEEK_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.FILE_SEEK_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.FILE_SEEK_CALLBACK
	FMOD.RESULT Invoke(System.IntPtr handle, System.UInt32 pos, System.IntPtr userdata)
		System.Delegate[] delegates = this.delegates
		ulong local5 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        

		if (local7 == 0)
            goto INSN_1815D9141
        endif
		System.Int64 local9 = 0xFFFF
		System.Delegate local10 = delegates[1]
		System.Delegate local11 = delegates[0]

		if (local10.method_info != local9)
            goto INSN_1815D8EFE
        endif
		throw new System.ExecutionEngineException()

		INSN_1815D8EFE:

		if (local12 == 0)
            goto INSN_1815D8F27
        endif

		if ( != 3)
            goto INSN_1815D90F3
        endif

		INSN_1815D8F27:

		if (local11 == 0)
            goto INSN_1815D90F3
        endif
		System.Int64 local13 = 0xFFFF

		if (local10.method_info == local13)
            goto INSN_1815D90F3
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (handle != 1)
            goto INSN_1815D90F3
        endif

		if ( == 0)
            goto INSN_1815D90F3
        endif

		if (constant8 == 0)
            goto INSN_1815D9032
        endif

		if (constant8 == 0)
            goto INSN_1815D901F
        endif
		ulong local15 = 0

		if (local15 >= local17)
            goto INSN_1815D8FC7
        endif
		local15 += local15

		if (local15 == local17)
            goto INSN_1815D9003
        endif
		local15 += 1

		INSN_1815D8FC7:
		  = local15.

		INSN_1815D9003:
		handle += handle
		 += 312
		 += constant13

		INSN_1815D901F:
		 += 20
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815D9032:

		if (constant17 == 0)
            goto INSN_1815D90C2
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_1815D9079
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_1815D90A6
        endif
		local18 += 1

		INSN_1815D9079:
		  = local18.

		INSN_1815D90A6:
		handle += handle
		 += 312
		 += constant19

		INSN_1815D90C2:

		INSN_1815D90F3:
		local5 += 1
		return constant21

		INSN_1815D9141:
		return pos



	Generated Pseudocode:

	Declaring Type: FMOD.FILE_SEEK_CALLBACK
	System.IAsyncResult BeginInvoke(System.IntPtr handle, System.UInt32 pos, System.IntPtr userdata, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: FMOD.FILE_SEEK_CALLBACK
	FMOD.RESULT EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()



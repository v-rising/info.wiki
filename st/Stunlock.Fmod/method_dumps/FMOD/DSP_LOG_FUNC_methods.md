Type: DSP_LOG_FUNC


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_LOG_FUNC
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_LOG_FUNC
	System.Void Invoke(FMOD.DEBUG_FLAGS level, System.IntPtr file, System.Int32 line, System.IntPtr function, System.IntPtr format)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local8 = 1
		endif
        
		ulong local9 = 0

		if (local8 == 0)
            goto INSN_1815CAC0A
        endif
		System.Int64 local11 = 0xFFFF
		  = local9.
		  = local9.
		  = local9.

		if ( != local11)
            goto INSN_1815CA91E
        endif
		throw new System.ExecutionEngineException()

		INSN_1815CA91E:

		if (local12 == 0)
            goto INSN_1815CA977
        endif

		if ( != 5)
            goto INSN_1815CA951
        endif

		INSN_1815CA951:

		INSN_1815CA977:

		if ( == 0)
            goto INSN_1815CABAB
        endif
		System.Int64 local16 = 0xFFFF

		if ( == local16)
            goto INSN_1815CA951
        endif
		  = local16.

		if (constant9 != 1)
            goto INSN_1815CA951
        endif

		if ( == 0)
            goto INSN_1815CA951
        endif

		if (local16 == 0)
            goto INSN_1815CAAC2
        endif

		if (local16 == 0)
            goto INSN_1815CAA7C
        endif
		ulong local17 = 0

		if (local17 >= file)
            goto INSN_1815CAA17
        endif
		local17 += local17

		if (constant17 == )
            goto INSN_1815CAA60
        endif
		local17 += 1

		INSN_1815CAA17:
		  = local17.

		INSN_1815CAA60:
		 += constant16
		local16 += 312
		local16 += 

		INSN_1815CAA7C:
		local17 += 20
		local17 += local17

		INSN_1815CAAC2:

		if (local16 == 0)
            goto INSN_1815CAB6F
        endif
		ulong local22 = 0

		if (local22 >= constant21)
            goto INSN_1815CAB19
        endif
		local22 += local22

		if (constant24 == local16)
            goto INSN_1815CAB53
        endif
		local22 += 1

		INSN_1815CAB19:
		  = local16.

		INSN_1815CAB53:
		file += file
		 += 312
		 += 

		INSN_1815CAB6F:
		 += 312
		 += constant20
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815CABAB:
		local9 += 1

		INSN_1815CAC0A:
		return



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_LOG_FUNC
	System.IAsyncResult BeginInvoke(FMOD.DEBUG_FLAGS level, System.IntPtr file, System.Int32 line, System.IntPtr function, System.IntPtr format, System.AsyncCallback callback, System.Object object)
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_LOG_FUNC
	System.Void EndInvoke(System.IAsyncResult result)



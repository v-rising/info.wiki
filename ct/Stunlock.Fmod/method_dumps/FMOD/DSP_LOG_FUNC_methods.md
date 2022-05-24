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
            goto INSN_182FE64FA
        endif
		System.Int64 local11 = 0xFFFF
		  = local9.
		  = local9.
		  = local9.

		if ( != local11)
            goto INSN_182FE620E
        endif
		throw new System.ExecutionEngineException()

		INSN_182FE620E:

		if (local12 == 0)
            goto INSN_182FE6267
        endif

		if ( != 5)
            goto INSN_182FE6241
        endif

		INSN_182FE6241:

		INSN_182FE6267:

		if ( == 0)
            goto INSN_182FE649B
        endif
		System.Int64 local16 = 0xFFFF

		if ( == local16)
            goto INSN_182FE6241
        endif
		  = local16.

		if (constant9 != 1)
            goto INSN_182FE6241
        endif

		if ( == 0)
            goto INSN_182FE6241
        endif

		if (local16 == 0)
            goto INSN_182FE63B2
        endif

		if (local16 == 0)
            goto INSN_182FE636C
        endif
		ulong local17 = 0

		if (local17 >= file)
            goto INSN_182FE6307
        endif
		local17 += local17

		if (constant17 == )
            goto INSN_182FE6350
        endif
		local17 += 1

		INSN_182FE6307:
		  = local17.

		INSN_182FE6350:
		 += constant16
		local16 += 312
		local16 += 

		INSN_182FE636C:
		local17 += 20
		local17 += local17

		INSN_182FE63B2:

		if (local16 == 0)
            goto INSN_182FE645F
        endif
		ulong local22 = 0

		if (local22 >= constant21)
            goto INSN_182FE6409
        endif
		local22 += local22

		if (constant24 == local16)
            goto INSN_182FE6443
        endif
		local22 += 1

		INSN_182FE6409:
		  = local16.

		INSN_182FE6443:
		file += file
		 += 312
		 += 

		INSN_182FE645F:
		 += 312
		 += constant20
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FE649B:
		local9 += 1

		INSN_182FE64FA:
		return



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_LOG_FUNC
	System.IAsyncResult BeginInvoke(FMOD.DEBUG_FLAGS level, System.IntPtr file, System.Int32 line, System.IntPtr function, System.IntPtr format, System.AsyncCallback callback, System.Object object)
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_LOG_FUNC
	System.Void EndInvoke(System.IAsyncResult result)



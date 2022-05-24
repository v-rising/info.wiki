Type: CB_3D_ROLLOFF_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.CB_3D_ROLLOFF_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.CB_3D_ROLLOFF_CALLBACK
	System.Single Invoke(System.IntPtr channelcontrol, System.Single distance)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_1815B6C81
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_1815B6A3E
        endif
		throw new System.ExecutionEngineException()

		INSN_1815B6A3E:

		if (local9 == 0)
            goto INSN_1815B6A64
        endif

		if ( != 2)
            goto INSN_1815B6C36
        endif

		INSN_1815B6A64:

		if ( == 0)
            goto INSN_1815B6C36
        endif

		if ( == local8)
            goto INSN_1815B6C36
        endif
		  = local9.

		if (channelcontrol != 1)
            goto INSN_1815B6C36
        endif

		if ( == 0)
            goto INSN_1815B6C36
        endif

		if (local9 == 0)
            goto INSN_1815B6B7F
        endif

		if (local9 == 0)
            goto INSN_1815B6B4A
        endif
		ulong local10 = 0

		if (local10 >= )
            goto INSN_1815B6AF7
        endif
		local10 += local10

		if ("{il2cpp array field il2cppMethodInfo->}" == )
            goto INSN_1815B6B2E
        endif
		local10 += 1

		INSN_1815B6AF7:
		  = local10.
		System.Int64 local11 = 0xFFFF

		INSN_1815B6B2E:
		channelcontrol += channelcontrol
		local11 += 312
		local11 += 

		INSN_1815B6B4A:
		local11 += 20
		local11 += local11

		INSN_1815B6B7F:

		if (local11 == 0)
            goto INSN_1815B6C0B
        endif
		ulong local13 = 0

		if (local13 >= )
            goto INSN_1815B6BC9
        endif
		local13 += local13

		if (constant16 == local11)
            goto INSN_1815B6BEE
        endif
		local13 += 1

		INSN_1815B6BC9:
		  = local11.
		System.Int64 local14 = 0xFFFF

		INSN_1815B6BEE:
		local14 += 312
		local14 += 

		INSN_1815B6C0B:

		INSN_1815B6C36:
		local6 += 1
		return 

		INSN_1815B6C81:
		ulong local16 = 0
		return local16



	Generated Pseudocode:

	Declaring Type: FMOD.CB_3D_ROLLOFF_CALLBACK
	System.IAsyncResult BeginInvoke(System.IntPtr channelcontrol, System.Single distance, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: FMOD.CB_3D_ROLLOFF_CALLBACK
	System.Single EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()



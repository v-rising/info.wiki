Type: OnAudioDataRawFunc


	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FMOD_AudioRecodingDSP/OnAudioDataRawFunc
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FMOD_AudioRecodingDSP/OnAudioDataRawFunc
	System.Boolean Invoke(System.Int32 channels, System.IntPtr buffer, System.UInt32 length)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_184563421
        endif
		System.Int64 local9 = 0xFFFF
		System.Delegate local10 = delegates[1]
		System.Delegate local11 = delegates[0]

		if (local10.method_info != local9)
            goto INSN_1845631DE
        endif
		throw new System.ExecutionEngineException()

		INSN_1845631DE:

		if (local12 == 0)
            goto INSN_184563207
        endif

		if ( != 3)
            goto INSN_1845633D3
        endif

		INSN_184563207:

		if (local11 == 0)
            goto INSN_1845633D3
        endif
		System.Int64 local13 = 0xFFFF

		if (local10.method_info == local13)
            goto INSN_1845633D3
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (channels != 1)
            goto INSN_1845633D3
        endif

		if ( == 0)
            goto INSN_1845633D3
        endif

		if (constant8 == 0)
            goto INSN_184563312
        endif

		if (constant8 == 0)
            goto INSN_1845632FF
        endif
		ulong local15 = 0

		if (local15 >= local17)
            goto INSN_1845632A7
        endif
		local15 += local15

		if (local15 == local17)
            goto INSN_1845632E3
        endif
		local15 += 1

		INSN_1845632A7:
		  = local15.

		INSN_1845632E3:
		channels += channels
		 += 312
		 += constant13

		INSN_1845632FF:
		 += 20
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_184563312:

		if (constant17 == 0)
            goto INSN_1845633A2
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_184563359
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_184563386
        endif
		local18 += 1

		INSN_184563359:
		  = local18.

		INSN_184563386:
		channels += channels
		 += 312
		 += constant19

		INSN_1845633A2:

		INSN_1845633D3:
		local7 += 1
		return constant21

		INSN_184563421:
		ulong local22 = 0
		return local22



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FMOD_AudioRecodingDSP/OnAudioDataRawFunc
	System.IAsyncResult BeginInvoke(System.Int32 channels, System.IntPtr buffer, System.UInt32 length, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FMOD_AudioRecodingDSP/OnAudioDataRawFunc
	System.Boolean EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()



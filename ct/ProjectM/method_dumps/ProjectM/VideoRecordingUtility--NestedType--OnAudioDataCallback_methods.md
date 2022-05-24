Type: OnAudioDataCallback


	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility/OnAudioDataCallback
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility/OnAudioDataCallback
	System.Void Invoke(System.Single[] data, System.Int32 channels)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_18186DFEA
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_18186DC8F
        endif
		throw new System.ExecutionEngineException()

		INSN_18186DC8F:

		if (local9 == 0)
            goto INSN_18186DCBB
        endif

		if (local5 == 2)
            goto INSN_18186DFB9
        endif

		INSN_18186DCBB:

		if (local5 == 2)
            goto INSN_18186DDDE
        endif

		if ( == local8)
            goto INSN_18186DFB9
        endif

		if ( == 0)
            goto INSN_18186DFB9
        endif

		if (local9 == 0)
            goto INSN_18186DD98
        endif

		if (local9 == 0)
            goto INSN_18186DD6C
        endif
		ulong local10 = 0

		if (local10 >= local11)
            goto INSN_18186DD37
        endif
		local10 += local10

		if (local10 == local11)
            goto INSN_18186DD4C
        endif
		local10 += 1

		INSN_18186DD37:
		  = local10.

		INSN_18186DD4C:
		local10 += local10
		local10 += 312
		local10 += constant11
		  = local10.

		INSN_18186DD6C:
		data += 20
		data += data
		System.Single local12 = data[]
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18186DD98:

		if (constant13 == 0)
            goto INSN_18186DDBA
        endif

		INSN_18186DDBA:
		channels += channels

		[instruction error - managed method being called is null]

		INSN_18186DDDE:

		if ( == 0)
            goto INSN_18186DFB9
        endif

		if ( == local8)
            goto INSN_18186DCA8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (data != 1)
            goto INSN_18186DCA8
        endif

		if ( == 0)
            goto INSN_18186DCA8
        endif

		if (constant15 == 0)
            goto INSN_18186DF03
        endif

		if (constant15 == 0)
            goto INSN_18186DECC
        endif
		ulong local13 = 0

		if (local13 >= local14)
            goto INSN_18186DE77
        endif
		local13 += local13

		if (local13 == local14)
            goto INSN_18186DEAF
        endif
		local13 += 1

		INSN_18186DE77:
		  = local13.
		System.Int64 local15 = 0xFFFF

		INSN_18186DEAF:
		data += data
		local15 += 312
		local15 += constant11

		INSN_18186DECC:
		local15 += 20
		local15 += local15

		INSN_18186DF03:

		if (local15 == 0)
            goto INSN_18186DF8C
        endif
		ulong local17 = 0

		if (local17 >= local18)
            goto INSN_18186DF49
        endif
		local17 += local17

		if (local17 == local18)
            goto INSN_18186DF6F
        endif
		local17 += 1

		INSN_18186DF49:
		  = local15.
		System.Int64 local19 = 0xFFFF

		INSN_18186DF6F:
		channels += channels
		local19 += 312
		local19 += constant11

		INSN_18186DF8C:
		local19 += 312
		local18 += local19
		  = local18.

		INSN_18186DFB9:
		local6 += 1

		INSN_18186DFEA:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility/OnAudioDataCallback
	System.IAsyncResult BeginInvoke(System.Single[] data, System.Int32 channels, System.AsyncCallback callback, System.Object object)
		return Int32



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility/OnAudioDataCallback
	System.Void EndInvoke(System.IAsyncResult result)



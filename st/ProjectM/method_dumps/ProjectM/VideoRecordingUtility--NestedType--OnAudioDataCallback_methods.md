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
            goto INSN_18468DFFA
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_18468DC9F
        endif
		throw new System.ExecutionEngineException()

		INSN_18468DC9F:

		if (local9 == 0)
            goto INSN_18468DCCB
        endif

		if (local5 == 2)
            goto INSN_18468DFC9
        endif

		INSN_18468DCCB:

		if (local5 == 2)
            goto INSN_18468DDEE
        endif

		if ( == local8)
            goto INSN_18468DFC9
        endif

		if ( == 0)
            goto INSN_18468DFC9
        endif

		if (local9 == 0)
            goto INSN_18468DDA8
        endif

		if (local9 == 0)
            goto INSN_18468DD7C
        endif
		ulong local10 = 0

		if (local10 >= local11)
            goto INSN_18468DD47
        endif
		local10 += local10

		if (local10 == local11)
            goto INSN_18468DD5C
        endif
		local10 += 1

		INSN_18468DD47:
		  = local10.

		INSN_18468DD5C:
		local10 += local10
		local10 += 312
		local10 += constant11
		  = local10.

		INSN_18468DD7C:
		data += 20
		data += data
		System.Single local12 = data[]
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18468DDA8:

		if (constant13 == 0)
            goto INSN_18468DDCA
        endif

		INSN_18468DDCA:
		channels += channels

		[instruction error - managed method being called is null]

		INSN_18468DDEE:

		if ( == 0)
            goto INSN_18468DFC9
        endif

		if ( == local8)
            goto INSN_18468DCB8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (data != 1)
            goto INSN_18468DCB8
        endif

		if ( == 0)
            goto INSN_18468DCB8
        endif

		if (constant15 == 0)
            goto INSN_18468DF13
        endif

		if (constant15 == 0)
            goto INSN_18468DEDC
        endif
		ulong local13 = 0

		if (local13 >= local14)
            goto INSN_18468DE87
        endif
		local13 += local13

		if (local13 == local14)
            goto INSN_18468DEBF
        endif
		local13 += 1

		INSN_18468DE87:
		  = local13.
		System.Int64 local15 = 0xFFFF

		INSN_18468DEBF:
		data += data
		local15 += 312
		local15 += constant11

		INSN_18468DEDC:
		local15 += 20
		local15 += local15

		INSN_18468DF13:

		if (local15 == 0)
            goto INSN_18468DF9C
        endif
		ulong local17 = 0

		if (local17 >= local18)
            goto INSN_18468DF59
        endif
		local17 += local17

		if (local17 == local18)
            goto INSN_18468DF7F
        endif
		local17 += 1

		INSN_18468DF59:
		  = local15.
		System.Int64 local19 = 0xFFFF

		INSN_18468DF7F:
		channels += channels
		local19 += 312
		local19 += constant11

		INSN_18468DF9C:
		local19 += 312
		local18 += local19
		  = local18.

		INSN_18468DFC9:
		local6 += 1

		INSN_18468DFFA:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility/OnAudioDataCallback
	System.IAsyncResult BeginInvoke(System.Single[] data, System.Int32 channels, System.AsyncCallback callback, System.Object object)
		return Int32



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility/OnAudioDataCallback
	System.Void EndInvoke(System.IAsyncResult result)



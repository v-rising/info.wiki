Type: OnAudioDataCallback


	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FMOD_AudioRecodingDSP/OnAudioDataCallback
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FMOD_AudioRecodingDSP/OnAudioDataCallback
	System.Boolean Invoke(System.Single[] data, System.Int32 channels)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_1812C8B8F
        endif
		System.Int64 local8 = 0xFFFF
		System.Delegate local9 = delegates[1]
		System.Delegate local10 = delegates[0]

		if (local9.method_info != local8)
            goto INSN_1812C878E
        endif
		throw new System.ExecutionEngineException()

		INSN_1812C878E:
		  = local9.

		if (local11 == 0)
            goto INSN_1812C87BA
        endif

		if (local9 == 2)
            goto INSN_1812C8B4F
        endif

		INSN_1812C87BA:

		if (local10 == 2)
            goto INSN_1812C8978
        endif
		System.Int64 local12 = 0xFFFF

		if (local9.method_info == local12)
            goto INSN_1812C8B4F
        endif

		if ( == 0)
            goto INSN_1812C8B4F
        endif
		System.Reflection.MethodInfo method_info = local9.method_info

		if (local12 == 0)
            goto INSN_1812C88BF
        endif

		if (local12 == 0)
            goto INSN_1812C8892
        endif

		if (local6 >= local15)
            goto INSN_1812C8847
        endif
		local6 += local6

		if (local6 == local15)
            goto INSN_1812C8876
        endif
		local6 += 1

		INSN_1812C8847:
		  = local6.

		INSN_1812C8876:
		channels += channels
		method_info += constant11

		INSN_1812C8892:
		method_info += method_info
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1812C88BF:

		if (constant14 == 0)
            goto INSN_1812C8952
        endif

		if (local6 >= local16)
            goto INSN_1812C8907
        endif
		local6 += local6

		if (local6 == local16)
            goto INSN_1812C8927
        endif
		local6 += 1

		INSN_1812C8907:
		  = local6.

		INSN_1812C8927:
		channels += channels
		method_info += constant16
		  = method_info.

		INSN_1812C8952:
		 += 312
		 += method_info
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1812C8978:

		if (method_info == 0)
            goto INSN_1812C8B4F
        endif
		System.Int64 local17 = 0xFFFF

		if (local9.method_info == local17)
            goto INSN_1812C87A7
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (data != 1)
            goto INSN_1812C87A7
        endif

		if ( == 0)
            goto INSN_1812C87A7
        endif

		if (constant20 == 0)
            goto INSN_1812C8A99
        endif

		if (constant20 == 0)
            goto INSN_1812C8A67
        endif
		ulong local19 = 0

		if (local19 >= local21)
            goto INSN_1812C8A17
        endif
		local19 += local19

		if (local19 == local21)
            goto INSN_1812C8A4B
        endif
		local19 += 1

		INSN_1812C8A17:
		  = local19.
		ulong local22 = 0

		INSN_1812C8A4B:
		data += data
		local22 += 312
		local22 += constant25

		INSN_1812C8A67:
		local22 += 20
		local22 += local22
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1812C8A99:

		if (constant28 == 0)
            goto INSN_1812C8B27
        endif
		ulong local24 = 0

		if (local24 >= local25)
            goto INSN_1812C8AE9
        endif
		local24 += local24

		if (local24 == local25)
            goto INSN_1812C8B0B
        endif
		local24 += 1

		INSN_1812C8AE9:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local26 = 0

		INSN_1812C8B0B:
		channels += channels
		local26 += 312
		local26 += constant30

		INSN_1812C8B27:
		local26 += 312
		 += local26
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1812C8B4F:
		local6 += 1
		return local26

		INSN_1812C8B8F:
		ulong local29 = 0
		return local29



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FMOD_AudioRecodingDSP/OnAudioDataCallback
	System.IAsyncResult BeginInvoke(System.Single[] data, System.Int32 channels, System.AsyncCallback callback, System.Object object)
		return Int32



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.FMOD_AudioRecodingDSP/OnAudioDataCallback
	System.Boolean EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()



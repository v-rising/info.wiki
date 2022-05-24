Type: NewMessageCallbackDelegate


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Native/NewMessageCallbackDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Native/NewMessageCallbackDelegate
	System.Void Invoke(Stunlock.Network.Steam.Wrapper.SteamMessageInfo messageInfo, System.IntPtr data)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_181E67CE4
        endif
		System.Int64 local7 = 0xFFFF
		System.Delegate local8 = delegates[1]
		System.Delegate local9 = delegates[0]

		if (local8.method_info != local7)
            goto INSN_181E6797E
        endif
		throw new System.ExecutionEngineException()

		INSN_181E6797E:

		if (local10 == 0)
            goto INSN_181E679DB
        endif
		System.Int32 channel = messageInfo.Channel

		if ( != 2)
            goto INSN_181E679B5
        endif

		INSN_181E679B5:

		INSN_181E679DB:

		if (local9 == 0)
            goto INSN_181E67CAA
        endif
		System.Int64 local13 = 0xFFFF

		if (local8.method_info == local13)
            goto INSN_181E67C74
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local9 != 1)
            goto INSN_181E67C74
        endif

		if (constant10 == 0)
            goto INSN_181E67B6B
        endif

		if (constant10 == 0)
            goto INSN_181E67B03
        endif
		ulong local14 = 0
		System.Reflection.MethodInfo method_info = local8.method_info
		System.Int32 channel2 = messageInfo.Channel

		if (local14 >= local19)
            goto INSN_181E67A97
        endif
		local14 += local14

		if (local14 == local19)
            goto INSN_181E67AE7
        endif
		local14 += 1

		INSN_181E67A97:
		  = local14.

		INSN_181E67AE7:
		local8 += local8
		method_info += constant17

		INSN_181E67B03:
		System.Reflection.MethodInfo method_info2 = local8.method_info
		method_info2 += method_info2
		System.Int32 channel3 = messageInfo.Channel
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181E67B6B:

		if (constant20 == 0)
            goto INSN_181E67C36
        endif
		System.Reflection.MethodInfo method_info3 = local8.method_info
		System.Int32 channel4 = messageInfo.Channel
		ulong local24 = 0

		if (local24 >= local25)
            goto INSN_181E67BD9
        endif
		local24 += local24

		if (local24 == local25)
            goto INSN_181E67C1A
        endif
		local24 += 1

		INSN_181E67BD9:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181E67C1A:
		data += data
		method_info3 += constant22

		INSN_181E67C36:
		System.Reflection.MethodInfo method_info4 = local8.method_info
		 += method_info4
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181E67C74:

		INSN_181E67CAA:
		local6 += 1

		INSN_181E67CE4:
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Native/NewMessageCallbackDelegate
	System.IAsyncResult BeginInvoke(Stunlock.Network.Steam.Wrapper.SteamMessageInfo messageInfo, System.IntPtr data, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Native/NewMessageCallbackDelegate
	System.Void EndInvoke(System.IAsyncResult result)



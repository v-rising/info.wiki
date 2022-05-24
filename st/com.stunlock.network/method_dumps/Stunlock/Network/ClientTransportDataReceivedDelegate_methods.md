Type: ClientTransportDataReceivedDelegate


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientTransportDataReceivedDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientTransportDataReceivedDelegate
	System.Void Invoke(Stunlock.Network.NetBufferIn& incomingMessage)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_18450ABF5
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_18450AAFE
        endif
		throw new System.ExecutionEngineException()

		INSN_18450AAFE:

		if (local7 == 0)
            goto INSN_18450AB28
        endif

		if ( != 1)
            goto INSN_18450AB18
        endif

		INSN_18450AB18:

		INSN_18450AB28:

		if ( == 0)
            goto INSN_18450ABCC
        endif
		System.Int64 local8 = 0xFFFF

		if ( == local8)
            goto INSN_18450AB18
        endif
		  = local8.

		if (incomingMessage != 1)
            goto INSN_18450AB18
        endif

		if ( == 0)
            goto INSN_18450AB18
        endif

		if (local8 == 0)
            goto INSN_18450AB87
        endif

		if (local8 == 0)
            goto INSN_18450AB80
        endif

		INSN_18450AB80:

		INSN_18450AB87:

		if (local8 == 0)
            goto INSN_18450ABAA
        endif

		INSN_18450ABAA:
		local8 += local8

		INSN_18450ABCC:
		local5 += 1
		System.Int64 local9 = 0xFFFF

		INSN_18450ABF5:
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientTransportDataReceivedDelegate
	System.IAsyncResult BeginInvoke(Stunlock.Network.NetBufferIn& incomingMessage, System.AsyncCallback callback, System.Object object)
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientTransportDataReceivedDelegate
	System.Void EndInvoke(Stunlock.Network.NetBufferIn& incomingMessage, System.IAsyncResult result)
		return



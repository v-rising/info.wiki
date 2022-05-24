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
            goto INSN_185E4EB35
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_185E4EA3E
        endif
		throw new System.ExecutionEngineException()

		INSN_185E4EA3E:

		if (local7 == 0)
            goto INSN_185E4EA68
        endif

		if ( != 1)
            goto INSN_185E4EA58
        endif

		INSN_185E4EA58:

		INSN_185E4EA68:

		if ( == 0)
            goto INSN_185E4EB0C
        endif
		System.Int64 local8 = 0xFFFF

		if ( == local8)
            goto INSN_185E4EA58
        endif
		  = local8.

		if (incomingMessage != 1)
            goto INSN_185E4EA58
        endif

		if ( == 0)
            goto INSN_185E4EA58
        endif

		if (local8 == 0)
            goto INSN_185E4EAC7
        endif

		if (local8 == 0)
            goto INSN_185E4EAC0
        endif

		INSN_185E4EAC0:

		INSN_185E4EAC7:

		if (local8 == 0)
            goto INSN_185E4EAEA
        endif

		INSN_185E4EAEA:
		local8 += local8

		INSN_185E4EB0C:
		local5 += 1
		System.Int64 local9 = 0xFFFF

		INSN_185E4EB35:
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



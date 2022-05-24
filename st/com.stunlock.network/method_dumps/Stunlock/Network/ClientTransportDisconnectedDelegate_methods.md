Type: ClientTransportDisconnectedDelegate


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientTransportDisconnectedDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientTransportDisconnectedDelegate
	System.Void Invoke(Stunlock.Network.ConnectionStatusChangeReason changeReason, System.String extraData)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_18450AEC2
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_18450ADAE
        endif
		throw new System.ExecutionEngineException()

		INSN_18450ADAE:

		if (local8 == 0)
            goto INSN_18450ADE7
        endif

		if ( != 2)
            goto INSN_18450ADD2
        endif

		INSN_18450ADD2:

		INSN_18450ADE7:

		if ( == 0)
            goto INSN_18450AE8E
        endif
		System.Int64 local9 = 0xFFFF

		if ( == local9)
            goto INSN_18450ADD2
        endif
		  = local9.

		if (constant7 != 1)
            goto INSN_18450ADD2
        endif

		if ( == 0)
            goto INSN_18450ADD2
        endif

		if (local9 == 0)
            goto INSN_18450AE4C
        endif

		if (local9 == 0)
            goto INSN_18450AE45
        endif

		INSN_18450AE45:

		INSN_18450AE4C:

		if (local9 == 0)
            goto INSN_18450AE77
        endif

		INSN_18450AE77:

		INSN_18450AE8E:
		local6 += 1
		System.Int64 local10 = 0xFFFF

		INSN_18450AEC2:
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientTransportDisconnectedDelegate
	System.IAsyncResult BeginInvoke(Stunlock.Network.ConnectionStatusChangeReason changeReason, System.String extraData, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientTransportDisconnectedDelegate
	System.Void EndInvoke(System.IAsyncResult result)



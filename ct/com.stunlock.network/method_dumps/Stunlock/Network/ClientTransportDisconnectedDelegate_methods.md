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
            goto INSN_185E4EE02
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_185E4ECEE
        endif
		throw new System.ExecutionEngineException()

		INSN_185E4ECEE:

		if (local8 == 0)
            goto INSN_185E4ED27
        endif

		if ( != 2)
            goto INSN_185E4ED12
        endif

		INSN_185E4ED12:

		INSN_185E4ED27:

		if ( == 0)
            goto INSN_185E4EDCE
        endif
		System.Int64 local9 = 0xFFFF

		if ( == local9)
            goto INSN_185E4ED12
        endif
		  = local9.

		if (constant7 != 1)
            goto INSN_185E4ED12
        endif

		if ( == 0)
            goto INSN_185E4ED12
        endif

		if (local9 == 0)
            goto INSN_185E4ED8C
        endif

		if (local9 == 0)
            goto INSN_185E4ED85
        endif

		INSN_185E4ED85:

		INSN_185E4ED8C:

		if (local9 == 0)
            goto INSN_185E4EDB7
        endif

		INSN_185E4EDB7:

		INSN_185E4EDCE:
		local6 += 1
		System.Int64 local10 = 0xFFFF

		INSN_185E4EE02:
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientTransportDisconnectedDelegate
	System.IAsyncResult BeginInvoke(Stunlock.Network.ConnectionStatusChangeReason changeReason, System.String extraData, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientTransportDisconnectedDelegate
	System.Void EndInvoke(System.IAsyncResult result)



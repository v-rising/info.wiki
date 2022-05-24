Type: ServerUserDisconnectedDelegate


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerUserDisconnectedDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerUserDisconnectedDelegate
	System.Void Invoke(Stunlock.Network.NetConnectionId netConnectionId, Stunlock.Network.ConnectionStatusChangeReason changeReason, System.String extraData)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_184514C22
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_18451498E
        endif
		throw new System.ExecutionEngineException()

		INSN_18451498E:

		if (local10 == 0)
            goto INSN_1845149C0
        endif

		if (local9 == 3)
            goto INSN_184514BE6
        endif

		INSN_1845149C0:

		if (local9 == 3)
            goto INSN_184514A76
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_184514BE6
        endif

		if ( == 0)
            goto INSN_184514BE6
        endif

		if (local11 == 0)
            goto INSN_184514A21
        endif

		if (local11 == 0)
            goto INSN_184514A17
        endif

		INSN_184514A17:

		INSN_184514A21:

		if (local11 == 0)
            goto INSN_184514A4D
        endif

		INSN_184514A4D:
		local11 += local11

		[instruction error - managed method being called is null]

		INSN_184514A76:

		if ( == 0)
            goto INSN_184514BE6
        endif
		System.Int64 local12 = 0xFFFF

		if ( == local12)
            goto INSN_1845149A7
        endif
		  = local12.

		if (netConnectionId != 1)
            goto INSN_1845149A7
        endif

		if ( == 0)
            goto INSN_1845149A7
        endif

		if (local12 == 0)
            goto INSN_184514B85
        endif

		if (local12 == 0)
            goto INSN_184514B71
        endif
		ulong local13 = 0

		if (local13 >= extraData)
            goto INSN_184514B17
        endif
		local13 += local13

		if (constant18 == local11)
            goto INSN_184514B54
        endif
		local13 += 1

		INSN_184514B17:
		  = local13.

		INSN_184514B54:
		netConnectionId += netConnectionId
		 += 312
		 += 

		INSN_184514B71:
		 += 20
		 += constant20

		INSN_184514B85:

		if (constant20 == 0)
            goto INSN_184514BB4
        endif

		INSN_184514BB4:

		INSN_184514BE6:
		local7 += 1

		INSN_184514C22:
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerUserDisconnectedDelegate
	System.IAsyncResult BeginInvoke(Stunlock.Network.NetConnectionId netConnectionId, Stunlock.Network.ConnectionStatusChangeReason changeReason, System.String extraData, System.AsyncCallback callback, System.Object object)
		return ConnectionStatusChangeReason



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerUserDisconnectedDelegate
	System.Void EndInvoke(System.IAsyncResult result)



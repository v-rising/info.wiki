Type: ServerTransportUserDisconnectedDelegate


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerTransportUserDisconnectedDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerTransportUserDisconnectedDelegate
	System.Void Invoke(Stunlock.Network.ConnectionStatusChangeReason changeReason, Stunlock.Network.NetConnectionId netConnectionId, System.String extraData)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_184514848
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_1845145BE
        endif
		throw new System.ExecutionEngineException()

		INSN_1845145BE:

		if (local10 == 0)
            goto INSN_184514605
        endif

		if ( != 3)
            goto INSN_1845145E8
        endif

		INSN_1845145E8:

		INSN_184514605:

		if ( == 0)
            goto INSN_184514809
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_1845145E8
        endif
		  = local11.

		if (constant7 != 1)
            goto INSN_1845145E8
        endif

		if ( == 0)
            goto INSN_1845145E8
        endif

		if (local11 == 0)
            goto INSN_184514733
        endif

		if (local11 == 0)
            goto INSN_1845146F5
        endif
		ulong local12 = 0

		if (local12 >= netConnectionId)
            goto INSN_184514699
        endif
		local12 += local12

		if (constant15 == )
            goto INSN_1845146D9
        endif
		local12 += 1

		INSN_184514699:
		  = local12.

		INSN_1845146D9:
		 += constant14
		local11 += 312
		local11 += 

		INSN_1845146F5:
		local12 += 20
		local12 += local12

		INSN_184514733:

		if (local11 == 0)
            goto INSN_1845147D6
        endif
		ulong local13 = 0

		if (local13 >= constant19)
            goto INSN_184514789
        endif
		local13 += local13

		if (constant22 == local11)
            goto INSN_1845147BA
        endif
		local13 += 1

		INSN_184514789:
		  = local11.

		INSN_1845147BA:
		netConnectionId += netConnectionId
		 += 312
		 += 

		INSN_1845147D6:
		 += 312
		 += constant18
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_184514809:
		local7 += 1

		INSN_184514848:
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerTransportUserDisconnectedDelegate
	System.IAsyncResult BeginInvoke(Stunlock.Network.ConnectionStatusChangeReason changeReason, Stunlock.Network.NetConnectionId netConnectionId, System.String extraData, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerTransportUserDisconnectedDelegate
	System.Void EndInvoke(System.IAsyncResult result)



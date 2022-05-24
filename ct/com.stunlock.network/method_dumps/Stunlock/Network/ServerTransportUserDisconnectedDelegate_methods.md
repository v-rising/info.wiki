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
            goto INSN_185E58788
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_185E584FE
        endif
		throw new System.ExecutionEngineException()

		INSN_185E584FE:

		if (local10 == 0)
            goto INSN_185E58545
        endif

		if ( != 3)
            goto INSN_185E58528
        endif

		INSN_185E58528:

		INSN_185E58545:

		if ( == 0)
            goto INSN_185E58749
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_185E58528
        endif
		  = local11.

		if (constant7 != 1)
            goto INSN_185E58528
        endif

		if ( == 0)
            goto INSN_185E58528
        endif

		if (local11 == 0)
            goto INSN_185E58673
        endif

		if (local11 == 0)
            goto INSN_185E58635
        endif
		ulong local12 = 0

		if (local12 >= netConnectionId)
            goto INSN_185E585D9
        endif
		local12 += local12

		if (constant15 == )
            goto INSN_185E58619
        endif
		local12 += 1

		INSN_185E585D9:
		  = local12.

		INSN_185E58619:
		 += constant14
		local11 += 312
		local11 += 

		INSN_185E58635:
		local12 += 20
		local12 += local12

		INSN_185E58673:

		if (local11 == 0)
            goto INSN_185E58716
        endif
		ulong local13 = 0

		if (local13 >= constant19)
            goto INSN_185E586C9
        endif
		local13 += local13

		if (constant22 == local11)
            goto INSN_185E586FA
        endif
		local13 += 1

		INSN_185E586C9:
		  = local11.

		INSN_185E586FA:
		netConnectionId += netConnectionId
		 += 312
		 += 

		INSN_185E58716:
		 += 312
		 += constant18
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_185E58749:
		local7 += 1

		INSN_185E58788:
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerTransportUserDisconnectedDelegate
	System.IAsyncResult BeginInvoke(Stunlock.Network.ConnectionStatusChangeReason changeReason, Stunlock.Network.NetConnectionId netConnectionId, System.String extraData, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerTransportUserDisconnectedDelegate
	System.Void EndInvoke(System.IAsyncResult result)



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
            goto INSN_185E58B62
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_185E588CE
        endif
		throw new System.ExecutionEngineException()

		INSN_185E588CE:

		if (local10 == 0)
            goto INSN_185E58900
        endif

		if (local9 == 3)
            goto INSN_185E58B26
        endif

		INSN_185E58900:

		if (local9 == 3)
            goto INSN_185E589B6
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_185E58B26
        endif

		if ( == 0)
            goto INSN_185E58B26
        endif

		if (local11 == 0)
            goto INSN_185E58961
        endif

		if (local11 == 0)
            goto INSN_185E58957
        endif

		INSN_185E58957:

		INSN_185E58961:

		if (local11 == 0)
            goto INSN_185E5898D
        endif

		INSN_185E5898D:
		local11 += local11

		[instruction error - managed method being called is null]

		INSN_185E589B6:

		if ( == 0)
            goto INSN_185E58B26
        endif
		System.Int64 local12 = 0xFFFF

		if ( == local12)
            goto INSN_185E588E7
        endif
		  = local12.

		if (netConnectionId != 1)
            goto INSN_185E588E7
        endif

		if ( == 0)
            goto INSN_185E588E7
        endif

		if (local12 == 0)
            goto INSN_185E58AC5
        endif

		if (local12 == 0)
            goto INSN_185E58AB1
        endif
		ulong local13 = 0

		if (local13 >= extraData)
            goto INSN_185E58A57
        endif
		local13 += local13

		if (constant18 == local11)
            goto INSN_185E58A94
        endif
		local13 += 1

		INSN_185E58A57:
		  = local13.

		INSN_185E58A94:
		netConnectionId += netConnectionId
		 += 312
		 += 

		INSN_185E58AB1:
		 += 20
		 += constant20

		INSN_185E58AC5:

		if (constant20 == 0)
            goto INSN_185E58AF4
        endif

		INSN_185E58AF4:

		INSN_185E58B26:
		local7 += 1

		INSN_185E58B62:
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerUserDisconnectedDelegate
	System.IAsyncResult BeginInvoke(Stunlock.Network.NetConnectionId netConnectionId, Stunlock.Network.ConnectionStatusChangeReason changeReason, System.String extraData, System.AsyncCallback callback, System.Object object)
		return ConnectionStatusChangeReason



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerUserDisconnectedDelegate
	System.Void EndInvoke(System.IAsyncResult result)



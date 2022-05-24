Type: OnReadFileDataCallbackInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallbackInternal
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallbackInternal
	Epic.OnlineServices.PlayerDataStorage.ReadResult Invoke(System.IntPtr data)
		System.Delegate[] delegates = this.delegates
		ulong local3 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        

		if (local5 == 0)
            goto INSN_181A24C02
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_181A24AFE
        endif
		throw new System.ExecutionEngineException()

		INSN_181A24AFE:

		if (local7 == 0)
            goto INSN_181A24B21
        endif

		if ( != 1)
            goto INSN_181A24BC9
        endif

		INSN_181A24B21:

		if ( == 0)
            goto INSN_181A24BC9
        endif
		System.Int64 local8 = 0xFFFF

		if ( == local8)
            goto INSN_181A24BC9
        endif
		  = local8.

		if (data != 1)
            goto INSN_181A24BC9
        endif

		if ( == 0)
            goto INSN_181A24BC9
        endif

		if (local8 == 0)
            goto INSN_181A24B84
        endif

		if (local8 == 0)
            goto INSN_181A24B7D
        endif

		INSN_181A24B7D:

		INSN_181A24B84:

		if (local8 == 0)
            goto INSN_181A24BA7
        endif

		INSN_181A24BA7:
		local8 += local8

		INSN_181A24BC9:
		local3 += 1
		return local8

		INSN_181A24C02:
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallbackInternal
	System.IAsyncResult BeginInvoke(System.IntPtr data, System.AsyncCallback callback, System.Object object)
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallbackInternal
	Epic.OnlineServices.PlayerDataStorage.ReadResult EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()



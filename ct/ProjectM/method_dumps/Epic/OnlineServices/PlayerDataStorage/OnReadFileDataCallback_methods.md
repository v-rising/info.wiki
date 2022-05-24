Type: OnReadFileDataCallback


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallback
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallback
	Epic.OnlineServices.PlayerDataStorage.ReadResult Invoke(Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo data)
		System.Delegate[] delegates = this.delegates
		ulong local3 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        

		if (local5 == 0)
            goto INSN_1835E2238
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_1835E1F4E
        endif
		throw new System.ExecutionEngineException()

		INSN_1835E1F4E:

		if (local8 == 0)
            goto INSN_1835E1F77
        endif

		if (constant3 == 1)
            goto INSN_1835E21FE
        endif

		INSN_1835E1F77:

		if (constant3 == 1)
            goto INSN_1835E2032
        endif

		if ( == local7)
            goto INSN_1835E21FE
        endif

		if ( == 0)
            goto INSN_1835E21FE
        endif

		if (local8 == 0)
            goto INSN_1835E1FEC
        endif

		if (local8 == 0)
            goto INSN_1835E1FC1
        endif

		INSN_1835E1FC1:
		 += 20
		 += constant3
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1835E1FEC:

		if (constant11 == 0)
            goto INSN_1835E200F
        endif

		INSN_1835E200F:
		 += 312
		 += local8
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1835E2032:

		if ( == 0)
            goto INSN_1835E21FE
        endif

		if ( == local7)
            goto INSN_1835E1F67
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (data != 1)
            goto INSN_1835E1F67
        endif

		if ( == 0)
            goto INSN_1835E1F67
        endif

		if (constant11 == 0)
            goto INSN_1835E2149
        endif

		if (constant11 == 0)
            goto INSN_1835E2117
        endif
		ulong local9 = 0

		if (local9 >= constant13)
            goto INSN_1835E20C7
        endif
		local9 += local9

		if ( == null)
            goto INSN_1835E20FB
        endif
		local9 += 1

		INSN_1835E20C7:
		  = local9.
		System.Int64 local10 = 0xFFFF

		INSN_1835E20FB:
		data += data
		local10 += 312
		local10 += 

		INSN_1835E2117:
		local10 += 20
		local10 += local10
		System.Int64 local11 = 0xFFFF

		INSN_1835E2149:

		if (local10 == 0)
            goto INSN_1835E21D7
        endif
		ulong local12 = 0

		if (local12 >= )
            goto INSN_1835E2199
        endif
		local12 += local12
		local12 += 1

		INSN_1835E2199:
		  = local10.
		System.Int64 local13 = 0xFFFF
		local11 += local11
		local13 += 312
		local13 += 

		INSN_1835E21D7:
		local13 += local13

		INSN_1835E21FE:
		local3 += 1
		return local13

		INSN_1835E2238:
		return data



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallback
	System.IAsyncResult BeginInvoke(Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo data, System.AsyncCallback callback, System.Object object)
		return 



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallback
	Epic.OnlineServices.PlayerDataStorage.ReadResult EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()



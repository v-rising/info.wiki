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
            goto INSN_181A24F98
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_181A24CAE
        endif
		throw new System.ExecutionEngineException()

		INSN_181A24CAE:

		if (local8 == 0)
            goto INSN_181A24CD7
        endif

		if (constant3 == 1)
            goto INSN_181A24F5E
        endif

		INSN_181A24CD7:

		if (constant3 == 1)
            goto INSN_181A24D92
        endif

		if ( == local7)
            goto INSN_181A24F5E
        endif

		if ( == 0)
            goto INSN_181A24F5E
        endif

		if (local8 == 0)
            goto INSN_181A24D4C
        endif

		if (local8 == 0)
            goto INSN_181A24D21
        endif

		INSN_181A24D21:
		 += 20
		 += constant3
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181A24D4C:

		if (constant11 == 0)
            goto INSN_181A24D6F
        endif

		INSN_181A24D6F:
		 += 312
		 += local8
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181A24D92:

		if ( == 0)
            goto INSN_181A24F5E
        endif

		if ( == local7)
            goto INSN_181A24CC7
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (data != 1)
            goto INSN_181A24CC7
        endif

		if ( == 0)
            goto INSN_181A24CC7
        endif

		if (constant11 == 0)
            goto INSN_181A24EA9
        endif

		if (constant11 == 0)
            goto INSN_181A24E77
        endif
		ulong local9 = 0

		if (local9 >= constant13)
            goto INSN_181A24E27
        endif
		local9 += local9

		if ( == null)
            goto INSN_181A24E5B
        endif
		local9 += 1

		INSN_181A24E27:
		  = local9.
		System.Int64 local10 = 0xFFFF

		INSN_181A24E5B:
		data += data
		local10 += 312
		local10 += 

		INSN_181A24E77:
		local10 += 20
		local10 += local10
		System.Int64 local11 = 0xFFFF

		INSN_181A24EA9:

		if (local10 == 0)
            goto INSN_181A24F37
        endif
		ulong local12 = 0

		if (local12 >= )
            goto INSN_181A24EF9
        endif
		local12 += local12
		local12 += 1

		INSN_181A24EF9:
		  = local10.
		System.Int64 local13 = 0xFFFF
		local11 += local11
		local13 += 312
		local13 += 

		INSN_181A24F37:
		local13 += local13

		INSN_181A24F5E:
		local3 += 1
		return local13

		INSN_181A24F98:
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



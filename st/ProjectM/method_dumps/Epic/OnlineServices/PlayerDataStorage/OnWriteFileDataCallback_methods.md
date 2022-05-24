Type: OnWriteFileDataCallback


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallback
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallback
	Epic.OnlineServices.PlayerDataStorage.WriteResult Invoke(Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo data, System.Byte[]& outDataBuffer)
		System.Delegate[] delegates = this.delegates
		ulong local4 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        

		if (local6 == 0)
            goto INSN_18185C02F
        endif
		System.Int64 local8 = 0xFFFF
		System.Delegate local9 = delegates[1]
		System.Delegate local10 = delegates[0]

		if (local9.method_info != local8)
            goto INSN_18185BC2E
        endif
		throw new System.ExecutionEngineException()

		INSN_18185BC2E:
		  = local9.

		if (local11 == 0)
            goto INSN_18185BC5A
        endif

		if (local9 == 2)
            goto INSN_18185BFEF
        endif

		INSN_18185BC5A:

		if (local10 == 2)
            goto INSN_18185BE18
        endif
		System.Int64 local12 = 0xFFFF

		if (local9.method_info == local12)
            goto INSN_18185BFEF
        endif

		if ( == 0)
            goto INSN_18185BFEF
        endif
		System.Reflection.MethodInfo method_info = local9.method_info

		if (local12 == 0)
            goto INSN_18185BD5F
        endif

		if (local12 == 0)
            goto INSN_18185BD32
        endif

		if (local4 >= local15)
            goto INSN_18185BCE7
        endif
		local4 += local4

		if (local4 == local15)
            goto INSN_18185BD16
        endif
		local4 += 1

		INSN_18185BCE7:
		  = local4.

		INSN_18185BD16:
		outDataBuffer += outDataBuffer
		method_info += constant11

		INSN_18185BD32:
		method_info += method_info
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18185BD5F:

		if (constant14 == 0)
            goto INSN_18185BDF2
        endif

		if (local4 >= local16)
            goto INSN_18185BDA7
        endif
		local4 += local4

		if (local4 == local16)
            goto INSN_18185BDC7
        endif
		local4 += 1

		INSN_18185BDA7:
		  = local4.

		INSN_18185BDC7:
		outDataBuffer += outDataBuffer
		method_info += constant16
		  = method_info.

		INSN_18185BDF2:
		 += 312
		 += method_info
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18185BE18:

		if (method_info == 0)
            goto INSN_18185BFEF
        endif
		System.Int64 local17 = 0xFFFF

		if (local9.method_info == local17)
            goto INSN_18185BC47
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (data != 1)
            goto INSN_18185BC47
        endif

		if ( == 0)
            goto INSN_18185BC47
        endif

		if (constant20 == 0)
            goto INSN_18185BF39
        endif

		if (constant20 == 0)
            goto INSN_18185BF07
        endif
		ulong local19 = 0

		if (local19 >= local21)
            goto INSN_18185BEB7
        endif
		local19 += local19

		if (local19 == local21)
            goto INSN_18185BEEB
        endif
		local19 += 1

		INSN_18185BEB7:
		  = local19.
		ulong local22 = 0

		INSN_18185BEEB:
		data += data
		local22 += 312
		local22 += constant25

		INSN_18185BF07:
		local22 += 20
		local22 += local22
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18185BF39:

		if (constant28 == 0)
            goto INSN_18185BFC7
        endif
		ulong local24 = 0

		if (local24 >= local25)
            goto INSN_18185BF89
        endif
		local24 += local24

		if (local24 == local25)
            goto INSN_18185BFAB
        endif
		local24 += 1

		INSN_18185BF89:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local26 = 0

		INSN_18185BFAB:
		outDataBuffer += outDataBuffer
		local26 += 312
		local26 += constant30

		INSN_18185BFC7:
		local26 += 312
		 += local26
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local27 = 0

		INSN_18185BFEF:
		local4 += 1
		return local26

		INSN_18185C02F:
		return local27



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallback
	System.IAsyncResult BeginInvoke(Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo data, System.Byte[]& outDataBuffer, System.AsyncCallback callback, System.Object object)
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallback
	Epic.OnlineServices.PlayerDataStorage.WriteResult EndInvoke(System.Byte[]& outDataBuffer, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()



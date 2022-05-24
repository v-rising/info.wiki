Type: OnWriteFileDataCallbackInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal
	Epic.OnlineServices.PlayerDataStorage.WriteResult Invoke(System.IntPtr data, System.IntPtr outDataBuffer, System.UInt32& outDataWritten)
		System.Delegate[] delegates = this.delegates
		ulong local5 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        

		if (local7 == 0)
            goto INSN_1835E4161
        endif
		System.Int64 local9 = 0xFFFF
		System.Delegate local10 = delegates[1]
		System.Delegate local11 = delegates[0]

		if (local10.method_info != local9)
            goto INSN_1835E3F1E
        endif
		throw new System.ExecutionEngineException()

		INSN_1835E3F1E:

		if (local12 == 0)
            goto INSN_1835E3F47
        endif

		if ( != 3)
            goto INSN_1835E4113
        endif

		INSN_1835E3F47:

		if (local11 == 0)
            goto INSN_1835E4113
        endif
		System.Int64 local13 = 0xFFFF

		if (local10.method_info == local13)
            goto INSN_1835E4113
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (data != 1)
            goto INSN_1835E4113
        endif

		if ( == 0)
            goto INSN_1835E4113
        endif

		if (constant8 == 0)
            goto INSN_1835E4052
        endif

		if (constant8 == 0)
            goto INSN_1835E403F
        endif
		ulong local15 = 0

		if (local15 >= local17)
            goto INSN_1835E3FE7
        endif
		local15 += local15

		if (local15 == local17)
            goto INSN_1835E4023
        endif
		local15 += 1

		INSN_1835E3FE7:
		  = local15.

		INSN_1835E4023:
		data += data
		 += 312
		 += constant13

		INSN_1835E403F:
		 += 20
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1835E4052:

		if (constant17 == 0)
            goto INSN_1835E40E2
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_1835E4099
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_1835E40C6
        endif
		local18 += 1

		INSN_1835E4099:
		  = local18.

		INSN_1835E40C6:
		data += data
		 += 312
		 += constant19

		INSN_1835E40E2:

		INSN_1835E4113:
		local5 += 1
		return constant21

		INSN_1835E4161:
		return outDataBuffer



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal
	System.IAsyncResult BeginInvoke(System.IntPtr data, System.IntPtr outDataBuffer, System.UInt32& outDataWritten, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal
	Epic.OnlineServices.PlayerDataStorage.WriteResult EndInvoke(System.UInt32& outDataWritten, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()



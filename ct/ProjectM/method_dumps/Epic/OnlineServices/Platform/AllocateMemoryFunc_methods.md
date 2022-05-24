Type: AllocateMemoryFunc


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AllocateMemoryFunc
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AllocateMemoryFunc
	System.IntPtr Invoke(System.UIntPtr sizeInBytes, System.UIntPtr alignment)
		System.Delegate[] delegates = this.delegates
		ulong local4 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        

		if (local6 == 0)
            goto INSN_1822C6413
        endif
		System.Int64 local8 = 0xFFFF
		System.Delegate local9 = delegates[1]
		System.Delegate local10 = delegates[0]

		if (local9.method_info != local8)
            goto INSN_1822C61CE
        endif
		throw new System.ExecutionEngineException()

		INSN_1822C61CE:

		if (local11 == 0)
            goto INSN_1822C61F4
        endif

		if ( != 2)
            goto INSN_1822C63D2
        endif

		INSN_1822C61F4:

		if (local10 == 0)
            goto INSN_1822C63D2
        endif
		System.Int64 local12 = 0xFFFF

		if (local9.method_info == local12)
            goto INSN_1822C63D2
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (sizeInBytes != 1)
            goto INSN_1822C63D2
        endif

		if ( == 0)
            goto INSN_1822C63D2
        endif

		if (constant8 == 0)
            goto INSN_1822C631F
        endif

		if (constant8 == 0)
            goto INSN_1822C62EA
        endif
		ulong local14 = 0

		if (local14 >= local16)
            goto INSN_1822C6297
        endif
		local14 += local14

		if (local14 == local16)
            goto INSN_1822C62CE
        endif
		local14 += 1

		INSN_1822C6297:
		  = local14.

		INSN_1822C62CE:
		sizeInBytes += sizeInBytes
		 += 312
		 += constant13

		INSN_1822C62EA:
		 += 20
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1822C631F:

		if (constant17 == 0)
            goto INSN_1822C63A8
        endif
		ulong local17 = 0

		if (local17 >= local18)
            goto INSN_1822C6367
        endif
		local17 += local17

		if (local17 == local18)
            goto INSN_1822C638C
        endif
		local17 += 1

		INSN_1822C6367:
		  = local17.

		INSN_1822C638C:
		sizeInBytes += sizeInBytes
		 += 312
		 += constant20

		INSN_1822C63A8:
		 += constant22

		[instruction error - managed method being called is null]

		INSN_1822C63D2:
		local4 += 1
		System.Int64 local19 = 0xFFFF
		return constant23

		INSN_1822C6413:
		return local19



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AllocateMemoryFunc
	System.IAsyncResult BeginInvoke(System.UIntPtr sizeInBytes, System.UIntPtr alignment, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.AllocateMemoryFunc
	System.IntPtr EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()



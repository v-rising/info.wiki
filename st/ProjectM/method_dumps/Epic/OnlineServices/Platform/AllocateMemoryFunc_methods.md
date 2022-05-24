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
            goto INSN_18492C933
        endif
		System.Int64 local8 = 0xFFFF
		System.Delegate local9 = delegates[1]
		System.Delegate local10 = delegates[0]

		if (local9.method_info != local8)
            goto INSN_18492C6EE
        endif
		throw new System.ExecutionEngineException()

		INSN_18492C6EE:

		if (local11 == 0)
            goto INSN_18492C714
        endif

		if ( != 2)
            goto INSN_18492C8F2
        endif

		INSN_18492C714:

		if (local10 == 0)
            goto INSN_18492C8F2
        endif
		System.Int64 local12 = 0xFFFF

		if (local9.method_info == local12)
            goto INSN_18492C8F2
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (sizeInBytes != 1)
            goto INSN_18492C8F2
        endif

		if ( == 0)
            goto INSN_18492C8F2
        endif

		if (constant8 == 0)
            goto INSN_18492C83F
        endif

		if (constant8 == 0)
            goto INSN_18492C80A
        endif
		ulong local14 = 0

		if (local14 >= local16)
            goto INSN_18492C7B7
        endif
		local14 += local14

		if (local14 == local16)
            goto INSN_18492C7EE
        endif
		local14 += 1

		INSN_18492C7B7:
		  = local14.

		INSN_18492C7EE:
		sizeInBytes += sizeInBytes
		 += 312
		 += constant13

		INSN_18492C80A:
		 += 20
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18492C83F:

		if (constant17 == 0)
            goto INSN_18492C8C8
        endif
		ulong local17 = 0

		if (local17 >= local18)
            goto INSN_18492C887
        endif
		local17 += local17

		if (local17 == local18)
            goto INSN_18492C8AC
        endif
		local17 += 1

		INSN_18492C887:
		  = local17.

		INSN_18492C8AC:
		sizeInBytes += sizeInBytes
		 += 312
		 += constant20

		INSN_18492C8C8:
		 += constant22

		[instruction error - managed method being called is null]

		INSN_18492C8F2:
		local4 += 1
		System.Int64 local19 = 0xFFFF
		return constant23

		INSN_18492C933:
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



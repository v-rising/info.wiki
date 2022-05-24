Type: ReallocateMemoryFunc


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ReallocateMemoryFunc
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ReallocateMemoryFunc
	System.IntPtr Invoke(System.IntPtr pointer, System.UIntPtr sizeInBytes, System.UIntPtr alignment)
		System.Delegate[] delegates = this.delegates
		ulong local5 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        

		if (local7 == 0)
            goto INSN_1825B8971
        endif
		System.Int64 local9 = 0xFFFF
		System.Delegate local10 = delegates[1]
		System.Delegate local11 = delegates[0]

		if (local10.method_info != local9)
            goto INSN_1825B872E
        endif
		throw new System.ExecutionEngineException()

		INSN_1825B872E:

		if (local12 == 0)
            goto INSN_1825B8757
        endif

		if ( != 3)
            goto INSN_1825B8923
        endif

		INSN_1825B8757:

		if (local11 == 0)
            goto INSN_1825B8923
        endif
		System.Int64 local13 = 0xFFFF

		if (local10.method_info == local13)
            goto INSN_1825B8923
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (pointer != 1)
            goto INSN_1825B8923
        endif

		if ( == 0)
            goto INSN_1825B8923
        endif

		if (constant8 == 0)
            goto INSN_1825B8862
        endif

		if (constant8 == 0)
            goto INSN_1825B884F
        endif
		ulong local15 = 0

		if (local15 >= local17)
            goto INSN_1825B87F7
        endif
		local15 += local15

		if (local15 == local17)
            goto INSN_1825B8833
        endif
		local15 += 1

		INSN_1825B87F7:
		  = local15.

		INSN_1825B8833:
		pointer += pointer
		 += 312
		 += constant13

		INSN_1825B884F:
		 += 20
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1825B8862:

		if (constant17 == 0)
            goto INSN_1825B88F2
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_1825B88A9
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_1825B88D6
        endif
		local18 += 1

		INSN_1825B88A9:
		  = local18.

		INSN_1825B88D6:
		pointer += pointer
		 += 312
		 += constant19

		INSN_1825B88F2:

		INSN_1825B8923:
		local5 += 1
		return constant21

		INSN_1825B8971:
		return sizeInBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ReallocateMemoryFunc
	System.IAsyncResult BeginInvoke(System.IntPtr pointer, System.UIntPtr sizeInBytes, System.UIntPtr alignment, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Platform.ReallocateMemoryFunc
	System.IntPtr EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()



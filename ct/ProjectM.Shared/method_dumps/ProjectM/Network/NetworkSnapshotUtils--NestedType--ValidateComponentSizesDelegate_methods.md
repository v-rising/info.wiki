Type: ValidateComponentSizesDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/ValidateComponentSizesDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/ValidateComponentSizesDelegate
	System.Void Invoke()
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local3 = 1
		endif
        
		ulong local4 = 0

		if (local3 == 0)
            goto INSN_1812D54C0
        endif
		System.Int64 local5 = 0xFFFF
		System.Delegate local6 = delegates[1]
		System.Delegate local7 = delegates[0]

		if (local6.method_info != local5)
            goto INSN_1812D52BE
        endif
		throw new System.ExecutionEngineException()

		INSN_1812D52BE:

		if (local8 == 0)
            goto INSN_1812D52DE
        endif

		if ( != 0)
            goto INSN_1812D5498
        endif

		INSN_1812D52DE:

		if (local7 == 0)
            goto INSN_1812D5498
        endif

		if (local6.method_info == local5)
            goto INSN_1812D5498
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local6 != 1)
            goto INSN_1812D5498
        endif

		if ( == 0)
            goto INSN_1812D5498
        endif

		if (constant8 == 0)
            goto INSN_1812D53D7
        endif

		if (constant8 == 0)
            goto INSN_1812D53C4
        endif
		ulong local10 = 0

		if (local10 >= local12)
            goto INSN_1812D5377
        endif
		local10 += local10

		if (local10 == local12)
            goto INSN_1812D53A8
        endif
		local10 += 1

		INSN_1812D5377:
		  = local10.
		System.Int64 local13 = 0xFFFF

		INSN_1812D53A8:
		local10 += local10
		local13 += 312
		local13 += constant13

		INSN_1812D53C4:
		local13 += 20
		local13 += local13
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1812D53D7:

		if (constant16 == 0)
            goto INSN_1812D5473
        endif
		ulong local14 = 0

		if (local14 >= local15)
            goto INSN_1812D5429
        endif
		local14 += local14

		if (local14 == local15)
            goto INSN_1812D5448
        endif
		local14 += 1

		INSN_1812D5429:
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int64 local16 = 0xFFFF

		INSN_1812D5448:
		local16 += 312
		local16 += constant18
		  = local16.
		System.Int64 local17 = 0xFFFF

		INSN_1812D5473:
		local17 += 312
		 += local17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1812D5498:
		local4 += 1

		INSN_1812D54C0:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/ValidateComponentSizesDelegate
	System.IAsyncResult BeginInvoke(System.AsyncCallback callback, System.Object object)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/ValidateComponentSizesDelegate
	System.Void EndInvoke(System.IAsyncResult result)



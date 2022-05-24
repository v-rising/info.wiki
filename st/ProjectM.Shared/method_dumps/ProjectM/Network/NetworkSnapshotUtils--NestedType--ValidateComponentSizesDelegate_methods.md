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
            goto INSN_180792870
        endif
		System.Int64 local5 = 0xFFFF
		System.Delegate local6 = delegates[1]
		System.Delegate local7 = delegates[0]

		if (local6.method_info != local5)
            goto INSN_18079266E
        endif
		throw new System.ExecutionEngineException()

		INSN_18079266E:

		if (local8 == 0)
            goto INSN_18079268E
        endif

		if ( != 0)
            goto INSN_180792848
        endif

		INSN_18079268E:

		if (local7 == 0)
            goto INSN_180792848
        endif

		if (local6.method_info == local5)
            goto INSN_180792848
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local6 != 1)
            goto INSN_180792848
        endif

		if ( == 0)
            goto INSN_180792848
        endif

		if (constant8 == 0)
            goto INSN_180792787
        endif

		if (constant8 == 0)
            goto INSN_180792774
        endif
		ulong local10 = 0

		if (local10 >= local12)
            goto INSN_180792727
        endif
		local10 += local10

		if (local10 == local12)
            goto INSN_180792758
        endif
		local10 += 1

		INSN_180792727:
		  = local10.
		System.Int64 local13 = 0xFFFF

		INSN_180792758:
		local10 += local10
		local13 += 312
		local13 += constant13

		INSN_180792774:
		local13 += 20
		local13 += local13
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180792787:

		if (constant16 == 0)
            goto INSN_180792823
        endif
		ulong local14 = 0

		if (local14 >= local15)
            goto INSN_1807927D9
        endif
		local14 += local14

		if (local14 == local15)
            goto INSN_1807927F8
        endif
		local14 += 1

		INSN_1807927D9:
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int64 local16 = 0xFFFF

		INSN_1807927F8:
		local16 += 312
		local16 += constant18
		  = local16.
		System.Int64 local17 = 0xFFFF

		INSN_180792823:
		local17 += 312
		 += local17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180792848:
		local4 += 1

		INSN_180792870:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/ValidateComponentSizesDelegate
	System.IAsyncResult BeginInvoke(System.AsyncCallback callback, System.Object object)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/ValidateComponentSizesDelegate
	System.Void EndInvoke(System.IAsyncResult result)



Type: TryGetNameFromTypeDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/TryGetNameFromTypeDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/TryGetNameFromTypeDelegate
	System.Boolean Invoke(ProjectM.Network.NetworkSnapshotType type, System.String& name)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_18078909A
        endif
		System.Int64 local8 = 0xFFFF
		System.Delegate local9 = delegates[1]
		System.Delegate local10 = delegates[0]

		if (local9.method_info != local8)
            goto INSN_180788E3E
        endif
		throw new System.ExecutionEngineException()

		INSN_180788E3E:

		if (local11 == 0)
            goto INSN_180788E77
        endif

		if ( != 2)
            goto INSN_180788E62
        endif

		INSN_180788E62:

		INSN_180788E77:

		if (local10 == 0)
            goto INSN_180789054
        endif

		if (local9.method_info == local8)
            goto INSN_180788E62
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local10 != 1)
            goto INSN_180788E62
        endif

		if ( == 0)
            goto INSN_180788E62
        endif

		if (constant10 == 0)
            goto INSN_180788F8B
        endif

		if (constant10 == 0)
            goto INSN_180788F5A
        endif
		ulong local12 = 0

		if (local12 >= local15)
            goto INSN_180788F07
        endif
		local12 += local12

		if (local12 == local15)
            goto INSN_180788F3E
        endif
		local12 += 1

		INSN_180788F07:
		  = local12.
		System.Int64 local16 = 0xFFFF

		INSN_180788F3E:
		 += constant14
		local16 += 312
		local16 += constant16

		INSN_180788F5A:
		System.Reflection.MethodInfo method_info = local9.method_info
		method_info += method_info
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180788F8B:

		if (constant19 == 0)
            goto INSN_180789028
        endif
		ulong local19 = 0

		if (local19 >= local20)
            goto INSN_180788FE7
        endif
		local19 += local19

		if (local19 == local20)
            goto INSN_18078900C
        endif
		local19 += 1

		INSN_180788FE7:
		  = local19.
		System.Int64 local21 = 0xFFFF

		INSN_18078900C:
		 += constant21
		local21 += 312
		local21 += constant22

		INSN_180789028:
		local21 += local21

		[instruction error - managed method being called is null]

		INSN_180789054:
		local6 += 1
		return constant24

		INSN_18078909A:
		ulong local23 = 0
		return local23



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/TryGetNameFromTypeDelegate
	System.IAsyncResult BeginInvoke(ProjectM.Network.NetworkSnapshotType type, System.String& name, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return constant8



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/TryGetNameFromTypeDelegate
	System.Boolean EndInvoke(System.String& name, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()



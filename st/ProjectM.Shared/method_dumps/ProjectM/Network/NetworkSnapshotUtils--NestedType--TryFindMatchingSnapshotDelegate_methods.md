Type: TryFindMatchingSnapshotDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/TryFindMatchingSnapshotDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/TryFindMatchingSnapshotDelegate
	System.Boolean Invoke(ProjectM.NetworkSnapshotIdentifier snapshotIdentifier, ProjectM.Network.NetworkSnapshotData& snapshotData)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_180788D0F
        endif
		System.Int64 local8 = 0xFFFF
		System.Delegate local9 = delegates[1]
		System.Delegate local10 = delegates[0]

		if (local9.method_info != local8)
            goto INSN_18078890E
        endif
		throw new System.ExecutionEngineException()

		INSN_18078890E:
		  = local9.

		if (local11 == 0)
            goto INSN_18078893A
        endif

		if (local9 == 2)
            goto INSN_180788CCF
        endif

		INSN_18078893A:

		if (local10 == 2)
            goto INSN_180788AF8
        endif
		System.Int64 local12 = 0xFFFF

		if (local9.method_info == local12)
            goto INSN_180788CCF
        endif

		if ( == 0)
            goto INSN_180788CCF
        endif
		System.Reflection.MethodInfo method_info = local9.method_info

		if (local12 == 0)
            goto INSN_180788A3F
        endif

		if (local12 == 0)
            goto INSN_180788A12
        endif

		if (local6 >= local15)
            goto INSN_1807889C7
        endif
		local6 += local6

		if (local6 == local15)
            goto INSN_1807889F6
        endif
		local6 += 1

		INSN_1807889C7:
		  = local6.

		INSN_1807889F6:
		snapshotData += snapshotData
		method_info += constant11

		INSN_180788A12:
		method_info += method_info
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180788A3F:

		if (constant14 == 0)
            goto INSN_180788AD2
        endif

		if (local6 >= local16)
            goto INSN_180788A87
        endif
		local6 += local6

		if (local6 == local16)
            goto INSN_180788AA7
        endif
		local6 += 1

		INSN_180788A87:
		  = local6.

		INSN_180788AA7:
		snapshotData += snapshotData
		method_info += constant16
		  = method_info.

		INSN_180788AD2:
		 += 312
		 += method_info
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180788AF8:

		if (method_info == 0)
            goto INSN_180788CCF
        endif
		System.Int64 local17 = 0xFFFF

		if (local9.method_info == local17)
            goto INSN_180788927
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (snapshotIdentifier != 1)
            goto INSN_180788927
        endif

		if ( == 0)
            goto INSN_180788927
        endif

		if (constant20 == 0)
            goto INSN_180788C19
        endif

		if (constant20 == 0)
            goto INSN_180788BE7
        endif
		ulong local19 = 0

		if (local19 >= local21)
            goto INSN_180788B97
        endif
		local19 += local19

		if (local19 == local21)
            goto INSN_180788BCB
        endif
		local19 += 1

		INSN_180788B97:
		  = local19.
		ulong local22 = 0

		INSN_180788BCB:
		snapshotIdentifier += snapshotIdentifier
		local22 += 312
		local22 += constant25

		INSN_180788BE7:
		local22 += 20
		local22 += local22
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180788C19:

		if (constant28 == 0)
            goto INSN_180788CA7
        endif
		ulong local24 = 0

		if (local24 >= local25)
            goto INSN_180788C69
        endif
		local24 += local24

		if (local24 == local25)
            goto INSN_180788C8B
        endif
		local24 += 1

		INSN_180788C69:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local26 = 0

		INSN_180788C8B:
		snapshotData += snapshotData
		local26 += 312
		local26 += constant30

		INSN_180788CA7:
		local26 += 312
		 += local26
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180788CCF:
		local6 += 1
		return local26

		INSN_180788D0F:
		ulong local29 = 0
		return local29



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/TryFindMatchingSnapshotDelegate
	System.IAsyncResult BeginInvoke(ProjectM.NetworkSnapshotIdentifier snapshotIdentifier, ProjectM.Network.NetworkSnapshotData& snapshotData, System.AsyncCallback callback, System.Object object)
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/TryFindMatchingSnapshotDelegate
	System.Boolean EndInvoke(ProjectM.Network.NetworkSnapshotData& snapshotData, System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()



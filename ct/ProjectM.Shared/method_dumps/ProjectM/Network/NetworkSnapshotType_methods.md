Type: NetworkSnapshotType


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotType
	System.Void .ctor(System.UInt16 value)
		this.Value = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotType
	System.Boolean Equals(ProjectM.Network.NetworkSnapshotType other)
		System.Boolean local2 = constant1 == other
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotType
	System.Int32 GetHashCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotType
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local3 = obj
		        System.Boolean local4 = constant10 == local3
		        return local4
		    endif
            
		    ulong local5 = 0
		    return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotType
	static System.Boolean op_Equality(ProjectM.Network.NetworkSnapshotType a, ProjectM.Network.NetworkSnapshotType b)
		System.Boolean local2 = a == b
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotType
	static System.Boolean op_Inequality(ProjectM.Network.NetworkSnapshotType a, ProjectM.Network.NetworkSnapshotType b)
		System.Boolean local2 = a != b
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotType
	static ProjectM.Network.NetworkSnapshotType op_Implicit(System.UInt16 value)
		return value



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotType
	static System.UInt16 op_Implicit(ProjectM.Network.NetworkSnapshotType snapshot)
		return snapshot



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotType
	System.String ToString()
		ulong local2 = 0

		System.Type type_NetworkSnapshotTypes = ProjectM.Network.NetworkSnapshotUtils.GetType_NetworkSnapshotTypes()

		System.Boolean boolean = ProjectM.Network.NetworkSnapshotUtils.TryGetDelegateField<ProjectM.Network.NetworkSnapshotUtils/TryGetNameFromTypeDelegate>()

		if (boolean != False)

		    System.Boolean boolean2 = local3.Invoke()

		    if (boolean2 == False)
                goto INSN_18386C69A
            endif
		    return local1
		endif
        

		UnityEngine.Debug.LogError("Failed to find function TryGetNameFromType in type NetworkSnapshotTypes") //(Object message)

		INSN_18386C69A:
		return "Missing Generated NetCode?"
		throw new System.NullReferenceException()



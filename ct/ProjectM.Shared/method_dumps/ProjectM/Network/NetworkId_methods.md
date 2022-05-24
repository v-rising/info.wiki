Type: NetworkId


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkId
	System.Boolean get_IsValid()
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkId
	System.Boolean Equals(ProjectM.Network.NetworkId other)

		if (constant1 != other)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 = this.Generation == other
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkId
	System.Boolean Equals(System.Object obj)

		System.Boolean boolean = Equality.StandardEquals<ProjectM.Network.NetworkId>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkId
	static System.Boolean op_Inequality(ProjectM.Network.NetworkId value1, ProjectM.Network.NetworkId value2)

		if (value1 != value2)
		    return True
		endif
        
		System.Boolean local2 = value1 != value2
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkId
	static System.Boolean op_Equality(ProjectM.Network.NetworkId value1, ProjectM.Network.NetworkId value2)

		if (value1 != value2)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 = value1 == value2
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkId
	System.Int32 GetHashCode()
		ulong local1 = 0
		System.Byte generation = this.Generation
		System.Int64 local5 = constant1 * 0x83B58237
		System.UInt64 local8 = local6 * local4
		local5 += 2849577407
		local5 += local5
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkId
	System.String ToString()
		System.Byte generation = this.Generation

		System.String string = System.String.Format()
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkId
	ProjectM.NetworkedEntity GetNetworkedEntity(Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkedEntityMap)
		ProjectM.Network.NetworkId empty = ProjectM.Network.NetworkId.Empty

		if (constant12 == empty)

		    if ( == empty)
		        ulong local4 = 0

		        [instruction error - managed method being called is null]
		    else

		        System.Boolean boolean = il2cppMethodInfo.TryGetValue()
		        ulong local8 = 0
		        System.Boolean local9 = boolean == False
		    endif
            

		    ..ctor()
		    this. = local8
		    return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkId
	static System.Void .cctor()



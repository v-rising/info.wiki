Type: WeakRefId


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker/WeakRefId
	System.Boolean Equals(System.Object obj)

		System.Boolean boolean = Equality.StandardEquals<ProjectM.Network.WeakRefTracker/WeakRefId>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker/WeakRefId
	System.Boolean Equals(ProjectM.Network.WeakRefTracker/WeakRefId other)

		System.Boolean boolean = this.Equals()

		if (boolean != False)
		    ProjectM.Network.WeakRefFieldId fieldId = this.FieldId

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		        System.Boolean local8 = this.BufferIndex == boolean
		        return local8
		    endif
            
		    ulong local9 = 0
		    return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker/WeakRefId
	System.Int32 GetHashCode()
		ulong local2 = 0
		  = this.
		System.UInt64 local6 = local1 * local5
		System.Int64 local7 = constant1 * 0x83B58237
		local7 += 2849577407
		local7 += local7
		return local7



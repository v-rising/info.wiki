Type: Job_BlockTypeData


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockTypeData
	System.Boolean Equals(System.Object obj)

		System.Boolean boolean = Equality.StandardEquals<ProjectM.Terrain.FullBlocksetDefinition/Job_BlockTypeData>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockTypeData
	System.Int32 GetHashCode()

		System.Int32 hashCode = .GetHashCode()
		System.UInt16 uInt16 = this.C4
		hashCode += 527
		System.Int64 local4 = hashCode * 31
		local4 += constant3
		System.UInt16 uInt162 = this.C2
		System.Int64 local6 = local4 * 31
		local6 += uInt162
		System.UInt16 uInt163 = this.C3
		System.Int64 local8 = local6 * 31
		local8 += uInt163
		System.Int64 local9 = local8 * 31
		local9 += uInt16
		return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockTypeData
	System.Boolean Equals(ProjectM.Terrain.FullBlocksetDefinition/Job_BlockTypeData other)

		if (constant2 == constant1)

		    if (this.C2 == constant3)

		        if (this.C3 == constant4)

		            if (this.C4 == constant5)

		                System.Boolean boolean = .Equals()
		                return boolean
		            endif
                    
		            ulong local5 = 0
		            return local5



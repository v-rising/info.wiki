Type: BlockCornerConfiguration


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCornerConfiguration
	static ProjectM.Terrain.BlockCornerConfiguration get_Invalid()
		ulong local0 = 0
		il2cppMethodInfo. = local0
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCornerConfiguration
	System.Void .ctor(ProjectM.Terrain.BlockType blockType, ProjectM.Terrain.BlockGroup specificBlockGroup, System.Int32 level)
		this.BlockType = blockType
		this.SubType = specificBlockGroup
		this.Level = level
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCornerConfiguration
	System.Boolean IsValid()

		if (constant1 == 0)
		    ulong local1 = 0
		    return local1
		endif
        
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCornerConfiguration
	System.Int32 GetHashCode()
		 += 527
		System.Int64 local1 = constant1 * 31
		System.Int64 local2 = local1 * 31
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCornerConfiguration
	System.Boolean Equals(System.Object obj)
		System.Int32 level = this.Level

		System.Boolean boolean = Equality.StandardEquals<ProjectM.Terrain.BlockCornerConfiguration>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCornerConfiguration
	System.Boolean Equals(ProjectM.Terrain.BlockCornerConfiguration other)

		if (constant2 == constant1)

		    if (this.SubType == constant3)

		        [instruction error - managed method being called is null]
		        return constant3
		    endif
            
		    ulong local4 = 0
		    return local4



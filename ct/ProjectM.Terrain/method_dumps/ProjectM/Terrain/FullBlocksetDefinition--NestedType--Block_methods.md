Type: Block


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Block
	ProjectM.Terrain.BlockTypeId get_BlockTypeId()
		ulong local1 = 0
		this.BlockPrefab = local1
		this.PersistantPrefabId = local1

		[instruction error - managed method being called is null]
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Block
	static ProjectM.Terrain.FullBlocksetDefinition/Block Create(ProjectM.Terrain.FullBlocksetDefinition/BaseBlockVariant baseBlockVariant, ProjectM.Terrain.TerrainBaseBlockType baseBlockType, System.Int32 levelDiff, ProjectM.Terrain.TileTypeLookup fullTypeLookup, ProjectM.Terrain.TileTypeLookup baseTypeLookup)
		Unity.Collections.NativeArray`1<ProjectM.Terrain.BlockCornerConfiguration> local5 = fullTypeLookup.PersistentTileTypeByIndex
		ulong local6 = 0
		ulong local7 = 0
		System.Void* local8 = local5.m_Buffer
		  = local6.
		  = local6.

		System.Boolean boolean = ProjectM.Terrain.BlockTypeExtensions.TryGetBlockType()

		if (boolean == False)
		else

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality()
		endif
        
		  = baseBlockType.
		System.Single local14 =  * 2.5
		baseBlockVariant.SpawnRateFactor = constant10
		baseBlockVariant.PrefabRotation = local14
		return baseBlockVariant



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Block
	static System.Void .cctor()



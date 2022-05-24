Type: BlockPrefabEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockPrefabEntity
	static ProjectM.Terrain.BlockPrefabEntity get_Invalid()
		ulong local0 = 0
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = local0
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockPrefabEntity
	static ProjectM.Terrain.BlockPrefabEntity Create(ProjectM.Terrain.BaseBlockVariantBuffer baseVariant, ProjectM.Terrain.TileTypeLookup fullTileTypeLookup, ProjectM.Terrain.TileTypeLookup baseTileTypeLookup, System.Int32 levelDiff)
		ulong local4 = 0
		  = fullTileTypeLookup.
		  = levelDiff.
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> typeToIndex = baseTileTypeLookup.TypeToIndex

		System.Boolean boolean = ProjectM.Terrain.BlockTypeExtensions.TryGetBlockType()

		if (boolean != False)
		      = fullTileTypeLookup.
		      = fullTileTypeLookup.
		    Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> typeToIndex2 = fullTileTypeLookup.TypeToIndex
		    System.Single local10 = typeToIndex2 * 2.5
		    baseVariant.BaseBlockTypeId = constant7
		    baseVariant.RotationOffset = local10
		else
		    baseVariant.BaseBlockTypeId = typeToIndex
		    baseVariant.RotationOffset = constant4
		endif
        
		baseVariant.TranslationOffset = typeToIndex
		return baseVariant



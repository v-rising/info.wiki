Type: TerrainAuthoringUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainAuthoringUtility
	static System.Boolean TryGetChunkConfig(UnityEngine.GameObject bakedTerrain, ProjectM.Terrain.ChunkSceneId& chunkId, ProjectM.Terrain.OrthogonalRotation& rotation)
		ulong local3 = 0
		rotation.value__ = local3

		ProjectM.Terrain.ChunkConversionOffsetAuthoring component = bakedTerrain.GetComponent<ProjectM.Terrain.ChunkConversionOffsetAuthoring>()
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local6) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Terrain.OrthogonalRotation conversionRotation = component.ConversionRotation
		    rotation.value__ = conversionRotation
		else
		endif
        
		chunkId.Coordinate = local3

		ProjectM.Terrain.TerrainChunkAuthoring component2 = bakedTerrain.GetComponent<ProjectM.Terrain.TerrainChunkAuthoring>()
		ulong local13 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(component2, local13) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_181C7B841
        endif

		ProjectM.Terrain.DynamicCastleIslandAuthoring component3 = bakedTerrain.GetComponent<ProjectM.Terrain.DynamicCastleIslandAuthoring>()
		ulong local17 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(component3, local17) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_181C7B843
        endif

		INSN_181C7B841:

		INSN_181C7B843:
		chunkId.SceneType = 1
		System.Boolean local19 = 1 != 0
		return local19
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainAuthoringUtility
	static ProjectM.Terrain.ChunkSceneType GetSceneType(UnityEngine.GameObject bakedTerrain)

		ProjectM.Terrain.TerrainChunkAuthoring component = bakedTerrain.GetComponent<ProjectM.Terrain.TerrainChunkAuthoring>()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local4) //(Object x, Object y)

		if (boolean == False)

		    ProjectM.Terrain.DynamicCastleIslandAuthoring component2 = bakedTerrain.GetComponent<ProjectM.Terrain.DynamicCastleIslandAuthoring>()
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(component2, local8) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_181C7B6BA
            endif
		    return 2
		endif
        

		INSN_181C7B6BA:
		return 1
		throw new System.NullReferenceException()



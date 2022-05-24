Type: ChunkConfigData


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldAsset/ChunkConfigData
	static ProjectM.Terrain.WorldAsset/ChunkConfigData ConfigFromChunk(ProjectM.Terrain.WorldAsset/Chunk chunk)
		chunk. = 
		chunk.ChunkX = 
		chunk.ChunkAsset = 
		chunk.ZoneOverrides = 
		return chunk
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldAsset/ChunkConfigData
	System.Void SetConfigOnChunk(ProjectM.Terrain.WorldAsset/Chunk chunk)
		ProjectM.Terrain.TerrainTileMapData chunkAsset = this.ChunkAsset
		chunk.ChunkAsset = chunkAsset
		ProjectM.Terrain.ChunkSetData boundChunkSet = this.BoundChunkSet
		chunk.BoundChunkSet = boundChunkSet
		System.Int32 boundChunkSetId = this.BoundChunkSetId
		chunk.BoundChunkSetId = boundChunkSetId
		chunk.Rotation = constant18
		ProjectM.Terrain.WorldZone worldZone = this.WorldZone
		chunk.WorldZone = worldZone
		ProjectM.Terrain.WorldAsset/ChunkPortal[] portals = this.Portals

		if (portals == 0)
		endif
        
		System.Collections.Generic.List`1<ProjectM.Terrain.WorldAsset/ChunkPortal> list = new System.Collections.Generic.List`1<ProjectM.Terrain.WorldAsset/ChunkPortal>()

		list..ctor(portals) //(IEnumerable`1 collection)

		ProjectM.Terrain.WorldAsset/ChunkPortal[] chunkPortalArray = list.ToArray()
		chunk.Portals = chunkPortalArray
		ProjectM.Terrain.WorldAsset/ZoneDataOverride[] zoneOverrides = this.ZoneOverrides

		if (zoneOverrides != 0)
            goto INSN_1810813A4
        endif

		INSN_1810813A4:
		System.Collections.Generic.List`1<ProjectM.Terrain.WorldAsset/ZoneDataOverride> list2 = new System.Collections.Generic.List`1<ProjectM.Terrain.WorldAsset/ZoneDataOverride>()

		list2..ctor()

		ProjectM.Terrain.WorldAsset/ZoneDataOverride[] zoneDataOverrideArray = list2.ToArray()
		chunk.ZoneOverrides = zoneDataOverrideArray
		ProjectM.Terrain.WorldAsset/MapIconOverride[] mapIconOverrides = this.MapIconOverrides

		if (mapIconOverrides != 0)
            goto INSN_181081484
        endif

		INSN_181081484:
		System.Collections.Generic.List`1<ProjectM.Terrain.WorldAsset/MapIconOverride> list3 = new System.Collections.Generic.List`1<ProjectM.Terrain.WorldAsset/MapIconOverride>()

		list3..ctor()

		ProjectM.Terrain.WorldAsset/MapIconOverride[] mapIconOverrideArray = list3.ToArray()
		chunk.MapIconOverrides = mapIconOverrideArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldAsset/ChunkConfigData
	static ProjectM.Terrain.WorldAsset/ChunkConfigData CreateEmptyConfig()
		ulong local0 = 0
		ulong local1 = 0
		ulong local2 = 0
		ulong local5 = 0
		ProjectM.Terrain.WorldAsset/ChunkPortal[] local6 = new ProjectM.Terrain.WorldAsset/ChunkPortal[local5]
		ulong local7 = 0
		ProjectM.Terrain.WorldAsset/ZoneDataOverride[] local8 = new ProjectM.Terrain.WorldAsset/ZoneDataOverride[local7]
		ulong local9 = 0
		ProjectM.Terrain.WorldAsset/MapIconOverride[] local10 = new ProjectM.Terrain.WorldAsset/MapIconOverride[local9]
		il2cppMethodInfo. = local1
		il2cppMethodInfo. = local6
		il2cppMethodInfo. = local10
		il2cppMethodInfo. = local1
		return il2cppMethodInfo



Type: WorldDataAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldDataAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean boolean = .AddComponent<ProjectM.Terrain.WorldAssetSingleton>(entity) //(Entity entity)
		ProjectM.Terrain.ManagedWorldAssetData managedWorldAssetData = new ProjectM.Terrain.ManagedWorldAssetData()

		managedWorldAssetData..ctor()
		ProjectM.Terrain.WorldAsset worldAsset = this.WorldAsset
		SurfacePalette surfacePalette = worldAsset.SurfacePalette
		managedWorldAssetData.SurfacePalette = surfacePalette

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.Terrain.ManagedWorldAssetData>()
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		this.ConvertTerrain()

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.WorldAssetChunks> dynamicBuffer = .AddBuffer<ProjectM.Terrain.WorldAssetChunks>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()

		.AddRange()

		.Dispose()

		if (constant35 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldDataAuthoring
	System.Void ConvertTerrain(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem, Unity.Collections.NativeList`1<ProjectM.Terrain.WorldAssetChunks> out_WorldAssetChunks)
		ulong local6 = 0
		ProjectM.Terrain.WorldAsset worldAsset = this.WorldAsset
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(worldAsset, local9) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.Terrain.WorldAsset worldAsset2 = this.WorldAsset

		    if (worldAsset2.Chunks != 0)
		        ulong local12 = 0
		        ulong local13 = 0
		        ProjectM.Terrain.WorldAsset/Chunk[] chunks = worldAsset2.Chunks

		        if (local13 < chunks.Length)
		            ProjectM.Terrain.WorldAsset/Chunk[] chunks2 = worldAsset2.Chunks
		            ProjectM.Terrain.WorldAsset/Chunk chunk = chunks2[local12]
		            ProjectM.Terrain.TerrainTileMapData chunkAsset = chunk.ChunkAsset
		            ulong local19 = 0

		            System.Boolean boolean2 = UnityEngine.Object.op_Equality(chunkAsset, local19) //(Object x, Object y)

		            if (boolean2 == False)
		                ProjectM.Terrain.TerrainTileMapData chunkAsset2 = chunk.ChunkAsset
		                SurfacePalette surfacePalette = chunkAsset2.SurfacePalette
		                ProjectM.Terrain.WorldAsset worldAsset3 = this.WorldAsset
		                SurfacePalette surfacePalette2 = worldAsset3.SurfacePalette

		                System.Boolean boolean3 = UnityEngine.Object.op_Inequality(surfacePalette, surfacePalette2) //(Object x, Object y)

		                if (boolean3 != False)
		                    System.String[] local27 = new System.String[5]
		                    local27[0] = "Chunk at "

		                    System.String string = .ToString()
		                    local27[1] = string
		                    local27[2] = ", "

		                    System.String string2 = .ToString()
		                    local27[3] = string2
		                    local27[4] = " didn't have a SurfacePalette that matches it's World."

		                    System.String string3 = System.String.Concat(local27) //(String[] values)

		                    UnityEngine.Debug.LogError(string3) //(Object message)
		                endif
                        
		                ProjectM.Terrain.WorldAsset worldAsset4 = this.WorldAsset
		                local12 += 1
		            endif
                    
		            System.Collections.Generic.Dictionary`2<ProjectM.Terrain.SubSceneGUID,ProjectM.Terrain.ChunkRoadGraph> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.Terrain.SubSceneGUID,ProjectM.Terrain.ChunkRoadGraph>()

		            dictionary..ctor()
		            ProjectM.Terrain.WorldAsset worldAsset5 = this.WorldAsset

		            System.Collections.Generic.Dictionary`2<ProjectM.Terrain.WorldAuthoringUtility/WorldPortalId,ProjectM.Terrain.WorldAuthoringUtility/WorldPortalId> dictionary2 = ProjectM.Terrain.WorldAuthoringUtility.FindChunkPortalBindings(worldAsset5) //(WorldAsset worldAsset)
		            ProjectM.Terrain.WorldAsset worldAsset6 = this.WorldAsset
		            ulong local41 = 0
		            ulong local42 = 0
		            ProjectM.Terrain.WorldAsset/Chunk[] chunks3 = worldAsset6.Chunks

		            if (local41 >= chunks3.Length)
                        goto INSN_1811F2E8F
                    endif
		            ProjectM.Terrain.WorldAsset/Chunk[] chunks4 = worldAsset6.Chunks
		            ProjectM.Terrain.WorldAsset/Chunk chunk2 = chunks4[local42]
		            ProjectM.Terrain.TerrainTileMapData chunkAsset3 = chunk2.ChunkAsset
		            ulong local48 = 0

		            System.Boolean boolean4 = UnityEngine.Object.op_Equality(chunkAsset3, local48) //(Object x, Object y)

		            if (boolean4 != False)
                        goto INSN_1811F2E77
                    endif

		            Unity.Entities.Entity entity = boolean4.CreateAdditionalEntity(this) //(Component component)

		            Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.TerrainChunkPortalBuffer> dynamicBuffer = boolean4.AddBuffer<ProjectM.Terrain.TerrainChunkPortalBuffer>()
		            ulong local54 = 0
		            ProjectM.Terrain.WorldAsset/ChunkPortal[] portals = chunk2.Portals

		            if (local54 >= portals.Length)
                        goto INSN_1811F2AC6
                    endif
		            System.Int32 chunkX = chunk2.ChunkX
		            System.Int32 chunkY = chunk2.ChunkY

		            System.Boolean boolean5 = dictionary2.TryGetValue()

		            if (boolean5 == False)
                        goto INSN_1811F2ABF
                    endif

		            [instruction error - managed method being called is null]

		            System.Int32 int32 = .Add(local6) //(T elem)

		            INSN_1811F2ABF:
		            local54 += 1

		            INSN_1811F2AC6:

		            Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.MapZoneNameOverride> dynamicBuffer2 = .AddBuffer<ProjectM.Terrain.MapZoneNameOverride>(local6) //(Entity entity)

		            if (chunk2.ZoneOverrides == 0)
                        goto INSN_1811F2B5B
                    endif
		            ulong local63 = 0
		            ProjectM.Terrain.WorldAsset/ZoneDataOverride[] zoneOverrides = chunk2.ZoneOverrides
		            System.Int32 length = zoneOverrides.Length

		            if (local63 >= length)
                        goto INSN_1811F2B5B
                    endif
		            ProjectM.Terrain.WorldAsset/ZoneDataOverride local66 = zoneOverrides[local63]
		            ProjectM.Terrain.WorldAsset/ZoneDataOverride local67 = zoneOverrides[local63]

		            System.Int32 int322 = local63.Add(length) //(T elem)
		            local63 += 1

		            INSN_1811F2B5B:

		            Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.MapIconNameOverride> dynamicBuffer3 = local63.AddBuffer<ProjectM.Terrain.MapIconNameOverride>()

		            if (chunk2.MapIconOverrides == 0)
                        goto INSN_1811F2BF8
                    endif
		            ulong local70 = 0
		            ProjectM.Terrain.WorldAsset/MapIconOverride[] mapIconOverrides = chunk2.MapIconOverrides
		            System.Int32 length2 = mapIconOverrides.Length

		            if (local70 >= length2)
                        goto INSN_1811F2BF8
                    endif
		            ProjectM.Terrain.WorldAsset/MapIconOverride local73 = mapIconOverrides[local70]
		            ProjectM.Terrain.WorldAsset/MapIconOverride local74 = mapIconOverrides[local70]

		            System.Int32 int323 = local70.Add(length2) //(T elem)
		            local70 += 1

		            INSN_1811F2BF8:
		            ProjectM.Terrain.TerrainTileMapData chunkAsset4 = chunk2.ChunkAsset

		            ProjectM.Terrain.SubSceneGUID subSceneGUID = ProjectM.Terrain.SubSceneGUID.FromStringGUID()
		            ProjectM.Terrain.TerrainTileMapData chunkAsset5 = chunk2.ChunkAsset

		            System.String chunkName = chunkAsset5.ChunkName

		            chunkAsset5..ctor(chunkName) //(String source)

		            [instruction error - managed method being called is null]
		            ProjectM.Terrain.TerrainTileMapData chunkAsset6 = chunk2.ChunkAsset
		            ProjectM.Terrain.ChunkSceneType sceneType = chunkAsset6.SceneType
		              = sceneType.
		              = sceneType.
		              = sceneType.
		              = sceneType.
		              = sceneType.
		              = sceneType.
		              = sceneType.
		              = sceneType.
		              = sceneType.
		              = sceneType.

		            System.Boolean boolean6 = .TryGetValue()

		            if (boolean6 != False)
                        goto INSN_1811F2E38
                    endif
		            ProjectM.Terrain.TerrainTileMapData chunkAsset7 = chunk2.ChunkAsset
		            ProjectM.Terrain.SerializedChunkRoadGraph serializedRoadGraph = chunkAsset7.SerializedRoadGraph
		            System.Int32 3 = 3

		            ProjectM.Terrain.ChunkRoadGraph chunkRoadGraph = ProjectM.Terrain.ChunkRoadGraphAuthoring.ConvertBlobAsset(serializedRoadGraph, 3) //(SerializedChunkRoadGraph serializedGraph, Allocator tempAllocator)

		            .set_Item()

		            INSN_1811F2E38:

		            System.Boolean boolean7 = .AddComponentData<ProjectM.Terrain.ChunkRoadGraph>(entity, chunkRoadGraph) //(Entity entity, T componentData)

		            .Add()

		            INSN_1811F2E77:
		            ProjectM.Terrain.WorldAsset worldAsset7 = this.WorldAsset
		            local42 += 1

		            if (worldAsset7 != 0)
                        goto INSN_1811F2940
                    endif

		            INSN_1811F2E8F:
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldDataAuthoring
	System.Void .ctor()

		base..ctor()
		return



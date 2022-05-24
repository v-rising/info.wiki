Type: TerrainConversion


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainConversion
	static System.Void AttachEssentials(UnityEngine.GameObject authoringObject, Unity.Entities.Entity terrainEntity, ProjectM.Terrain.ChunkSceneId chunkId, ProjectM.Terrain.OrthogonalRotation conversionRotation, Unity.Entities.EntityManager entityManager, ProjectM.Terrain.TerrainTileMapData terrainData, GameObjectConversionSystem conversionSystem, System.Boolean editorAuthoring)
		System.Exception exception = new System.Exception()

		exception..ctor("Conversion of Terrain not supported in builds") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainConversion
	static Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.PaintedTilesForBaking> AuthorPaintedTilesBuffer(UnityEngine.GameObject authoringObject, Unity.Entities.Entity terrainEntity, Unity.Entities.EntityManager entityManager, GameObjectConversionSystem conversionSystem, ProjectM.Terrain.TerrainTileMapData terrainData, System.Boolean editorAuthoring)
		System.Exception exception = new System.Exception()

		exception..ctor("Conversion of Terrain not supported in builds") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainConversion
	static System.Void FillReplaceDropTableBufferDeterministicOrder(ProjectM.Terrain.TerrainTileMapData terrainData, Unity.Entities.DynamicBuffer`1<ProjectM.ReplaceDropTableElement> replaceDropTableBuffer)
		System.Collections.Generic.List`1<ProjectM.Terrain.SharedChunkDropTableRemapping> sharedRemappedDropTables = terrainData.SharedRemappedDropTables
		System.Int64 local5 = 32

		if (sharedRemappedDropTables != 0)
		    ulong local6 = 0
		    ulong local7 = 0
		    System.Int32 _size = sharedRemappedDropTables._size

		    if (local7 < _size)
		        ulong local9 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = sharedRemappedDropTables._items
		         local11 = _items[local5]

		        System.Boolean boolean = UnityEngine.Object.op_Equality()

		        if (boolean == False)

		            if (local11.Length != 0)
		                ulong local15 = 0
		                  = .

		                if (local15 < local11.Length)
		                      = boolean.

		                    System.Boolean isReferenceSet = local11.IsReferenceSet

		                    if (isReferenceSet != False)
		                          = boolean.

		                        System.Boolean isReferenceSet2 = local11.IsReferenceSet

		                        if (isReferenceSet2 != False)
		                              = boolean.

		                            [instruction error - managed method being called is null]
		                              = boolean.

		                            [instruction error - managed method being called is null]

		                            System.Int32 int32 = replaceDropTableBuffer.Add()
		                        endif
                                
		                        local15 += 1
		                    endif
                            
		                    local6 += 1
		                    local5 += 8
		                endif
                        
		            endif
                    
		            System.Collections.Generic.List`1<ProjectM.Terrain.ChunkDropTableRemapping> remappedDropTables = terrainData.RemappedDropTables

		            if (remappedDropTables == 0)
                        goto INSN_182A2CEDD
                    endif
		            ulong local24 = 0
		            ulong local25 = 0
		            System.Int32 _size2 = remappedDropTables._size

		            if (local25 >= _size2)
                        goto INSN_182A2CEDD
                    endif
		            ulong local27 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items2 = remappedDropTables._items
		             local29 = _items2[local5]
		              = .

		            System.Boolean isReferenceSet3 = local27.IsReferenceSet

		            if (isReferenceSet3 == False)
                        goto INSN_182A2CEAD
                    endif
		              = .

		            System.Boolean isReferenceSet4 = local27.IsReferenceSet

		            if (isReferenceSet4 == False)
                        goto INSN_182A2CEAD
                    endif
		              = .

		            [instruction error - managed method being called is null]
		              = .

		            [instruction error - managed method being called is null]
		            ulong local36 = 0

		            System.Int32 length = replaceDropTableBuffer.Length

		            if (length <= 0)
                        goto INSN_182A2CE96
                    endif

		            ProjectM.ReplaceDropTableElement item = replaceDropTableBuffer.Item
		            ProjectM.PrefabGUID local40 = item.OriginalDropTable

		            [instruction error - managed method being called is null]

		            if (item != 0)
                        goto INSN_182A2CEBA
                    endif
		            local36 += 1

		            System.Int32 length2 = replaceDropTableBuffer.Length

		            INSN_182A2CE96:

		            System.Int32 int322 = replaceDropTableBuffer.Add()

		            INSN_182A2CEAD:
		            local24 += 1
		            local5 += 8

		            INSN_182A2CEBA:

		            local24.set_Item(local36, isReferenceSet4) //(Int32 index, T value)
		            local24 += 1
		            local5 += 8

		            INSN_182A2CEDD:
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainConversion
	static System.Void FillReplaceRandomizedSpawnChainBufferDeterministicOrder(ProjectM.Terrain.TerrainTileMapData terrainData, Unity.Entities.DynamicBuffer`1<ProjectM.ReplaceRandomizedSpawnChainElement> replaceSpawnChainBuffer)
		System.Int64 local4 = 32

		if (terrainData.SharedRemappedRandomizedSpawnChains != 0)
		    ulong local5 = 0
		    ulong local6 = 0
		    System.Collections.Generic.List`1<ProjectM.Terrain.SharedChunkRandomizedChainRemapping> sharedRemappedRandomizedSpawnChains = terrainData.SharedRemappedRandomizedSpawnChains
		    System.Int32 _size = sharedRemappedRandomizedSpawnChains._size

		    if (local6 < _size)
		        ulong local9 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = sharedRemappedRandomizedSpawnChains._items
		         local11 = _items[local4]

		        System.Boolean boolean = UnityEngine.Object.op_Equality()

		        if (boolean == False)

		            if (local11.Length != 0)
		                ulong local15 = 0
		                  = .

		                if (local15 < local11.Length)
		                      = boolean.

		                    System.Boolean isReferenceSet = local11.IsReferenceSet

		                    if (isReferenceSet != False)
		                          = boolean.

		                        System.Boolean isReferenceSet2 = local11.IsReferenceSet

		                        if (isReferenceSet2 != False)
		                              = boolean.

		                            [instruction error - managed method being called is null]
		                              = boolean.

		                            [instruction error - managed method being called is null]

		                            System.Int32 int32 = replaceSpawnChainBuffer.Add()
		                        endif
                                
		                        local15 += 1
		                    endif
                            
		                    local5 += 1
		                    local4 += 8
		                endif
                        

		                if (terrainData.RemappedRandomizedSpawnChains == 0)
                            goto INSN_182A2D287
                        endif
		                ulong local23 = 0
		                ulong local24 = 0
		                System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRandomizedChainRemapping> remappedRandomizedSpawnChains = terrainData.RemappedRandomizedSpawnChains
		                System.Int32 _size2 = remappedRandomizedSpawnChains._size

		                if (local24 >= _size2)
                            goto INSN_182A2D287
                        endif
		                ulong local27 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items2 = remappedRandomizedSpawnChains._items
		                 local29 = _items2[local4]
		                  = .

		                System.Boolean isReferenceSet3 = local27.IsReferenceSet

		                if (isReferenceSet3 == False)
                            goto INSN_182A2D25A
                        endif
		                  = .

		                System.Boolean isReferenceSet4 = local27.IsReferenceSet

		                if (isReferenceSet4 == False)
                            goto INSN_182A2D25A
                        endif
		                  = .

		                [instruction error - managed method being called is null]
		                  = .

		                [instruction error - managed method being called is null]
		                ulong local36 = 0

		                System.Int32 length = replaceSpawnChainBuffer.Length

		                if (length <= 0)
                            goto INSN_182A2D246
                        endif

		                ProjectM.ReplaceRandomizedSpawnChainElement item = replaceSpawnChainBuffer.Item
		                ProjectM.PrefabGUID local40 = item.RandomizedSpawnChain

		                [instruction error - managed method being called is null]

		                if (item != 0)
                            goto INSN_182A2D267
                        endif
		                local36 += 1

		                System.Int32 length2 = replaceSpawnChainBuffer.Length

		                INSN_182A2D246:

		                System.Int32 int322 = replaceSpawnChainBuffer.Add()

		                INSN_182A2D25A:
		                local23 += 1
		                local4 += 8

		                INSN_182A2D267:

		                local23.set_Item(local36, isReferenceSet4) //(Int32 index, T value)
		                local23 += 1
		                local4 += 8

		                INSN_182A2D287:
		                return
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainConversion
	static Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.ControllableAreaIdBuffer> AuthorControllableAreas(Unity.Entities.Entity terrainEntity, Unity.Entities.EntityManager entityManager, ProjectM.Terrain.TerrainTileMapData terrainData, System.Boolean editorAuthoring)

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.ControllableAreaIdBuffer> buffer = .GetBuffer<ProjectM.Terrain.ControllableAreaIdBuffer>()
		  = editorAuthoring.

		if (buffer != 0)
		      = buffer.
		else
		    ulong local6 = 0
		endif
        
		ulong local7 = 0
		ulong local8 = 0
		  = editorAuthoring.

		if (constant7 == 0)
            goto INSN_182A2CA71
        endif

		INSN_182A2CA71:
		ulong local9 = 0

		if (local8 >= local9)
            goto INSN_182A2CAD2
        endif

		if (constant7 >= local6)
            goto INSN_182A2CAAC
        endif
		  = editorAuthoring.

		if ( != 0)
            goto INSN_182A2CAAE
        endif

		INSN_182A2CAAC:
		ulong local10 = 0

		INSN_182A2CAAE:

		[instruction error - managed method being called is null]

		.set_Item(local7, local7) //(Int32 index, T value)
		local7 += 1

		INSN_182A2CAD2:
		terrainEntity.Index = local5
		return terrainEntity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainConversion
	static ProjectM.Terrain.LargestFluffBounds GetLargestSurfaceBounds(ProjectM.Terrain.TerrainTileMapData terrainData)
		System.Exception exception = new System.Exception()

		exception..ctor("Conversion of Terrain not supported in builds") //(String message)



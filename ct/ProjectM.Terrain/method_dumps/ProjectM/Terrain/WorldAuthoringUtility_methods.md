Type: WorldAuthoringUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldAuthoringUtility
	static System.Collections.Generic.Dictionary`2<ProjectM.Terrain.WorldAuthoringUtility/WorldPortalId,ProjectM.Terrain.WorldAuthoringUtility/WorldPortalId> FindChunkPortalBindings(ProjectM.Terrain.WorldAsset worldAsset)
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.Terrain.WorldAuthoringUtility/PortalData> dictionary = new System.Collections.Generic.Dictionary`2<System.String,ProjectM.Terrain.WorldAuthoringUtility/PortalData>()

		dictionary..ctor()
		ProjectM.Terrain.WorldAsset/Chunk[] chunks = worldAsset.Chunks
		System.Int32 length = chunks.Length

		if (local3 < length)
		    ProjectM.Terrain.WorldAsset/Chunk chunk = chunks[local3]

		    if (chunk != 0)

		        if (chunk.Portals != 0)
		            ProjectM.Terrain.WorldAsset/ChunkPortal[] portals = chunk.Portals
		            System.Int32 length2 = portals.Length

		            if (local3 < length2)
		                local3 += 2
		                local3 += local3
		                System.Int32 chunkX = chunk.ChunkX
		                System.Int32 chunkY = chunk.ChunkY

		                System.Boolean boolean = dictionary.TryGetValue()

		                if (boolean == False)

		                    dictionary.set_Item()
		                    local3 += 1
		                endif
                        
		                System.Int64 local15 = 5
		                System.Object[] local16 = new System.Object[5]
		                local16[0] = constant42
		                System.Int32 chunkX2 = chunk.ChunkX
		                local16[1] = chunkX2
		                System.Int32 chunkY2 = chunk.ChunkY
		                chunkX2 = chunkY2
		                local16[2] = chunkX2
		                chunkY2 = chunkX2
		                local16[3] = local19
		                local16[4] = local20

		                System.String string = System.String.Format("Portal with ID '{0}' exists multiple times in world, which will cause UNPREDICTABLE BEHAVIOUR! We expect a 1-to-1 mapping for now. Detected in both Chunk {1},{2} and Chunk {3},{4}", local16) //(String format, Object[] args)

		                UnityEngine.Debug.LogError(string) //(Object message)
		                local3 += 1
		            endif
                    
		        endif
                
		        local3 += 1
		    endif
            
		    System.Collections.Generic.Dictionary`2<ProjectM.Terrain.WorldAuthoringUtility/WorldPortalId,ProjectM.Terrain.WorldAuthoringUtility/WorldPortalId> dictionary2 = new System.Collections.Generic.Dictionary`2<ProjectM.Terrain.WorldAuthoringUtility/WorldPortalId,ProjectM.Terrain.WorldAuthoringUtility/WorldPortalId>()

		    dictionary2..ctor()
		    System.Collections.Generic.Dictionary`2<System.String,System.String> dictionary3 = new System.Collections.Generic.Dictionary`2<System.String,System.String>()

		    dictionary3..ctor()

		    System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		    System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current
		    System.Int32 getEnumeratorRetType = enumerator.getEnumeratorRetType
		      = enumerator.

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_182B232CA
            endif

		    System.Boolean boolean3 = dictionary3.TryGetValue()

		    if (boolean3 != False)
                goto INSN_182B230B7
            endif

		    System.Boolean boolean4 = dictionary.TryGetValue()

		    if (boolean4 == False)
                goto INSN_182B22F99
            endif
		    throw new System.NullReferenceException()

		    dictionary2.set_Item()

		    INSN_182B22F99:
		    System.Int64 local37 = 4
		    System.Object[] local38 = new System.Object[4]
		    local38[0] = constant101
		    local38[1] = getEnumeratorRetType
		    local38[2] = constant106
		    local38[3] = constant111

		    System.String string2 = System.String.Format("Portal with ID '{0}' and target portal ID '{1}' in chunk {2},{3} has a broken portal connection. No target portal with that ID exists.", local38) //(String format, Object[] args)

		    INSN_182B230B7:

		    System.Boolean boolean5 = System.String.op_Inequality()

		    if (boolean5 == False)
                goto INSN_182B22E50
            endif

		    TValue item = .Item
		      = .
		    System.Int64 local46 = 6
		    System.Object[] local47 = new System.Object[6]
		    local47[0] = constant123
		    local47[1] = constant126
		    local47[2] = constant131
		    local47[3] = getEnumeratorRetType
		    local47[4] = constant131
		    local47[5] = constant131

		    System.String string3 = System.String.Format("Mismatching portal bindings bound. Portal '{0}' in chunk {1},{2} targets a portal named '{3}' in chunk {4},{5}, but that portal targets another portal.", local47) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)

		    INSN_182B232CA:

		    .Dispose()

		    if (local54 != 0)
                goto INSN_182B23469
            endif
		    return dictionary2
		    throw new System.NullReferenceException()



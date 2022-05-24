Type: CastleManagerUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle/CastleManagerUtility
	static Unity.Entities.Entity GetOrCreateGlobalCastleManager(ProjectM.Scripting.ServerGameManager& game, ProjectM.PrefabGUID globalCastleManagerPrefab)
		System.Int32 local2 = globalCastleManagerPrefab.GuidHash

		System.Boolean boolean = game.TryGetSingletonEntity<ProjectM.GlobalCastleManager>()

		if (boolean == False)

		    Unity.Entities.Entity entity = game.InstantiateEntityImmediate()
		    return entity
		endif
        
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle/CastleManagerUtility
	static System.Void BuildCastle(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity globalCastleManagerEntity, ProjectM.Terrain.TerrainChunk chunkCoordinate, Unity.Entities.Entity owner)
		System.Int32 4 = 4
		System.Object[] local5 = new System.Object[0]

		if (local5 != 0)

		    if (local5 == 0)
                goto INSN_183780B9F
            endif
		endif
        
		local5[0] = local5

		if (owner == 0)
            goto INSN_183780920
        endif

		if (owner == 0)
            goto INSN_183780BBF
        endif

		INSN_183780920:
		local5[1] = owner

		[instruction error - managed method being called is null]

		if (local7 == 0)
            goto INSN_183780977
        endif

		if (local7 == 0)
            goto INSN_183780BDF
        endif

		INSN_183780977:
		local5[2] = local7

		[instruction error - managed method being called is null]

		if (local9 == 0)
            goto INSN_1837809CE
        endif

		if (local9 == 0)
            goto INSN_183780BFF
        endif

		INSN_1837809CE:
		local5[3] = local9

		System.String string = System.String.Format("Spawning a Castle for {0}:{1} at Chunk {2},{3}", local5) //(String format, Object[] args)

		UnityEngine.Debug.Log(string) //(Object message)

		ProjectM.GlobalCastleManager component = game.GetComponent<ProjectM.GlobalCastleManager>(globalCastleManagerEntity) //(Entity entity)
		ProjectM.PrefabGUID local14 = component.CastleIslandPrefab

		Unity.Entities.Entity item = .Item
		ulong local17 = 0

		Unity.Entities.Entity entity = game.InstantiateEntityImmediate(local17, item) //(Entity owner, Entity prefab)

		ProjectM.CastleIsland component2 = game.GetComponent<ProjectM.CastleIsland>()
		ulong local20 = 0

		[instruction error - managed method being called is null]

		game.SetComponentImmediate<ProjectM.CastleIsland>(entity, local20) //(Entity entity, T component)

		Unity.Entities.DynamicBuffer`1<ProjectM.GlobalCastleManagerBuffer> buffer = game.GetBuffer<ProjectM.GlobalCastleManagerBuffer>()

		System.Int32 int32 = game.Add(game) //(T elem)
		ProjectM.PrefabGUID local24 = component.CastleIslandPrefab

		ProjectM.Gameplay.Scripting.Script_Summon_Castle/CastleManagerUtility.CreateCastleAreaTeam()
		return
		throw new System.NullReferenceException()

		INSN_183780B9F:

		INSN_183780BBF:

		INSN_183780BDF:

		INSN_183780BFF:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle/CastleManagerUtility
	static System.Void CreateCastleAreaTeam(ProjectM.Scripting.ServerGameManager& game, ProjectM.Terrain.ChunkSceneId chunkSceneId, ProjectM.PrefabGUID castleTeamPrefabGuid, Unity.Entities.Entity owner, System.Boolean debugLog)
		System.Int32 local5 = castleTeamPrefabGuid.GuidHash
		ulong local7 = 0
		ProjectM.Terrain.ChunkSceneType sceneType = chunkSceneId.SceneType

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		  = sceneType.

		Unity.Entities.Entity item = .Item
		ulong local12 = 0

		Unity.Entities.Entity entity = game.InstantiateEntityImmediate(local12, item) //(Entity owner, Entity prefab)

		System.Boolean boolean = game.HasComponent<ProjectM.CastleBuilding.CastleAreaConnection>(item) //(Entity entity)

		if (boolean != False)

		    game.SetComponentImmediate<ProjectM.CastleBuilding.CastleAreaConnection>()
		else

		    UnityEngine.Debug.LogError("CastleTeamPrefab does not have the required CastleAreaConnection component!") //(Object message)
		endif
        

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		System.String string = System.String.Format("Create team for chunks castle areas - castleArea: {0},{1} - {2}", local17, local19, local20) //(String format, Object arg0, Object arg1, Object arg2)
		ulong local23 = 0

		UnityEngine.Debug.Log(string) //(Object message)

		ProjectM.Team componentData = string.GetComponentData<ProjectM.Team>(local23) //(Entity entity)

		string.AddAllies(local23, owner, entity) //(EntityManager entityManager, Entity teamAEntity, Entity teamBEntity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle/CastleManagerUtility
	static ProjectM.Gameplay.Scripting.Script_Summon_Castle/CastleManagerUtility/Result CanBuildCastle(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity globalCastleManagerEntity, ProjectM.Terrain.TerrainChunk chunkCoordinate, Unity.Entities.Entity owner)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.GlobalCastleManagerBuffer> buffer = .GetBuffer<ProjectM.GlobalCastleManagerBuffer>()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    T current = .Current

		    [instruction error - managed method being called is null]

		    if (current == 0)

		        [instruction error - managed method being called is null]

		        if (current != 0)
		            local5 += 1
		        else
		            local5 += 1
		        else
		            local5 += 1
		        endif
                

		        .Dispose()

		        if (constant27 != 0)
                    goto INSN_183780E32
                endif

		        if (local5 == 0)
                    goto INSN_183780E10
                endif
		        System.Int32 -1 = 4294967295

		        if ( == 89)
                    goto INSN_183780E15
                endif

		        INSN_183780E10:

		        INSN_183780E15:
		        return 3

		        INSN_183780E32:



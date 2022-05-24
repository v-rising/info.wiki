Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Summon_Castle_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Summon_Castle_DataShared>()
		ProjectM.SequenceGUID failSummonCastleSequence = component.FailSummonCastleSequence
		  = component.
		System.Int32 int32 = component.CastleAlreadyClaimedKey._d
		System.Int32 int322 = component.NotCloseEnoughKey._d

		Unity.Entities.Entity owner = game.GetOwner()

		Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		  = component2.

		Unity.Transforms.Rotation component3 = .GetComponent<Unity.Transforms.Rotation>()

		ProjectM.EntityAimData component4 = .GetComponent<ProjectM.EntityAimData>()

		Unity.Entities.Entity prefabEntity = game.GetPrefabEntity()
		ulong local13 = 0
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		[instruction error - managed method being called is null]
		ulong local15 = 0

		ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation operation = ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation.Create()
		System.Boolean skipNetworkedChildren = operation.SkipNetworkedChildren
		System.Int32 version = operation.TileModelPrefab.Version
		Unity.Transforms.Rotation newRotation = operation.NewRotation
		ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate onPlacementResultDelegate = new ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate()
		ulong local27 = 0

		onPlacementResultDelegate..ctor(local27, {'OnGetPlacementResult' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.CastleBuilding.Placement.ServerGameManagerGetPlacementResult.GetPlacementResultsAsync()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle/Server
	static System.Void OnGetPlacementResult(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.CastleBuilding.Placement.PlacementResult placementResult)

		ProjectM.Gameplay.Scripting.Script_Summon_Castle_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Summon_Castle_DataShared>()
		  = component.

		Unity.Entities.Entity owner = game.GetOwner()

		Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		  = component2.

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_Summon_Castle_Entry> buffer = .GetBuffer<ProjectM.Gameplay.Scripting.Script_Summon_Castle_Entry>()
		  = placementResult.

		if ( != 0)

		    System.Int32 length = .Length

		    if (length != 0)
		        ulong local21 = 0

		        ProjectM.GlobalCastleManager component3 = game.GetComponent<Unity.Transforms.Rotation>()

		        if (component3 == 0)

		            Unity.Entities.Entity entity = game.InstantiateEntityImmediate()
		        else
		        endif
                

		        Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_Summon_Castle_Entry> buffer2 = .GetBuffer<ProjectM.Gameplay.Scripting.Script_Summon_Castle_Entry>()

		        Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		        if (nativeArray <= 0)
                    goto INSN_1837885CA
                endif
		          = .

		        T item = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        System.Boolean boolean = .CheckAnyOrAll()

		        if (boolean == False)
                    goto INSN_183788479
                endif

		        Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInSphere = ProjectM.Scripting.Game/Physics.GetEntitiesInSphere()

		        if (entitiesInSphere == 0)
                    goto INSN_183788479
                endif
		        ulong local36 = 0

		        ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		        ProjectM.Gameplay.Scripting.Script_Summon_Castle/CastleManagerUtility/Result result = ProjectM.Gameplay.Scripting.Script_Summon_Castle/CastleManagerUtility.CanBuildCastle(game, local36, terrainChunk, owner) //(ServerGameManager& game, Entity globalCastleManagerEntity, TerrainChunk chunkCoordinate, Entity owner)
		        System.Int32 local39 = result.value__

		        if (result != 3)
                    goto INSN_183788434
                endif

		        System.Boolean boolean2 = game.TryRemoveInventoryItem()

		        if (boolean2 != False)
                    goto INSN_183788481
                endif

		        INSN_183788434:
		        local21 += 1

		        if (game != 1)
                    goto INSN_1837885A7
                endif

		        INSN_183788479:

		        INSN_183788481:

		        if (boolean2 <= False)
                    goto INSN_1837884B1
                endif

		        game.Destroy(owner) //(Entity entity)

		        if (boolean2 != False)
                    goto INSN_183788490
                endif

		        INSN_1837884B1:

		        ProjectM.Gameplay.Scripting.Script_Summon_Castle/CastleManagerUtility.BuildCastle(game, owner, terrainChunk, owner) //(ServerGameManager& game, Entity globalCastleManagerEntity, TerrainChunk chunkCoordinate, Entity owner)

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Summon_Castle_DataShared>()

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Summon_Castle_DataShared>()
		        return

		        INSN_1837885A7:

		        if (game == 0)
                    goto INSN_1837885CA
                endif

		        if (game != 2)
                    goto INSN_18378855D
                endif

		        INSN_1837885CA:
		        ulong local44 = 0

		        game.CreateScrollingCombatText()
		    endif
            
		    ulong local47 = 0
		    ulong local49 = 0

		    game.CreateScrollingCombatText()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle/Server
	System.Void .ctor()

		base.OnCreateForCompiler()
		return



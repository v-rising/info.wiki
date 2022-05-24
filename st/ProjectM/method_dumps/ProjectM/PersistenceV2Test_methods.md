Type: PersistenceV2Test


	Generated Pseudocode:

	Declaring Type: ProjectM.PersistenceV2Test
	static Unity.Entities.World CreateLoadTestWorld(ProjectM.GameBootstrap gameBootstrap, System.Boolean forceUseSubScenes, System.Boolean keepLoadedDataAfterLoad)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<System.Type> list = new System.Collections.Generic.List`1<System.Type>()

		list..ctor()
		ulong local6 = 0

		System.Type[] sceneSystemTypes = ProjectM.WorldConfigUtilities.GetSceneSystemTypes()

		list.AddRange(sceneSystemTypes) //(IEnumerable`1 collection)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'InitializationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		list.Add(typeFromHandle) //(T item)
		ulong local10 = 0

		System.Collections.Generic.IEnumerable`1<System.Type> typesWithAttribute = SlowTypeLookupForBuilds.GetTypesWithAttribute<ProjectM.PersistenceV2/PersistenceTestingSystemAttribute>(local10) //(Boolean cacheResult)

		list.AddRange(typesWithAttribute) //(IEnumerable`1 collection)
		Unity.Entities.World world = new Unity.Entities.World()

		world..ctor("PersistenceTest", 9) //(String name, WorldFlags flags)

		System.Type[] typeArray = list.ToArray()

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'InitializationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'SimulationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		ProjectM.CustomWorldSpawning.AddSystemsToWorld(world, 0x80000000, typeArray, typeFromHandle2, typeFromHandle3, local3, local3) //(World world, WorldType worldType, Type[] systemTypes, Type initializationSystemGroupType, Type simulationSystemGroupType, Type presentationSystemGroupType, CustomWorld customWorld)

		ProjectM.GameDataSubSceneSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSubSceneSystem>()
		ulong local22 = 0

		ProjectM.GameDataBootstrap gameDataBootstrap = gameBootstrap.GetGameDataBootstrap(local22) //(Boolean displayDialogOnError)
		ProjectM.Terrain.WorldBehaviour terrainOwner = gameBootstrap.TerrainOwner
		ulong local25 = 0

		ProjectM.GameDataSettings gameDataSettings = ProjectM.SettingsManager.GameDataSettings

		if ( != local3)

		    Unity.Entities.EntityManager entityManager = world.EntityManager
		    Unity.Entities.ComponentType[] local29 = new Unity.Entities.ComponentType[1]

		    System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'KeepDataAfterPersistenceTestSingleton' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		    local29[0] = componentType

		    Unity.Entities.Entity entity = .CreateEntity(local29) //(ComponentType[] types)
		else
		endif
        

		if ( != local3)
            goto INSN_184A4294E
        endif
		System.Boolean local38 = gameDataSettings.ConversionMethod == local3

		INSN_184A4294E:

		terrainOwner.SetupTerrain()

		if (local38 == False)
            goto INSN_184A42A8F
        endif
		System.Collections.Generic.List`1<Unity.Scenes.SubScene> gameDataSubScenes = gameDataBootstrap.GameDataSubScenes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_184A42A1E
        endif

		existingSystem.LoadGameDataSubSceneAsync()

		INSN_184A42A1E:
		local3 += 1
		ulong local44 = 0

		.Dispose()

		if (gameDataSettings != 0)
            goto INSN_184A42B66
        endif

		if (local3 == 0)
            goto INSN_184A42A8F
        endif
		System.Int32 -1 = 4294967295

		if ( == 336)
            goto INSN_184A42B24
        endif

		INSN_184A42A8F:
		ulong local45 = 0

		..ctor(local36) //(T value)

		gameDataBootstrap.CopyConvertedPrefabsIntoTargetWorld()

		ProjectM.PrefabInitializationGroup existingSystem2 = world.GetExistingSystem<ProjectM.PrefabInitializationGroup>()

		existingSystem2.Update()

		INSN_184A42B24:

		Unity.Entities.ScriptBehaviourUpdateOrder.AddWorldToCurrentPlayerLoop(world) //(World world)
		return world
		throw new System.NullReferenceException()

		INSN_184A42B66:



	Generated Pseudocode:

	Declaring Type: ProjectM.PersistenceV2Test
	static System.Void TriggerNewLoad(Unity.Entities.World world, System.String saveDirectoryPath, System.String saveToLoad)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		ProjectM.GameDataSettings gameDataSettings = ProjectM.SettingsManager.GameDataSettings

		ProjectM.LoadPersistenceSystemV2 existingSystem = world.GetExistingSystem<ProjectM.LoadPersistenceSystemV2>()

		existingSystem.ResetLoadedPersistenceForTest()

		Unity.Entities.EntityManager entityManager = world.EntityManager
		System.Int32 1 = 1
		Unity.Entities.EntityQueryDesc[] local11 = new Unity.Entities.EntityQueryDesc[0]
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[0]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ServerRuntimeSettings' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local12[0] = componentType
		System.Int32 3 = 3

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(3, local12) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_184A42FFB
            endif
		endif
        
		local11[0] = entityQueryDesc

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		Unity.Entities.EntityManager entityManager2 = world.EntityManager

		.DestroyEntity()

		ProjectM.ServerRuntimeSettings serverRuntimeSettings = ProjectM.ServerWorldManager.CreateSaveConfiguration()
		  = serverRuntimeSettings.

		if (gameDataSettings != 0)
            goto INSN_184A42E80
        endif

		Unity.Entities.EntityManager entityManager3 = world.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()

		Unity.Entities.EntityManager entityManager4 = world.EntityManager

		if (gameDataSettings != 0)
            goto INSN_184A42F30
        endif

		System.Boolean boolean = .AddComponentData<ProjectM.ServerRuntimeSettings>()

		.Dispose()

		if (local21 != 0)
            goto INSN_184A43021
        endif
		return
		throw new System.IndexOutOfRangeException()

		INSN_184A42FFB:

		INSN_184A43021:



	Generated Pseudocode:

	Declaring Type: ProjectM.PersistenceV2Test
	static System.Void DestroyLoadTest(Unity.Entities.World world)

		if (world != 0)

		    System.Boolean isCreated = world.IsCreated

		    if (isCreated != False)

		        Unity.Entities.ScriptBehaviourUpdateOrder.RemoveWorldFromCurrentPlayerLoop(world) //(World world)

		        world.Dispose()
		    endif
            
		endif
        
		return



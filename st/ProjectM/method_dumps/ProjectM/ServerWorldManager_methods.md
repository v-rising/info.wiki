Type: ServerWorldManager


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWorldManager
	Unity.Entities.World get_ServerWorld()
		ProjectM.CustomWorld _ServerWorld = this._ServerWorld

		if (_ServerWorld != 0)
		    Unity.Entities.World world = _ServerWorld.World
		    return world
		endif
        
		return _ServerWorld



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWorldManager
	System.Void InitializeGameBootstrap(ProjectM.GameBootstrap gameBootstrap)
		this._GameBootstrap = gameBootstrap



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWorldManager
	System.Void OnDestroy()

		this.DestroyServerWorld()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWorldManager
	System.Void DestroyServerWorld()
		ProjectM.CustomWorld _ServerWorld = this._ServerWorld

		if (_ServerWorld != 0)
		    Unity.Entities.World world = _ServerWorld.World

		    if (world != 0)

		        ProjectM.ServerBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ServerBootstrapSystem>()

		        if (existingSystem != 0)

		            existingSystem.Shutdown()
		        endif
                
		        ProjectM.CustomWorld _ServerWorld2 = this._ServerWorld

		        _ServerWorld2.Dispose()
		        this._ServerWorld = 0
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWorldManager
	System.Void BeginCreateServerWorld(ProjectM.ServerRuntimeSettings saveConfiguration)
		ulong local4 = 0

		System.String string = .ToString()

		if ( != local4)

		    T value = .Value
		    System.Int32 4 = 4
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if ( == local4)

		        System.String string2 = .ToString()
		    else
		    endif
            

		    System.String string3 = System.String.Concat("CreateAndHostServer - SaveDirectory:", string, ", Loaded Save:", "<None>") //(String str0, String str1, String str2, String str3)

		    UnityEngine.Debug.Log(string3) //(Object message)

		    this.DestroyServerWorld()
		    ulong local13 = 0

		    System.Collections.Generic.IReadOnlyList`1<System.Type> allSystems = ProjectM.Bootstrap.GetAllSystems(local13) //(Boolean requireExecuteAlways)
		    Unity.Entities.World world = new Unity.Entities.World()

		    world..ctor()

		    Unity.Entities.EntityManager entityManager = world.EntityManager

		    Unity.Entities.Entity entity = .CreateEntity()

		    Unity.Entities.EntityManager entityManager2 = world.EntityManager
		      = saveConfiguration.

		    if (world != 0)
                goto INSN_1848CC110
            endif

		    System.Boolean boolean = .AddComponentData<ProjectM.ServerRuntimeSettings>()

		    Unity.Entities.World world2 = base.World

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ServerInitializationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'ServerSimulationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    ProjectM.CustomWorld customWorld = ProjectM.CustomWorldSpawning.SetupWorldWithCustomRootGroups()
		    this._ServerWorld = customWorld

		    ProjectM.ServerInitializationSystemGroup existingSystem = world.GetExistingSystem<ProjectM.ServerInitializationSystemGroup>()

		    existingSystem.Update()
		      = saveConfiguration.

		    if (existingSystem != 0)
                goto INSN_1848CC250
            endif

		    if ( == local4)
                goto INSN_1848CC315
            endif

		    Unity.Entities.EntityManager entityManager3 = world.EntityManager
		    System.Int64 local36 = 1
		    Unity.Entities.ComponentType[] local37 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceDebuggingEnabled>()
		    local37[0] = componentType

		    Unity.Entities.Entity entity2 = .CreateEntity(local37) //(ComponentType[] types)

		    INSN_1848CC315:
		    ProjectM.GameBootstrap _GameBootstrap = this._GameBootstrap
		    ulong local43 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_GameBootstrap, local43) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_1848CC3AF
            endif
		    ProjectM.CustomWorld _ServerWorld = this._ServerWorld

		    if (_ServerWorld == 0)
                goto INSN_1848CC3DB
            endif
		    Unity.Entities.World world3 = _ServerWorld.World

		    if (world3 == 0)
                goto INSN_1848CC3DB
            endif
		    ProjectM.GameBootstrap _GameBootstrap2 = this._GameBootstrap
		    System.Int64 local49 = 1

		    _GameBootstrap2.AddOrUpdatePhysicsSingleton(local4, local49) //(World targetWorld, Boolean disableDynamicPhysics)

		    INSN_1848CC3AF:

		    UnityEngine.Debug.LogError("Missing GameBootstrap") //(Object message)

		    INSN_1848CC3DB:

		    ProjectM.ServerBootstrapSystem existingSystem2 = world.GetExistingSystem<ProjectM.ServerBootstrapSystem>()
		      = saveConfiguration.

		    if (existingSystem2 != 0)
                goto INSN_1848CC400
            endif

		    existingSystem2.BeginSetupServer()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWorldManager
	ProjectM.ServerRuntimeSettings CreateSaveConfiguration(ProjectM.PrefabConversionMethod conversionMethod, System.String saveDirectoryPath, System.String saveToLoad, System.Boolean debugEventsDisabled, System.Boolean adminOnlyDebugEvents, System.Boolean enableDangerousDebugEvents, System.Boolean everyoneIsAdmin, ProjectM.FirstTimeSpawnServerSetting firstTimeSpawnServerSetting, System.Boolean enablePersistenceDebuggingingOnStartup, System.Boolean keepAliveOnError)
		ulong local11 = 0

		ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings
		System.Int32 autoSaveCount = serverHostSettings.AutoSaveCount

		ProjectM.ServerRuntimeSettings serverRuntimeSettings = ProjectM.ServerWorldManager.CreateSaveConfiguration()
		  = serverRuntimeSettings.
		this. = constant11
		this. = 
		this. = constant11
		this. = 
		this. = constant11
		this. = 
		this. = constant11
		this. = 

		if (serverHostSettings == 0)
		    this. = constant11
		    this.m_StatePtr = 
		    return this
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWorldManager
	static ProjectM.ServerRuntimeSettings CreateSaveConfiguration(ProjectM.PrefabConversionMethod conversionMethod, System.String saveDirectoryPath, System.String saveToLoad, System.Boolean debugEventsDisabled, System.Boolean adminOnlyDebugEvents, System.Boolean enableDangerousDebugEvents, System.Boolean everyoneIsAdmin, ProjectM.FirstTimeSpawnServerSetting firstTimeSpawnServerSetting, System.Boolean autoSave, System.Int32 autoSaveCount, System.Single autoSaveIntervalSeconds, System.Boolean saveOnExit, System.Boolean enablePersistenceDebuggingingOnStartup, System.Boolean keepAliveOnError)

		..ctor(saveToLoad) //(String source)
		System.Int64 local18 = 4

		[instruction error - managed method being called is null]

		if (constant5 != 0)
		    debugEventsDisabled. = .ctor
		    debugEventsDisabled. = 
		    debugEventsDisabled. = .ctor
		    debugEventsDisabled. = 
		    debugEventsDisabled. = .ctor
		    debugEventsDisabled. = 
		    debugEventsDisabled. = .ctor
		    debugEventsDisabled. = 

		    if (constant5 == 0)
		    else

		        debugEventsDisabled..ctor()
		          = debugEventsDisabled.
		          = debugEventsDisabled.
		          = debugEventsDisabled.
		          = debugEventsDisabled.
		          = debugEventsDisabled.
		          = debugEventsDisabled.
		          = debugEventsDisabled.

		        if (constant5 == 0)

		            debugEventsDisabled..ctor(local18) //(T value)
		            debugEventsDisabled. = constant7
		            debugEventsDisabled. = 
		            debugEventsDisabled. = constant7
		            debugEventsDisabled. = 
		            debugEventsDisabled. = constant7
		            debugEventsDisabled. = 
		            debugEventsDisabled. = constant7
		            debugEventsDisabled. = 

		            if (constant5 != 0)
                        goto INSN_1848CC740
                    endif
		        endif
                
		        debugEventsDisabled.m_value = 0
		        debugEventsDisabled. = constant7
		        debugEventsDisabled. = 
		        debugEventsDisabled. = constant7
		        debugEventsDisabled. = 
		        debugEventsDisabled. = constant7
		        debugEventsDisabled. = 
		        debugEventsDisabled. = constant7
		        debugEventsDisabled. = 

		        if (constant5 != 0)
                    goto INSN_1848CC7B0
                endif
		        debugEventsDisabled.m_value = 0
		        conversionMethod. = constant7
		        conversionMethod. = 
		        conversionMethod. = constant7
		        conversionMethod. = 
		        conversionMethod. = constant7
		        conversionMethod. = 
		        conversionMethod. = constant7
		        conversionMethod. = 

		        if (constant5 != 0)
                    goto INSN_1848CC870
                endif
		        conversionMethod.value__ = constant7
		        conversionMethod. = 
		        return conversionMethod



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWorldManager
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWorldManager
	System.Void FinalizeCreateServerWorld()
		ProjectM.CustomWorld _ServerWorld = this._ServerWorld

		if (_ServerWorld != 0)
		    Unity.Entities.World world = _ServerWorld.World

		    ProjectM.ServerBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ServerBootstrapSystem>()

		    existingSystem.FinalizeSetupServer()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWorldManager
	System.Void AddOrUpdatePhysicsSingleton()
		ProjectM.GameBootstrap _GameBootstrap = this._GameBootstrap
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_GameBootstrap, local3) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.CustomWorld _ServerWorld = this._ServerWorld

		    if (_ServerWorld == 0)
                goto INSN_1848CBE5A
            endif
		    Unity.Entities.World world = _ServerWorld.World

		    if (world == 0)
                goto INSN_1848CBE5A
            endif
		    ProjectM.GameBootstrap _GameBootstrap2 = this._GameBootstrap
		    ulong local8 = 0

		    _GameBootstrap2.AddOrUpdatePhysicsSingleton(local8, True) //(World targetWorld, Boolean disableDynamicPhysics)
		    return
		endif
        

		UnityEngine.Debug.LogError("Missing GameBootstrap") //(Object message)

		INSN_1848CBE5A:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWorldManager
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerWorldManager
	System.Void OnCreateForCompiler()

		base..ctor()
		return



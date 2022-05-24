Type: RuntimeConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.RuntimeConversionSystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._RuntimeSettingsAccessor = constant8

		Unity.Entities.World world = base.World
		System.String Name = world.<Name>k__BackingField

		System.String string = System.String.Concat("RuntimeConversionWorld_", Name) //(String str0, String str1)
		Unity.Entities.World world2 = new Unity.Entities.World()

		world2..ctor(string, 9) //(String name, WorldFlags flags)

		Unity.Scenes.ProcessAfterLoadGroup.CreateAndAddGroupToWorld(world2) //(World world)
		this._ConversionWorld = world2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RuntimeConversionSystem
	Unity.Entities.World CreateConversionWorld()

		Unity.Entities.World world = base.World
		System.String Name = world.<Name>k__BackingField

		System.String string = System.String.Concat("RuntimeConversionWorld_", Name) //(String str0, String str1)
		Unity.Entities.World world2 = new Unity.Entities.World()

		world2..ctor(string, 9) //(String name, WorldFlags flags)

		Unity.Scenes.ProcessAfterLoadGroup.CreateAndAddGroupToWorld(world2) //(World world)
		return world2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RuntimeConversionSystem
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: ProjectM.RuntimeConversionSystem
	System.Void OnDestroy()

		.Dispose()

		Unity.Entities.World world = base.World
		System.String Name = world.<Name>k__BackingField

		System.String string = System.String.Concat("[", Name, "] Disposing RuntimeConversion (with BlobAssetStore)") //(String str0, String str1, String str2)

		UnityEngine.Debug.Log(string) //(Object message)
		Unity.Entities.BlobAssetStore _BlobAssetStore = this._BlobAssetStore

		if (_BlobAssetStore != 0)

		    _BlobAssetStore.Dispose()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RuntimeConversionSystem
	Unity.Entities.Entity Convert(UnityEngine.GameObject gameObject, System.Boolean runPostProcessingAndMoveEntities, System.Boolean silentConversion)
		ProjectM.RuntimeConversionSystem/<>c__DisplayClass7_0 enumeratorInstance = new ProjectM.RuntimeConversionSystem/<>c__DisplayClass7_0()

		enumeratorInstance..ctor()
		ulong local6 = 0
		enumeratorInstance.silentConversion = silentConversion

		if (silentConversion == False)

		    Unity.Entities.World world = base.World
		    System.String Name = world.<Name>k__BackingField

		    System.String name = gameObject.name

		    System.String string = System.String.Concat("[", Name, "] Triggering RuntimeConversion of ", name) //(String str0, String str1, String str2, String str3)

		    UnityEngine.Debug.Log(string) //(Object message)
		endif
        
		Unity.Entities.BlobAssetStore _BlobAssetStore = this._BlobAssetStore

		if (_BlobAssetStore != 0)
            goto INSN_181215DCA
        endif
		Unity.Entities.BlobAssetStore blobAssetStore = new Unity.Entities.BlobAssetStore()

		blobAssetStore..ctor()
		this._BlobAssetStore = blobAssetStore
		Unity.Entities.BlobAssetStore _BlobAssetStore2 = this._BlobAssetStore

		INSN_181215DCA:
		Unity.Entities.World _ConversionWorld = this._ConversionWorld
		ProjectM.TemporaryConversionSettings temporaryConversionSettings = new ProjectM.TemporaryConversionSettings()

		temporaryConversionSettings..ctor(_ConversionWorld, 4, _BlobAssetStore2) //(World destinationWorld, ConversionFlags conversionFlags, BlobAssetStore blobAssetStore)
		System.Action`1<Unity.Entities.World> conversionWorldCreated = temporaryConversionSettings.ConversionWorldCreated
		System.Action`1<Unity.Entities.World> action = new System.Action`1<Unity.Entities.World>()

		action..ctor(enumeratorInstance, {'<Convert>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Combine(conversionWorldCreated, action) //(Delegate a, Delegate b)

		if (delegate == 0)
            goto INSN_181215E58
        endif

		if (delegate == 0)
            goto INSN_181215EE0
        endif

		INSN_181215E58:
		temporaryConversionSettings.ConversionWorldCreated = delegate

		Unity.Entities.Entity entity = Unity.Entities.GameObjectConversionUtility.ConvertGameObjectHierarchy(gameObject, temporaryConversionSettings) //(GameObject root, GameObjectConversionSettings settings)

		if ( != local6)
            goto INSN_181215EBC
        endif
		ulong local26 = 0

		[instruction error - managed method being called is null]
		return entity

		INSN_181215EBC:

		Unity.Entities.Entity entity2 = this.RunPostProcessingInConversionWorldAndMoveEntities()
		throw new System.NullReferenceException()

		INSN_181215EE0:



	Generated Pseudocode:

	Declaring Type: ProjectM.RuntimeConversionSystem
	System.Void CopyConvertedPrefabsAndPostProcess(Unity.Entities.World prefabConversionWorld, System.Nullable`1<ProjectM.LoadToTargetWorld> simulatedLoadToWorld)
		ulong local3 = 0

		ProjectM.RuntimeConversionSystem existingSystem = prefabConversionWorld.GetExistingSystem<ProjectM.RuntimeConversionSystem>()
		Unity.Entities.World _ConversionWorld = existingSystem._ConversionWorld
		Unity.Entities.World _ConversionWorld2 = this._ConversionWorld
		Unity.Entities.World world = new Unity.Entities.World()

		world..ctor("Temp", 9) //(String name, WorldFlags flags)

		Unity.Entities.EntityManager entityManager = world.EntityManager

		Unity.Entities.EntityManager entityManager2 = _ConversionWorld.EntityManager

		.CopyAndReplaceEntitiesFrom(entityManager2) //(EntityManager srcEntityManager)

		Unity.Entities.EntityManager entityManager3 = world.EntityManager
		Unity.Entities.EntityQueryDesc[] local16 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameDataBootstrap/NonConvertedPrefabTag>()
		local17[0] = componentType
		System.Int32 3 = 3

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(3, local17) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_1812161B7
            endif
		endif
        
		local16[0] = entityQueryDesc

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		Unity.Entities.EntityManager entityManager4 = world.EntityManager

		.DestroyEntity()

		.Dispose()

		Unity.Entities.EntityManager entityManager5 = _ConversionWorld2.EntityManager

		Unity.Entities.EntityManager entityManager6 = world.EntityManager

		.MoveEntitiesFrom(entityManager6) //(EntityManager srcEntities)

		world.Dispose()
		ulong local34 = 0

		System.Int64 workingSet = System.Environment.WorkingSet
		  = simulatedLoadToWorld.

		Unity.Entities.Entity entity = this.RunPostProcessingInConversionWorldAndMoveEntities()
		return
		throw new System.NullReferenceException()

		INSN_1812161B7:



	Generated Pseudocode:

	Declaring Type: ProjectM.RuntimeConversionSystem
	Unity.Entities.Entity RunPostProcessingInConversionWorldAndMoveEntities(Unity.Entities.World conversionWorld, Unity.Entities.Entity optionalResultEntity, System.Boolean useSimulatedLoadToWorld, ProjectM.LoadToTargetWorld simulatedLoadToWorld)
		ulong local6 = 0
		ulong local9 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.WorldTypeSingleton>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = conversionWorld.EntityManager

		    Unity.Entities.Entity entity = .CreateEntity()

		    if (useSimulatedLoadToWorld == False)

		        ProjectM.WorldTypeSingleton singleton = .GetSingleton<ProjectM.WorldTypeSingleton>()
		        ProjectM.WorldType local16 = singleton.WorldType

		        System.Boolean boolean2 = .HasSingleton()

		        if (boolean2 == False)

		            if (local16 == 2)

		                UnityEngine.Debug.LogError("Missing ServerSaveConfiguration when converting assets on server!") //(Object message)
		            endif
                    
		        else

		            ProjectM.ServerRuntimeSettings singleton2 = .GetSingleton<ProjectM.ServerRuntimeSettings>()
		              = singleton2.

		            System.Boolean boolean3 = .HadLoadFile()
		        else
		        endif
                

		        Unity.Entities.EntityManager entityManager2 = conversionWorld.EntityManager

		        System.Boolean boolean4 = .AddComponentData<ProjectM.LoadToTargetWorld>()

		        Unity.Scenes.ProcessAfterLoadGroup existingSystem = conversionWorld.GetExistingSystem<Unity.Scenes.ProcessAfterLoadGroup>()

		        existingSystem.Update()

		        Unity.Entities.EntityManager entityManager3 = conversionWorld.EntityManager

		        .DestroyEntity(entity) //(Entity entity)
		        ulong local35 = 0

		        [instruction error - managed method being called is null]

		        Unity.Entities.EntityManager entityManager4 = conversionWorld.EntityManager
		        System.Int32 3 = 3

		        Unity.Collections.NativeArray`1<Unity.Entities.EntityRemapUtility/EntityRemapInfo> nativeArray = .CreateEntityRemapArray()

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        Unity.Entities.EntityManager entityManager6 = conversionWorld.EntityManager

		        .MoveEntitiesFrom()
		        ulong local46 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (entityManager6 == 0)
                    goto INSN_1812168C5
                endif
		        System.Int32 local48 = optionalResultEntity.Index

		        INSN_1812168C5:
		        throw new System.MissingMethodException()

		        if (local40 != 0)
                    goto INSN_181216984
                endif

		        Unity.Entities.EntityManager entityManager7 = .EntityManager

		        ProjectM.NewPrefabsRegisteredEvent.SpawnMidFrame(entityManager7) //(EntityManager entityManager)
		        return local49
		    endif
            

		    Unity.Entities.World world = base.World
		    System.String Name = world.<Name>k__BackingField

		    System.String string = System.String.Concat("WorldTypeSingleton is needed in the world to be able to convert to it! World: ", Name) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ulong local60 = 0

		    [instruction error - managed method being called is null]
		    throw new System.NullReferenceException()

		    INSN_181216984:



	Generated Pseudocode:

	Declaring Type: ProjectM.RuntimeConversionSystem
	System.Void UpdateConvertOnDemandLogs()



	Generated Pseudocode:

	Declaring Type: ProjectM.RuntimeConversionSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RuntimeConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.WorldTypeSingleton>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_WorldTypeSingleton_0 = constant13
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerRuntimeSettings>()
		local5[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerRuntimeSettings_1 = constant19
		return
		throw new System.NullReferenceException()



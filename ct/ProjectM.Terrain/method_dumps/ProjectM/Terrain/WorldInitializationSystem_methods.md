Type: WorldInitializationSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldInitializationSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldConfigSingleton>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.WorldInitializationSystem/Initialized>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._WorldSetupQuery = constant15

		base.RequireSingletonForUpdate<ProjectM.Terrain.WorldAssetSingleton>()
		Unity.Entities.EntityQuery _WorldSetupQuery = this._WorldSetupQuery

		base.RequireForUpdate(_WorldSetupQuery) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldInitializationSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		Unity.Entities.World world = base.World
		System.String Name = world.<Name>k__BackingField

		System.String string = System.String.Concat("[", Name, "] World Asset Initialized") //(String str0, String str1, String str2)

		UnityEngine.Debug.Log(string) //(Object message)

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.Terrain.ManagedWorldAssetData>(singletonEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Terrain.ManagedWorldAssetData componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Terrain.ManagedWorldAssetData>(entityManager2, singletonEntity) //(EntityManager manager, Entity entity)

		    Unity.Entities.World world2 = base.World

		    ProjectM.Terrain.TerrainSurfaceManager existingSystem = world2.GetExistingSystem<ProjectM.Terrain.TerrainSurfaceManager>()

		    if (existingSystem != 0)
		        SurfacePalette surfacePalette = componentData.SurfacePalette

		        existingSystem.Initialize(surfacePalette) //(SurfacePalette surfacePalette)
		    endif
            

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.WorldAssetChunks> buffer = .GetBuffer<ProjectM.Terrain.WorldAssetChunks>()

		    Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		    Unity.Entities.Entity singletonEntity2 = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    System.Boolean boolean2 = .AddComponent<ProjectM.Terrain.WorldInitializationSystem/Initialized>(singletonEntity2) //(Entity entity)

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    System.Boolean boolean3 = .HasComponent<ProjectM.Terrain.EditorSpawnChunk>(singletonEntity2) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_182B24CB5
            endif

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		    ProjectM.Terrain.EditorSpawnChunk componentData2 = .GetComponentData<ProjectM.Terrain.EditorSpawnChunk>()
		    System.Boolean chunkHasSpawnPoints = componentData2.ChunkHasSpawnPoints

		    if ( <= local2)
                goto INSN_182B24C60
            endif

		    [instruction error - managed method being called is null]

		    if (local28 != 0)
                goto INSN_182B24E2C
            endif
		    local2 += 1
		    local2 += 16

		    INSN_182B24C60:

		    System.String string2 = .ToString()

		    System.String string3 = System.String.Concat("WorldSetup - Can't find Metadata entity for EditorSpawnChunk coordinate ", string2, ". Won't be able to load the requested start chunk!") //(String str0, String str1, String str2)

		    UnityEngine.Debug.LogError(string3) //(Object message)

		    INSN_182B24CB5:

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		    System.Boolean boolean4 = .HasComponent<ProjectM.Terrain.EditorChunkToLoadOnStartupElement>(singletonEntity2) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_182B24E9A
            endif

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.EditorChunkToLoadOnStartupElement> buffer2 = .GetBuffer<ProjectM.Terrain.EditorChunkToLoadOnStartupElement>()

		    Unity.Collections.NativeArray`1<T> nativeArray2 = .ToNativeArray()

		    System.String string4 = System.String.Format("[World Init] Will trigger SubScene load/conversion for {0} additional user-specified chunks", local60) //(String format, Object arg0)

		    UnityEngine.Debug.Log(string4) //(Object message)

		    while (local2 < )

		        while (local2 < )
		            local2 += local2

		            [instruction error - managed method being called is null]

		            if (local28 != 0)

		                Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                System.Boolean boolean5 = .AddComponent<ProjectM.Terrain.TriggerEditorSubSceneMetadataLoading>()
		            endif
                    
		            local2 += 1
		        endwhile
                
		        goto INSN_182B24E5C
                

		        Unity.Entities.EntityManager entityManager10 = base.EntityManager

		        System.Boolean boolean6 = .AddComponent<ProjectM.Terrain.BuildSubSceneBeforeEnterPlayMode>()

		        INSN_182B24E5C:
		        local2 += 1
		    endwhile
            
		    throw new System.MissingMethodException()

		    if (local73 != 0)
                goto INSN_182B24EE2
            endif

		    INSN_182B24E9A:
		    throw new System.MissingMethodException()
		    ulong local77 = 0

		    .Enabled = local77
		    return
		    throw new System.NullReferenceException()

		    INSN_182B24EE2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldInitializationSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldInitializationSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldAssetSingleton>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_WorldAssetSingleton_4 = constant13
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldConfigSingleton>()
		local5[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_WorldConfigSingleton_5 = constant19
		return
		throw new System.NullReferenceException()



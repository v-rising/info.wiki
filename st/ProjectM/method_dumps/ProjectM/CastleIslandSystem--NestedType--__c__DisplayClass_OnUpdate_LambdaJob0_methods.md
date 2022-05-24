Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleIslandSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CastleIsland& castleIsland)
		ulong local3 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ProjectM.CastleIslandSystem <>4__this = this.<>4__this

		    Unity.Entities.World world = <>4__this.World

		    Unity.Scenes.SceneSystem existingSystem = world.GetExistingSystem<Unity.Scenes.SceneSystem>()

		    ProjectM.GameBootstrap gameBootstrap = UnityEngine.Object.FindObjectOfType<ProjectM.GameBootstrap>()
		    Unity.Scenes.SubScene dynamicCastleIslandSubScene = gameBootstrap.DynamicCastleIslandSubScene
		    Unity.Entities.Hash128 _SceneGUID = dynamicCastleIslandSubScene._SceneGUID
		    ProjectM.CastleIslandSystem <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this2.EntityManager

		    ProjectM.Terrain.TerrainChunkMetadata componentData = <>4__this2.GetComponentData<ProjectM.Terrain.TerrainChunkMetadata>()
		      = componentData.
		      = componentData.
		    System.Byte byte0012 = componentData.ChunkName.bytes.offset0080.byte0012
		      = componentData.
		    System.Byte byte0124 = componentData.ChunkName.bytes.byte0124
		    <>4__this2. = constant34
		    ProjectM.Terrain.ChunkSceneType sceneType = componentData.SceneType
		    <>4__this2.m_StatePtr = byte0012
		      = componentData.
		    <>4__this2.<>OnUpdate_LambdaJob0_entityQuery = sceneType
		    System.Byte byte00122 = componentData.ChunkName.bytes.offset0016.byte0012
		    <>4__this2.<>OnUpdate_LambdaJob0_profilerMarker = byte0012
		    System.Byte byte00123 = componentData.ChunkName.bytes.offset0032.byte0012
		    <>4__this2._SingletonEntityQuery_WorldTypeSingleton_7.__seqno = byte00122
		    System.Byte byte00124 = componentData.ChunkName.bytes.offset0048.byte0012
		    <>4__this2. = byte00123
		    System.Byte byte00125 = componentData.ChunkName.bytes.offset0064.byte0012
		    <>4__this2. = byte00124
		    System.Byte byte00126 = componentData.ChunkName.bytes.offset0080.byte0012
		    <>4__this2. = byte00125
		    System.Byte byte00127 = componentData.ChunkName.bytes.offset0096.byte0012
		    <>4__this2. = byte00126
		    <>4__this2. = byte00127
		    <>4__this2. = byte0124
		    ProjectM.CastleIslandSystem <>4__this3 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this3.EntityManager

		    System.Boolean boolean2 = .AddComponentData<ProjectM.Terrain.AdditionalChunkScene>()
		    ProjectM.WorldType worldType = this.worldType

		    System.String string = System.String.Format("[{0}] Load castle chunk: {1} rotation: {2}", worldType, worldType, worldType) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.Log(string) //(Object message)
		else

		    System.String string2 = System.String.Format()

		    UnityEngine.Debug.LogError(string2) //(Object message)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleIslandSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.CastleIslandSystem/<>c__DisplayClass2_0& displayClass)
		this.metaDatas = constant1
		ProjectM.CastleIslandSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.WorldType worldType = displayClass.worldType
		this.worldType = worldType
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleIslandSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.CastleIslandSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.metaDatas = constant1
		ProjectM.CastleIslandSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		ProjectM.WorldType worldType = this.worldType
		displayClass.worldType = worldType
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleIslandSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleIslandSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleIslandSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.CastleIslandSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleIslandSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		ProjectM.CastleIslandSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleIslandSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleIslandSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.CastleIslandSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.CastleIslandSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleIslandSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CastleIslandSystem componentSystem, ProjectM.CastleIslandSystem/<>c__DisplayClass2_0& displayClass)
		this.metaDatas = constant1
		ProjectM.CastleIslandSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.WorldType worldType = displayClass.worldType
		this.worldType = worldType
		return



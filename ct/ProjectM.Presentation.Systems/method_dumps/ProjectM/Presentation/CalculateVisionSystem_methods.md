Type: CalculateVisionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CalculateVisionSystem
	ProjectM.Presentation.CalculateVisionSystem/VisionData GetVisionDataAsync(Unity.Jobs.JobHandle& jobHandle)
		  = jobHandle.
		il2cppMethodInfo. = 
		  = jobHandle.
		  = jobHandle.
		this. = 
		this.m_StatePtr = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CalculateVisionSystem
	System.Void OnCreate()

		ProjectM.LineOfSightVisionSettings lineOfSightVisionSettings = UnityEngine.Resources.Load<ProjectM.LineOfSightVisionSettings>("Rendering/LineOfSightVisionSettings") //(String path)
		this._Settings = lineOfSightVisionSettings
		ProjectM.LineOfSightVisionSettings _Settings = this._Settings
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Settings, local4) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Debug.LogError("Unable to get Line of sight vision settings at path Rendering/LineOfSightVisionSettings.") //(Object message)
		endif
        
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 4 = 4

		..ctor(0x4000, 4, local8) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local10 = 0
		ulong local11 = 0
		this._VisionArray = local7
		System.Int32 4 = 4

		..ctor(0x4000, 4, local11) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._TextureArray = local10

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CalculateVisionSystem
	System.Void OnStopRunning()
		ulong local1 = 0
		this._VisionData = local1
		this. = local1
		this._VisionData.TextureOffsetInTileSpace = local1
		this._VisionData.PlayerPosition = local1
		this._VisionData.PlayerPosition.z = local1

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CalculateVisionSystem
	System.Void OnDestroy()
		throw new System.MissingMethodException()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CalculateVisionSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 120 = 120

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalControlled>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		else
		    ulong local7 = 0

		    [instruction error - managed method being called is null]
		endif
        
		ulong local8 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean == False)
            goto INSN_182D50FE7
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<Unity.Transforms.Translation>()

		if (boolean2 == False)
            goto INSN_182D50FE7
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean3 = this.HasComponent<ProjectM.Vision>()

		INSN_182D50FE7:

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean4 = this.HasComponent<ProjectM.CanFly>()

		if (boolean4 != False)
            goto INSN_182D5101F
        endif

		INSN_182D5101F:
		ulong local20 = 0

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		ProjectM.CanFly componentData = this.GetComponentData<ProjectM.CanFly>(local20) //(Entity entity)

		System.Boolean boolean5 = ProjectM.ModifiableBool.op_Implicit()

		if (boolean3 != False)
            goto INSN_182D510A3
        endif
		ulong local29 = 0
		this._VisionData = local29
		this. = local29
		this._VisionData.TextureOffsetInTileSpace = local29
		this._VisionData.PlayerPosition = local29
		this._VisionData.PlayerPosition.z = local29

		INSN_182D510A3:
		System.Int32 120 = 120
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		ProjectM.Terrain.TerrainChunkLookup chunksAsync = .GetChunksAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()
		ulong local40 = 0

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>(local40) //(Entity entity)
		ulong local43 = 0
		  = componentData2.

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		ProjectM.Vision componentData3 = .GetComponentData<ProjectM.Vision>(local43) //(Entity entity)

		Unity.Mathematics.float3 snappedPosition = ProjectM.Tiles.TileUtility.GetSnappedPosition()
		System.Single single = snappedPosition.z

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.ChunkLineOfSight>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		  = bufferFromEntity2.
		Unity.Collections.NativeArray`1<ProjectM.Presentation.CalculateVisionSystem/LosData> _VisionArray = this._VisionArray

		SLSNativeArrayExtensions.Clear<ProjectM.Presentation.CalculateVisionSystem/LosData>(_VisionArray) //(NativeArray`1 source)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		Unity.Jobs.JobHandle dependency2 = .Dependency
		System.Int32 120 = 120

		.ScheduleTimeInitialize()

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.Presentation.CalculateVisionSystem/ProjectM.Presentation.<>c__DisplayClass_CopyData>()

		base.set_Dependency()
		ProjectM.LineOfSightVisionSettings _Settings = this._Settings
		ProjectM.LineOfSightVisionSettings _Settings2 = this._Settings

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		Unity.Jobs.JobHandle dependency3 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobExtensions.Schedule<ProjectM.Presentation.CalculateVisionSystem/CalculateVisionJob>()
		ProjectM.Terrain.TerrainManager _TerrainManager2 = this._TerrainManager
		this._JobHandle = constant92

		Unity.Jobs.JobHandle dependency4 = .Dependency
		Unity.Jobs.JobHandle _JobHandle = this._JobHandle

		[instruction error - managed method being called is null]

		_TerrainManager2.AddInputJobHandle()
		Unity.Collections.NativeArray`1<System.Byte> _TextureArray = this._TextureArray
		this._VisionData = _TextureArray
		this._VisionData.TextureOffsetInTileSpace = _TextureArray
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CalculateVisionSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CalculateVisionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalControlled_9 = constant12
		return
		throw new System.NullReferenceException()



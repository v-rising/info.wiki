Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.InputCommandDataProxy& inputCommandDataProxy, Unity.Entities.DynamicBuffer`1<ProjectM.Network.InputCommandBufferElement>& inputCommandBuffer, ProjectM.Controller& controller)
		System.Int64 local5 = 0x1010
		ulong local6 = 0
		ulong local7 = 0
		System.Int64 local8 = 304
		ulong local9 = 0
		System.Int32 96 = 96
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 108 = 108

		System.Int32 local13 = .Length

		if (local13 != 0)
		      = inputCommandDataProxy.

		    T local14 = .Item
		      = .
		      = .
		      = .
		      = .
		    ulong local16 = 0

		    if (local13 == 0)
		    else
		    endif
            
		      = inputCommandDataProxy.

		    System.Boolean local18 = .HasComponent()

		    System.Boolean local19 = .HasComponent()

		    System.Boolean local20 = .HasComponent()

		    System.Boolean local21 = .HasComponent()

		    System.Boolean local22 = .HasComponent()

		    System.Boolean local23 = .HasComponent()

		    System.Boolean local24 = .HasComponent()
		    ulong local25 = 0
		    System.Int32 100 = 100

		    T local26 = .Item
		      = .

		    if ( == 0)
                goto INSN_18203226B
            endif

		    T local27 = .Item
		      = .

		    INSN_18203226B:

		    if ( == 0)
                goto INSN_1820322B4
            endif

		    T local28 = .Item
		      = .

		    INSN_1820322B4:

		    if ( == 0)
                goto INSN_1820322F5
            endif

		    T local29 = .Item

		    INSN_1820322F5:

		    if ( == 0)
                goto INSN_18203233F
            endif

		    T local30 = .Item
		      = .
		      = .

		    INSN_18203233F:

		    if (local24 == False)
                goto INSN_182032399
            endif

		    T local31 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    INSN_182032399:
		    ulong local32 = 0
		    System.Int32 108 = 108
		    ulong local33 = 0

		    ProjectM.Network.ConstantCommandMountData.FromMounter()
		    System.Int32 local34 = this.currentFrame
		    ProjectM.Tiles.TileMapCollisionMath/TilePolygons local35 = this.tilePolygons
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local36 = this.tilePolygons.TriangleTopLeft
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local37 = this.tilePolygons.TriangleTopRight
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local38 = this.tilePolygons.TriangleBottomLeft
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local39 = this.tilePolygons.TriangleBottomRight
		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local40 = this.currentMapData._GetTileCollision
		    ProjectM.Tiles.TileMapCollisionMath/MapData local41 = this.currentMapData
		      = this.



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Network.PlayCommandsSystem_Server/<>c__DisplayClass12_0& displayClass)
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons local2 = displayClass.tilePolygons
		System.Double local3 = displayClass.currentTime
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local4 = displayClass.tilePolygons.TriangleTopLeft
		this.currentTime = local3
		System.Int32 local5 = displayClass.currentFrame
		this.tilePolygons = local2
		this.currentFrame = local5
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local6 = displayClass.tilePolygons.TriangleTopRight
		this.tilePolygons.TriangleTopLeft = local4
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local7 = displayClass.tilePolygons.TriangleBottomLeft
		this.tilePolygons.TriangleTopRight = local6
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local8 = displayClass.tilePolygons.TriangleBottomRight
		this.tilePolygons.TriangleBottomLeft = local7
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local9 = displayClass.currentMapData._GetTileCollision
		this.tilePolygons.TriangleBottomRight = local8
		ProjectM.Tiles.TileMapCollisionMath/MapData local10 = displayClass.currentMapData
		this.currentMapData = local10
		  = displayClass.
		this.currentMapData._GetTileCollision = local9



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Network.PlayCommandsSystem_Server/<>c__DisplayClass12_0& displayClass)
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons local2 = this.tilePolygons
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local3 = this.tilePolygons.TriangleTopLeft
		displayClass.currentTime = constant1
		System.Int32 local4 = this.currentFrame
		displayClass.tilePolygons = local2
		displayClass.currentFrame = local4
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local5 = this.tilePolygons.TriangleTopRight
		displayClass.tilePolygons.TriangleTopLeft = local3
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local6 = this.tilePolygons.TriangleBottomLeft
		displayClass.tilePolygons.TriangleTopRight = local5
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local7 = this.tilePolygons.TriangleBottomRight
		displayClass.tilePolygons.TriangleBottomLeft = local6
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local8 = this.currentMapData._GetTileCollision
		displayClass.tilePolygons.TriangleBottomRight = local7
		ProjectM.Tiles.TileMapCollisionMath/MapData local9 = this.currentMapData
		displayClass.currentMapData = local9
		  = this.
		displayClass.currentMapData._GetTileCollision = local8



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.Network.InputCommandBufferElement> runtime_inputCommandBuffer = runtimes.runtime_inputCommandBuffer
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.InputCommandDataProxy inputCommandDataProxy = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Controller controller = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Network.PlayCommandsSystem_Server componentSystem, ProjectM.Network.PlayCommandsSystem_Server/<>c__DisplayClass12_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PlayCommandsSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.InputCommandData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.InputCommandData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_InputCommandData_0 = constant17
		this._ComponentDataFromEntity_InputCommandData_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant20
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_LastTranslation_2 = constant23
		this._ComponentDataFromEntity_LastTranslation_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Velocity> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Velocity>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Velocity_3 = constant26
		this._ComponentDataFromEntity_Velocity_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MoveVelocity> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.MoveVelocity>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_MoveVelocity_4 = constant29
		this._ComponentDataFromEntity_MoveVelocity_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity6 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_Rotation_5 = constant32
		this._ComponentDataFromEntity_Rotation_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityAimData> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.EntityAimData>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_EntityAimData_6 = constant35
		this._ComponentDataFromEntity_EntityAimData_6.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Mounter> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.Mounter>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_Mounter_7 = constant37
		this._ComponentDataFromEntity_Mounter_7.m_Cache = m_Cache8
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Network.RunWithoutJobSystem_00002A7D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



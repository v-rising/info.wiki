Type: AnalyzeBloodFountainPlacementSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem
	System.Void OnCreate()

		if (constant1 == 0)
		endif
        

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData systemData = ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData.Create()
		this._PlacementSystemData = constant16
		ProjectM.Terrain.TerrainManager _TerrainManager = systemData._TerrainManager
		this._PlacementSystemData = _TerrainManager
		ProjectM.CastleBuilding.ApplyPlacementHistorySystem _ApplyPlacementHistorySystem = systemData._ApplyPlacementHistorySystem
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		  = systemData.
		this._PlacementSystemData = _TerrainManager
		  = systemData.
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		  = systemData.
		this._PlacementSystemData = _TerrainManager
		  = systemData.
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PreviewPlacementBuff>()
		local14[0] = componentType

		[instruction error - managed method being called is null]

		base.RequireForUpdate()

		base.RequireSingletonForUpdate<ProjectM.Network.LocalCharacter>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem
	System.Void OnUpdate()
		System.Int32 120 = 120
		ulong local3 = 0

		this.DrawDebug()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		ProjectM.PrefabGUID bloodFountainGUID = _PrefabCollectionSystem.BloodFountainGUID

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local12 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local12) //(IntPtr markerPtr)

		if (constant18 == 0)

		    .WriteToDisplayClass()
		    ulong local21 = 0

		    Unity.Entities.Entity territoryTesterPrefab = .TerritoryTesterPrefab

		    [instruction error - managed method being called is null]

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData jobData = .CreateJobData()

		    [instruction error - managed method being called is null]

		    Unity.Jobs.JobHandle dependency = .Dependency

		    .ScheduleTimeInitialize()

		    Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_UpdateBloodfountainPlacementAnalysis>()

		    .set_Dependency()

		    Unity.Jobs.JobHandle dependency2 = .Dependency

		    [instruction error - managed method being called is null]
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem
	System.Void DrawDebug()
		. = 18446744073709551614
		ulong local1 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.UI.DrawBloodFountainAnalysisSingleton>()

		if (boolean != False)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local6 = 0

		    .ScheduleTimeInitialize(this) //(AnalyzeBloodFountainPlacementSystem componentSystem)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>DrawDebug_LambdaJob0_entityQuery = this.<>DrawDebug_LambdaJob0_entityQuery
		    ulong local10 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>DrawDebug_LambdaJob0_profilerMarker = this.<>DrawDebug_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0>(local6, <>DrawDebug_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local6) //(IntPtr markerPtr)

		    if (constant16 != 0)
                goto INSN_180D867E6
            endif
		endif
        
		return

		INSN_180D867E6:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem
	static System.Boolean TryFindNextToCheck(Unity.Entities.DynamicBuffer`1<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer> blockBuffer, System.Int32& nextBlockToCheck)
		ulong local2 = 0
		System.Int64 local3 = 0x7FFFFFFF

		System.Int32 length = blockBuffer.Length

		if (length > 0)

		    T item = .Item

		    if ( == 1)
		         += local2
		        System.UInt64 local7 = (System.UInt64) local2 / 15
		        local7 += local7
		        System.Int64 local8 = local7 * 15
		        local2 -= local8
		        local2 += 18446744073709551609
		        local2 += 18446744073709551609

		        if (constant12 != 0xFFFFFFFFFFFFFFFF)

		            if (local2 < local3)
		            endif
                    
		            nextBlockToCheck.m_value = local2
		        endif
                
		        local2 += 1

		        System.Int32 length2 = blockBuffer.Length
		    endif
            
		    System.Boolean local10 = constant15 != 0xFFFFFFFFFFFFFFFF
		    return local10



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem
	static System.Void TryQueueBlockForAnalyze(Unity.Entities.DynamicBuffer`1<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer>& blockBuffer, Unity.Mathematics.int2 blockPos)
		ulong local2 = 0
		System.Int32 local3 = blockPos.x
		System.Boolean local4 = blockPos <= 15
		System.Boolean local5 = blockPos <= 15
		System.Boolean local6 = blockPos != 15

		if (local4 == False)

		    if (local4 == False)
		        System.Int64 local7 = 15
		        System.Int64 local8 = local7 * 15
		        local8 += local7

		        T item = .Item

		        if ( == 0)

		            blockBuffer.set_Item()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem
	static System.Int32 BlockToBufferIndex(System.Int32 blockX, System.Int32 blockY)
		System.Int64 local2 = 15
		System.Int64 local4 = blockY * 15
		local4 += blockX
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem
	static Unity.Mathematics.int2 BufferIndexToBlock(System.Int32 bufferIndex)
		 += bufferIndex
		System.UInt64 local2 = (System.UInt64) bufferIndex / 15
		local2 += local2
		System.Int64 local3 = local2 * 15
		bufferIndex -= local3
		return bufferIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem
	static System.Void UpdateOperation(Unity.Mathematics.float3 fountainWorldPosition, ProjectM.UI.AnalyzeBloodFountainPlacement& analyzeOperation, Unity.Entities.DynamicBuffer`1<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer> blockBuffer)

		[instruction error - managed method being called is null]
		System.Single single = fountainWorldPosition.z

		Unity.Mathematics.float3 snappedPosition = ProjectM.Tiles.TileUtility.GetSnappedPosition()
		System.Single single2 = snappedPosition.z

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()

		if (constant11 == int2)

		    if ( == int2)
                goto INSN_180D87DAB
            endif
		endif
        
		ulong local14 = 0
		analyzeOperation.DoneAnalyzing = local14
		analyzeOperation.FailedPlacements = local14
		analyzeOperation.TilePosition = int2

		blockBuffer.Clear()
		System.Int32 0 = 0

		if (0xFFFFFFF9 == 0)

		    if (0xFFFFFFF9 == 0)
		    else
		        ulong local15 = 0
		    endif
            

		    System.Int32 int32 = blockBuffer.Add()
		     += 1

		    if (0xFFFFFFF9 > 7)
		    endwhile
            
		    goto INSN_180D87D4D
            
		     += 1

		    if (0xFFFFFFF9 > 7)

		        INSN_180D87DAB:
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PreviewPlacementBuff>()
		local7[0] = componentType
		entityQueryDesc.All = local7
		System.Int64 local9 = 1
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.AnalyzeBloodFountainPlacement>()
		local10[0] = componentType2
		entityQueryDesc.None = local10

		[instruction error - managed method being called is null]
		ulong local13 = 0
		ulong local14 = 0
		System.Int32 constant36 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant35
		this._PreviewPlacementQuery = constant37

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant36' (constant value of type System.UInt16)}, local13, local14) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local16 = 1
		Unity.Entities.EntityQueryDesc[] local17 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local17[0] = entityQueryDesc2
		System.Int64 local20 = 3
		Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.AnalyzeBloodFountainPlacement>()
		local21[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer>()
		local21[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PreviewPlacementBuff>()
		local21[2] = componentType5
		entityQueryDesc2.All = local21

		[instruction error - managed method being called is null]
		this.<>UpdateBloodfountainPlacementAnalysis_entityQuery = constant65
		System.Int64 local26 = 1
		Unity.Entities.EntityQueryDesc[] local27 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local27[0] = entityQueryDesc3
		System.Int64 local30 = 3
		Unity.Entities.ComponentType[] local31 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.AnalyzeBloodFountainPlacement>()
		local31[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer>()
		local31[1] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PreviewPlacementBuff>()
		local31[2] = componentType8
		entityQueryDesc3.All = local31

		[instruction error - managed method being called is null]
		this.<>DrawDebug_LambdaJob0_entityQuery = constant88
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local38 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local38, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local42 = 0
		ulong local43 = 0
		System.Int32 constant98 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DrawDebug_LambdaJob0", {'constant98' (constant value of type System.UInt16)}, local42, local43) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DrawDebug_LambdaJob0_profilerMarker = intPtr2
		System.Int64 local45 = 1
		Unity.Entities.ComponentType[] local46 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local46[0] = componentType9

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalCharacter_4 = constant107
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PreviewPlacementBuff>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.AnalyzeBloodFountainPlacement>()
		local6[0] = componentType2
		entityQueryDesc.None = local6

		[instruction error - managed method being called is null]
		componentSystem. = constant32
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateBloodfountainPlacementAnalysis_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.AnalyzeBloodFountainPlacement>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PreviewPlacementBuff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDrawDebug_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.AnalyzeBloodFountainPlacement>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PreviewPlacementBuff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem
	static System.Void Initialize$<>c__DisplayClass_DrawDebug_LambdaJob0_RunWithoutJobSystem_00000315$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



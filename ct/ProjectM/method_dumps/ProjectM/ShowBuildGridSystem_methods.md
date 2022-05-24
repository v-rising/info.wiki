Type: ShowBuildGridSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowBuildGridSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ShowBuildGrid>()
		local2[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.DrawGrid>()
		local2[1] = componentType2

		[instruction error - managed method being called is null]
		this._NewPreviewQuery = constant25
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.Exclude<ProjectM.ShowBuildGrid>()
		local6[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ShowBuildGridSystem/ShowBuildGridActive>()
		local6[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DrawGrid>()
		local6[2] = componentType5

		[instruction error - managed method being called is null]
		this._CleanupPreviewQuery = constant36
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowBuildGrid>()
		local11[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowBuildGridSystem/ShowBuildGridActive>()
		local11[1] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DrawGrid>()
		local11[2] = componentType8

		[instruction error - managed method being called is null]
		this._ActiveGridQuery = constant47
		Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PreviewBuildingPlacement>()
		local16[0] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.IsPreviewingPlacement>()
		local16[1] = componentType10

		[instruction error - managed method being called is null]
		this._ActivePreviewQuery = constant55

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local22[0] = componentType11

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local22[1] = componentType12

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		this._LocalUserControllerQuery = constant65

		Unity.Entities.World world = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap orCreateSystem = world.GetOrCreateSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._TileModelSpatialLookupMap = orCreateSystem
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowBuildGridSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		while (local4 < )

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DrawGrid>()

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowBuildGridSystem/ShowBuildGridActive>()

		    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DrawGridBuffer>()
		    ulong local14 = 0

		    ..ctor(componentType, componentType2, componentType3) //(ComponentType a, ComponentType b, ComponentType c)

		    .AddComponents()
		    local4 += 1
		endwhile
        
		local4 += 1
		ulong local17 = 0
		throw new System.MissingMethodException()

		if (local4 != 0)
            goto INSN_18213AC92
        endif

		if (local4 == 0)
            goto INSN_18213A3FB
        endif
		System.Int32 -1 = 4294967295

		INSN_18213A3FB:
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .ToEntityArray()

		while (local17 < )

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DrawGrid>()

		    Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DrawGridBuffer>()

		    Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowBuildGridSystem/ShowBuildGridActive>()
		    ulong local29 = 0

		    ..ctor(componentType4, componentType5, componentType6) //(ComponentType a, ComponentType b, ComponentType c)

		    .RemoveComponent()
		    local17 += 1
		endwhile
        
		local20 += 1
		throw new System.MissingMethodException()

		if (local19 != 0)
            goto INSN_18213AC9D
        endif

		if (local20 == 0)
            goto INSN_18213A5BC
        endif
		System.Int32 local34 = local20 - 1

		INSN_18213A5BC:
		ulong local35 = 0

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray3 = .ToEntityArray()

		if (local5 <= 0)
            goto INSN_18213A625
        endif

		if (local5 != 0)
            goto INSN_18213A610
        endif

		INSN_18213A625:
		local34 += 1
		throw new System.MissingMethodException()

		if (local19 != 0)
            goto INSN_18213ACA8
        endif

		if (local34 == 0)
            goto INSN_18213A688
        endif
		System.Int32 local43 = local34 - 1
		if ( == 417) local34 = local43

		INSN_18213A688:
		ulong local44 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local43 != 0)
            goto INSN_18213AC58
        endif
		ulong local46 = 0

		System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local46, local43) //(Int32 culture, Boolean bUseUserOverride)
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray4 = .ToEntityArray()

		if (local5 <= 0)
            goto INSN_18213A715
        endif

		if (local5 != 0)
            goto INSN_18213A700
        endif

		INSN_18213A715:
		local34 += 1
		throw new System.MissingMethodException()

		if (local19 != 0)
            goto INSN_18213ACB3
        endif

		if (local34 == 0)
            goto INSN_18213A780
        endif
		System.Int32 local55 = local34 - 1
		if ( == 553) local34 = local55

		INSN_18213A780:
		ulong local56 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local55 != 0)
            goto INSN_18213AC58
        endif
		ulong local58 = 0

		System.Globalization.CultureData cultureData2 = System.Globalization.CultureData.GetCultureData(local58, local55) //(Int32 culture, Boolean bUseUserOverride)

		Unity.Collections.NativeArray`1<ProjectM.Controller> nativeArray5 = .ToComponentDataArray<ProjectM.Controller>()

		if ( == 0)
            goto INSN_18213A843
        endif
		  = .

		System.Boolean boolean = .TryGetSyncedEntity()

		if (boolean == False)
            goto INSN_18213A82F
        endif
		local34 += 1

		INSN_18213A82F:
		local34 += 1

		INSN_18213A843:
		local34 += 1
		throw new System.MissingMethodException()

		if (local19 != 0)
            goto INSN_18213ACBE
        endif

		if (local34 == 0)
            goto INSN_18213A8B8
        endif
		System.Int32 local71 = local34 - 1

		if (constant82 == 0x499)
            goto INSN_18213AC58
        endif
		if (constant82 == 701) local34 = local71

		INSN_18213A8B8:
		ulong local72 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local74 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local77 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_18213A94A
        endif
		 += 8

		INSN_18213A94A:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		ulong local82 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local74) //(IntPtr markerPtr)

		if (local19 != 0)
            goto INSN_18213ACC9
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData.

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		ProjectM.BoundsMinMax mergedBounds = ProjectM.Tiles.TileBoundsHelpers.GetMergedBounds()

		ProjectM.Tiles.GetPlacementInAreaWork/Result result = ProjectM.Tiles.GetPlacementInAreaWork.CreateAndRunJobs()
		Unity.Collections.NativeArray`1<ProjectM.PlacementData> placementArray = result.PlacementArray
		Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2,ProjectM.Tiles.GetPlacementInAreaWork/ConnectionData> tileModelConnections = result.TileModelConnections

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		ProjectM.Tiles.GetPlacementForEntityWork/Result mergedPlacement = ProjectM.Tiles.GetPlacementForEntityWork.GetMergedPlacement()
		Unity.Collections.NativeArray`1<ProjectM.PlacementData> placementArray2 = mergedPlacement.PlacementArray
		Unity.Collections.NativeArray`1<ProjectM.PlacementData> placementArray3 = mergedPlacement.PlacementArray

		Unity.Entities.BufferFromEntity`1<ProjectM.DrawGridBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.DrawGridBuffer>()
		  = bufferFromEntity.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DrawGrid> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.DrawGrid>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		ulong local113 = 0

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.ShowBuildGridSystem/ShowPreviewGridJob>()

		.Complete()

		.Dispose()

		.Dispose()

		INSN_18213AC58:
		return

		INSN_18213AC92:

		INSN_18213AC9D:

		INSN_18213ACA8:

		INSN_18213ACB3:

		INSN_18213ACBE:

		INSN_18213ACC9:



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowBuildGridSystem
	ProjectM.BoundsMinMax GetGridBounds(Unity.Mathematics.float3 position, System.Single radius)

		Unity.Mathematics.float3 snappedPosition = ProjectM.Tiles.TileUtility.GetSnappedPosition()
		System.Single single = snappedPosition.z

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()

		Unity.Mathematics.int2 int22 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		this. = int2
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowBuildGridSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowBuildGridSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.EditableTileModel>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.IsEditingTileModel>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant39' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowBuildGridSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.EditableTileModel>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.IsEditingTileModel>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowBuildGridSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000194E$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



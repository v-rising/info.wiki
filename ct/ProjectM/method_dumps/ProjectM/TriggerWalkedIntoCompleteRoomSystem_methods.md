Type: TriggerWalkedIntoCompleteRoomSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerWalkedIntoCompleteRoomSystem
	System.Void OnCreate()
		ulong local1 = 0

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CheckedEntities = local1

		Unity.Entities.World world = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem = world.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._TileModelSpatialLookupMap = existingSystem
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerWalkedIntoCompleteRoomSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerWalkedIntoCompleteRoomSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int64 local3 = 648
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 184
		ulong local7 = 0
		System.Int64 local8 = 272
		ProjectM.Tiles.TileModelSpatialLookupMap local9 = this._TileModelSpatialLookupMap
		ulong local10 = 0

		ProjectM.Tiles.SpatialLookupParams local11 = .GetLookupParamsAndComplete(local9) //(ComponentSystemBase system)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> local13 = local11.BoundsType
		Unity.Entities.LookupCache local14 = local11.BoundsType.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> local15 = local11.DestroyType
		Unity.Entities.LookupCache local16 = local11.DestroyType.m_Cache
		Unity.Collections.NativeList`1<Unity.Entities.Entity> local17 = this._CheckedEntities
		System.Int64 local18 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> local19 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloor>()
		Unity.Entities.LookupCache local21 = local19.m_Cache
		System.Int64 local22 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> local23 = .GetComponentDataFromEntity<ProjectM.TilePosition>()
		Unity.Entities.LookupCache local25 = local23.m_Cache
		System.Int64 local26 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> local27 = .GetComponentDataFromEntity<ProjectM.TileData>()
		Unity.Entities.LookupCache local29 = local27.m_Cache
		ulong local30 = 0

		ProjectM.TeamChecker local31 = ProjectM.TeamChecker.Create()
		System.Int32 2 = 2
		System.Int32 local32 = local31._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerWalkedIntoCompleteRoomSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerWalkedIntoCompleteRoomSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant32
		this._Query = constant33
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant43 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant43' (constant value of type System.UInt16)}, local18, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerWalkedIntoCompleteRoomSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerWalkedIntoCompleteRoomSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000019CB$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



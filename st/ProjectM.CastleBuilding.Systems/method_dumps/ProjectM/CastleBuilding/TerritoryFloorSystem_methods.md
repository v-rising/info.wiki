Type: TerritoryFloorSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem
	System.Collections.Generic.List`1<ProjectM.CastleBuilding.MinimapCastleGroup> GetPlayerTerritories()
		System.Collections.Generic.List`1<ProjectM.CastleBuilding.MinimapCastleGroup> _MinimapData = this._MinimapData
		return _MinimapData



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem
	System.Void UpdateMinimapGroupAllegiance(Unity.Collections.NativeList`1<System.Int32> index, Unity.Collections.NativeList`1<System.Boolean> value)
		ulong local3 = 0

		System.Int32 length = index.Length

		if (length > 0)
		    System.Collections.Generic.List`1<ProjectM.CastleBuilding.MinimapCastleGroup> _MinimapData = this._MinimapData

		    System.Int32 item = index.Item
		    ulong local7 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _MinimapData._items
		    T t = _items[item]

		    System.Boolean item2 = value.Item
		    t. = item2
		    local3 += 1

		    System.Int32 length2 = index.Length
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem
	Unity.Collections.NativeList`1<Unity.Entities.Entity> GetSampleEntities()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem
	System.Void OnCreate()
		System.Collections.Generic.List`1<ProjectM.CastleBuilding.MinimapCastleGroup> list = new System.Collections.Generic.List`1<ProjectM.CastleBuilding.MinimapCastleGroup>()

		list..ctor()
		this._MinimapData = list
		ulong local2 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._AllySampleEntities = local2

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._WorldFrame = constant23
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local6[0] = componentType

		[instruction error - managed method being called is null]
		this._EntityQuery = constant30

		base.RequireForUpdate()
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local11[0] = componentType2

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local11[1] = componentType3

		[instruction error - managed method being called is null]
		ulong local21 = 0
		this._LocalPlayerQuery = constant46
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._CachedTeamsChecked = local21

		ProjectM.CastleBuilding.TerritoryMeshCollection territoryMeshCollection = UnityEngine.Resources.Load<ProjectM.CastleBuilding.TerritoryMeshCollection>("TerritoryMeshCollection") //(String path)
		this._MeshCollection = territoryMeshCollection

		this.InitializeAll()

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		this.BuildMapMesh(localPlayer) //(Entity localPlayerEntity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem
	System.Void OnUpdate()
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.Entity local4 = this.GetLocalPlayer()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> local5 = this._CachedTeamsChecked
		ulong local6 = 0

		ProjectM.TeamChecker local7 = ProjectM.TeamChecker.Create()
		System.Int64 local8 = 2
		System.Int32 local9 = local7._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem
	System.Void BuildMapMesh(Unity.Entities.Entity localPlayerEntity)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Int64 local4 = 264
		ulong local5 = 0
		System.Int64 local6 = 256
		ulong local7 = 0
		ulong local8 = 0
		System.Int64 local9 = 128
		ulong local10 = 0
		System.Collections.Generic.List`1<ProjectM.CastleBuilding.MinimapCastleGroup> local11 = this._MinimapData

		local11.Clear()

		.Clear()
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local12 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local13 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local14 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local15 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		System.Int64 local16 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> local17 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloor>()
		Unity.Entities.LookupCache local19 = local17.m_Cache
		ulong local20 = 0

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.TerritoryTile> local21 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.TerritoryTile>()
		Unity.Entities.LookupCache local23 = local21.m_Cache
		ulong local24 = 0

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> local25 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache local27 = local25.m_Cache
		System.Int64 local28 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.RemovedCastleFloor> local29 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.RemovedCastleFloor>()
		Unity.Entities.LookupCache local31 = local29.m_Cache
		ulong local32 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local33 = base.Entities
		ulong local34 = 0
		System.Int64 local35 = 128
		ulong local36 = 0

		.ScheduleTimeInitialize(this, local12) //(TerritoryFloorSystem componentSystem, <>c__DisplayClass13_0& displayClass)
		ulong local37 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery local38 = this.<>BuildMapMesh_LambdaJob0_entityQuery
		ulong local39 = 0

		System.Boolean local40 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (local40 != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local41 = ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		ulong local42 = 0
		Unity.Profiling.ProfilerMarker local43 = this.<>BuildMapMesh_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0>()
		ulong local44 = 0
		ulong local45 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant86 != 0)
            goto INSN_184BE83FA
        endif
		ulong local46 = 0

		[instruction error - managed method being called is null]

		System.Int32 local47 = .Length
		System.Int64 local48 = 2

		if (constant86 != 0)
            goto INSN_184BE7D50
        endif

		Unity.Jobs.IJobParallelForExtensions.Run<ProjectM.CastleBuilding.BuildTerritoryMinimapMeshsJob>()
		ulong local49 = 0

		ProjectM.TeamChecker local50 = ProjectM.TeamChecker.Create()
		System.Int32 local51 = local50._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem
	System.Void InitializeAll()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		System.Int64 local4 = 488
		ulong local5 = 0
		System.Int64 local6 = 312
		ulong local7 = 0

		Unity.Entities.Entity local8 = this.GetLocalPlayer()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> local9 = this._CachedTeamsChecked
		ulong local10 = 0

		ProjectM.TeamChecker local11 = ProjectM.TeamChecker.Create()
		System.Int32 2 = 2
		System.Int32 local12 = local11._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem
	UnityEngine.Vector3 ConvertFloat3ToVector3(Unity.Mathematics.float3 toConvert)
		this. = 
		this. = 0
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem
	Unity.Entities.Entity GetLocalPlayer()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Controller> nativeArray = .ToComponentDataArray<ProjectM.Controller>()

		if ( > local2)
		      = .

		    System.Boolean boolean = .TryGetSyncedEntity(local2) //(Entity& entity)

		    if (boolean != False)
		    else
		    endif
            
		    throw new System.MissingMethodException()

		    if (constant16 != 0)
                goto INSN_184BE865C
            endif

		    if (local12 == 0)
                goto INSN_184BE864A
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_184BE864A
            endif
		    return local2

		    INSN_184BE864A:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_184BE865C:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.TerritoryTile>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleFloor>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>BuildMapMesh_LambdaJob0_entityQuery = constant35
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		ulong local20 = 0
		System.Int32 constant45 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("BuildMapMesh_LambdaJob0", {'constant45' (constant value of type System.UInt16)}, local18, local20) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>BuildMapMesh_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.CastleBuilding.TerritoryFloorSystem.<>GetEntityQuery_ForInitializeAll_LambdaJob0_From()
		this.<>InitializeAll_LambdaJob0_entityQuery = constant47
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local26 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local26, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		System.Int32 constant57 = 1
		ulong local30 = 0
		ulong local31 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("InitializeAll_LambdaJob0", {'constant57' (constant value of type System.UInt16)}, local30, local31) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>InitializeAll_LambdaJob0_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForBuildMapMesh_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.TerritoryTile>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleFloor>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForInitializeAll_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.TerritoryTile>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleFloor>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EditableTileModel>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TilePosition>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem
	static System.Void Initialize$<>c__DisplayClass_BuildMapMesh_LambdaJob0_RunWithoutJobSystem_0000016C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem
	static System.Void Initialize$<>c__DisplayClass_InitializeAll_LambdaJob0_RunWithoutJobSystem_00000175$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



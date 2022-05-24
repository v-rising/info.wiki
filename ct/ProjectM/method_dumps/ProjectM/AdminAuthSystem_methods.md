Type: AdminAuthSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.AdminAuthSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.ServerBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ServerBootstrapSystem>()
		this._ServerBootsrapSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AdminAuthSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.ServerBootstrapSystem _ServerBootsrapSystem = this._ServerBootsrapSystem
		ulong local4 = 0

		if (_ServerBootsrapSystem != 0)
		    ProjectM.ServerHostData _ServerHostData = _ServerBootsrapSystem._ServerHostData

		    if (_ServerHostData != 0)
		        System.UInt64 ownerPlatformId = _ServerHostData.OwnerPlatformId

		        ..ctor(ownerPlatformId) //(T value)
		    endif
            
		    ProjectM.FileUserList _AdminList = this._AdminList

		    _AdminList.Refresh()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local11 = 0

		    [instruction error - managed method being called is null]

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local11) //(IntPtr markerPtr)

		    if (constant16 != 0)
                goto INSN_1822F3AD2
            endif

		    [instruction error - managed method being called is null]

		    .Save()

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .DestroyEntity(local4) //(EntityQuery entityQuery)
		    return
		    throw new System.NullReferenceException()

		    INSN_1822F3AD2:



	Generated Pseudocode:

	Declaring Type: ProjectM.AdminAuthSystem
	System.Boolean IsAdmin(System.UInt64 platformId)

		Unity.Core.TimeData time = base.Time

		Unity.Core.TimeData time2 = base.Time
		ProjectM.FileUserList _AdminList = this._AdminList

		_AdminList.Refresh()
		ProjectM.FileUserList _AdminList2 = this._AdminList

		System.Boolean boolean = _AdminList2.Contains(platformId) //(UInt64 item)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AdminAuthSystem
	System.Void .ctor()
		ProjectM.FileUserList fileUserList = new ProjectM.FileUserList()

		fileUserList..ctor("adminlist.txt") //(String fileName)
		this._AdminList = fileUserList

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AdminAuthSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.AdminAuthEvent>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant29 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant28
		this._Query = constant30

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant29' (constant value of type System.UInt16)}, local9, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AdminAuthSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.AdminAuthEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



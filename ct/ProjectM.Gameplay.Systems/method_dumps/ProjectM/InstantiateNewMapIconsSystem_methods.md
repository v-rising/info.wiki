Type: InstantiateNewMapIconsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.InstantiateNewMapIconsSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem2

		Unity.Entities.World world3 = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world3) //(World world)
		this._IsServer = isServerWorld
		ulong local11 = 0
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local11

		if (this._IsServer == False)
		    Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[3]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		    local12[0] = componentType

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		    local12[1] = componentType2

		    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		    local12[2] = componentType3

		    [instruction error - managed method being called is null]
		    this._UserQuery = constant38
		    Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[4]

		    Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.MapIconPerUserData>()
		    local17[0] = componentType4

		    Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapIcon_Client>()
		    local17[1] = componentType5

		    Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AttachMapIconsToEntity>()
		    local17[2] = componentType6

		    Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		    local17[3] = componentType7

		    [instruction error - managed method being called is null]
		    this._MapIconQuery = constant50
		    return
		endif
        
		Unity.Entities.ComponentType[] local23 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local23[0] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local23[1] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.IsConnected>()
		local23[2] = componentType10

		[instruction error - managed method being called is null]
		this._UserQuery = constant62
		Unity.Entities.EntityQueryDesc[] local28 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local29 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadWrite<ProjectM.MapIconPerUserData>()
		local29[0] = componentType11

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapIcon_Server>()
		local29[1] = componentType12

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AttachMapIconsToEntity>()
		local29[2] = componentType13

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local29[3] = componentType14
		System.Int32 2 = 2

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(2, local29) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc == 0)
            goto INSN_1828D9A91
        endif

		if (entityQueryDesc == 0)
            goto INSN_1828D9BA8
        endif

		INSN_1828D9A91:
		local28[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InstantiateNewMapIconsSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InstantiateNewMapIconsSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.SpawnBarrier local3 = this._SpawnBarrier
		ulong local4 = 0

		[instruction error - managed method being called is null]
		ulong local5 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> local6 = .ToEntityArray()

		.Clear()
		ulong local8 = 0

		ProjectM.TeamChecker local9 = ProjectM.TeamChecker.CreateWithoutCache()
		System.Int64 local10 = 2
		System.Int32 local11 = local9._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.InstantiateNewMapIconsSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InstantiateNewMapIconsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



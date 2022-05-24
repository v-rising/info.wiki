Type: UpdateMapIconsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateMapIconsSystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._BalanceSettings = constant18

		Unity.Entities.World world = base.World

		ProjectM.DestroyBarrier existingSystem = world.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Network.NetworkIdSystem existingSystem2 = world2.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem2
		ulong local10 = 0
		System.Int32 10 = 10
		System.Int32 4 = 4

		..ctor(10, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local10
		Unity.Entities.EntityQueryDesc[] local11 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapIconPosition>()
		local14[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapIconData>()
		local14[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapIconTargetEntity>()
		local14[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local14[3] = componentType4
		entityQueryDesc.All = local14
		Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapIcon_Server>()
		local19[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapIcon_Client>()
		local19[1] = componentType6
		entityQueryDesc.Any = local19

		if (componentType6 != 0)
		    local11[0] = entityQueryDesc

		    [instruction error - managed method being called is null]
		    this._Query = constant62
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateMapIconsSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateMapIconsSystem
	System.Void OnUpdate()
		System.Int64 local1 = 0x1A60
		SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> local2 = this._BalanceSettings
		ulong local3 = 0
		ulong local4 = 0

		ProjectM.ServerGameBalanceSettings local5 = ProjectM.ServerGameBalanceSettings.Get()
		System.Int64 local6 = 0x5E8
		ulong local7 = 0

		ProjectM.SyncedServerDebugSettings local8 = ProjectM.SyncedServerDebugSettings.Get()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> local9 = this._CachedTeamsChecked
		ulong local10 = 0
		System.Boolean local11 = local8.EveryoneIsAdmin
		System.Boolean local12 = local8.AllWaypointsUnlocked
		System.Boolean local13 = local8._Initialized

		ProjectM.TeamChecker local14 = ProjectM.TeamChecker.Create()
		System.Int64 local15 = 2
		System.Int32 local16 = local14._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateMapIconsSystem
	static System.Void ResetMapIconUserData(ProjectM.MapIconData& mapIconData, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User>& getUser, Unity.Entities.BufferFromEntity`1<ProjectM.AttachMapIconsToEntity>& getAttachMapIconsToEntity, Unity.Entities.BufferFromEntity`1<ProjectM.MapIconPerUserData>& getMapIconPerUserData, Unity.Entities.Entity& targetEntity)
		ulong local5 = 0
		  = getMapIconPerUserData.

		System.Boolean boolean = .HasComponent()

		if (boolean != False)
		      = getAttachMapIconsToEntity.

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)
		          = getMapIconPerUserData.

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		          = getAttachMapIconsToEntity.

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		          = getUser.

		        T item3 = .Item
		        ulong local20 = 0

		        System.Int32 length = .Length

		        if (length > 0)

		            System.Int32 length2 = .Length
		            length2 += local20
		            local20 += 1

		            System.Int32 length3 = .Length
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateMapIconsSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateMapIconsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



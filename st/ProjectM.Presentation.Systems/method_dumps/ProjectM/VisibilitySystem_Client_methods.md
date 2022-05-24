Type: VisibilitySystem_Client


	Generated Pseudocode:

	Declaring Type: ProjectM.VisibilitySystem_Client
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem

		base.RequireSingletonForUpdate<ProjectM.Network.LocalControlled>()
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hideable>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.Hideable_CopyFromAttachParent>()
		local4[1] = componentType2

		[instruction error - managed method being called is null]
		ulong local8 = 0
		this._GetHideableEntitiesQuery = constant24

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local8

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant29
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VisibilitySystem_Client
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VisibilitySystem_Client
	System.Void OnUpdate()
		ulong local1 = 0
		ulong local2 = 0

		System.Boolean local3 = .HasSingleton()

		if (local3 != False)

		    T local4 = .GetSingleton()
		endif
        
		ulong local5 = 0

		Unity.Entities.Entity local6 = .GetSingletonEntity()

		.Clear()
		ulong local7 = 0
		ulong local8 = 0

		Unity.Entities.EntityManager local9 = base.EntityManager

		System.Boolean local10 = this.HasComponent<ProjectM.Vision>(local6) //(Entity entity)

		if (local10 == False)
            goto INSN_180ACFD3E
        endif
		ulong local11 = 0

		Unity.Entities.EntityManager local12 = base.EntityManager

		ProjectM.Vision local13 = .GetComponentData<ProjectM.Vision>(local11) //(Entity entity)
		ulong local14 = 0

		[instruction error - managed method being called is null]
		ulong local16 = 0

		System.Boolean local17 = ProjectM.ModifiableBool.op_Implicit()

		INSN_180ACFD3E:
		ulong local18 = 0

		base.CompleteDependency()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> local19 = this._CachedTeamsChecked
		ulong local20 = 0

		ProjectM.TeamChecker local21 = ProjectM.TeamChecker.Create()
		System.Int64 local22 = 2
		System.Int32 local23 = local21._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.VisibilitySystem_Client
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VisibilitySystem_Client
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalControlled_1 = constant12
		return
		throw new System.NullReferenceException()



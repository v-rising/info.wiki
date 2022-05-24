Type: SetupNetworkIdSystem_PreSerialize


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_PreSerialize
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Network.SetupNetworkIdSystem existingSystem2 = world2.GetExistingSystem<ProjectM.Network.SetupNetworkIdSystem>()
		this._SetupNetworkIdSystem = existingSystem2
		Unity.Entities.EntityQueryDesc[] local7 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local8[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.NetworkId>()
		local8[1] = componentType2
		System.Int32 2 = 2

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(2, local8) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_1848DC137
            endif
		endif
        
		local7[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._SetupNetworkIdQuery = constant34
		return
		throw new System.NullReferenceException()

		INSN_1848DC137:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_PreSerialize
	System.Void OnUpdate()
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem
		ulong local2 = 0

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		.Complete()
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem2 = this._NetworkIdSystem

		_NetworkIdSystem2.ResetDependency()

		base.CompleteDependency()
		ProjectM.Network.SetupNetworkIdSystem _SetupNetworkIdSystem = this._SetupNetworkIdSystem

		System.Int32 length = .Length

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.NetworkId> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Network.NetworkId>()
		ProjectM.Network.SetupNetworkIdSystem _SetupNetworkIdSystem2 = this._SetupNetworkIdSystem
		Unity.Collections.NativeList`1<System.Byte> idGenerations = _SetupNetworkIdSystem2.IdGenerations
		Unity.Collections.NativeQueue`1<System.Int32> freeIds = _SetupNetworkIdSystem2.FreeIds
		Unity.Entities.EntityQuery _SetupNetworkIdQuery = this._SetupNetworkIdQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.Network.SetupNetworkIds>()
		ProjectM.Network.SetupNetworkIdSystem _SetupNetworkIdSystem3 = this._SetupNetworkIdSystem

		System.Int32 length2 = .Length

		if (length != length2)
		    ProjectM.Network.SetupNetworkIdSystem _SetupNetworkIdSystem4 = this._SetupNetworkIdSystem

		    _SetupNetworkIdSystem4.GrowUserEntityNetworkState(length) //(Int32 oldCount)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_PreSerialize
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_PreSerialize
	System.Void OnCreateForCompiler()

		base..ctor()
		return



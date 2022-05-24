Type: ServerWorldAccess


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewBinderSystem/ServerWorldAccess
	System.Void .ctor(Unity.Entities.World serverWorld)

		base..ctor()
		this.World = serverWorld
		Unity.Entities.World world = this.World

		Unity.Entities.EntityManager entityManager = world.EntityManager
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		local7[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		Unity.Entities.World world2 = this.World
		this.AllServerEntitiesDisabled = constant20

		Unity.Entities.EntityManager entityManager2 = world2.EntityManager
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<Unity.Entities.Disabled>()
		local14[0] = componentType2

		Unity.Entities.EntityQuery entityQuery2 = .CreateEntityQuery()
		Unity.Entities.World world3 = this.World
		this.AllServerEntitiesEnabled = constant29

		Unity.Entities.EntityManager entityManager3 = world3.EntityManager
		Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local21[0] = componentType3

		Unity.Entities.EntityQuery entityQuery3 = .CreateEntityQuery()
		Unity.Entities.World world4 = this.World
		this.AllServerUsers = constant38

		ProjectM.ServerInitializationSystemGroup existingSystem = world4.GetExistingSystem<ProjectM.ServerInitializationSystemGroup>()
		this.ServerInitializationSystemGroup = existingSystem
		Unity.Entities.World world5 = this.World

		ProjectM.ServerSimulationSystemGroup existingSystem2 = world5.GetExistingSystem<ProjectM.ServerSimulationSystemGroup>()
		this.ServerSimulationSystemGroup = existingSystem2
		Unity.Entities.World world6 = this.World

		ProjectM.ServerBootstrapSystem existingSystem3 = world6.GetExistingSystem<ProjectM.ServerBootstrapSystem>()
		this.ServerBootstrapSystem = existingSystem3
		Unity.Entities.World world7 = this.World

		ProjectM.Network.SetupNetworkIdSystem existingSystem4 = world7.GetExistingSystem<ProjectM.Network.SetupNetworkIdSystem>()
		this.NetworkedServerSystem = existingSystem4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewBinderSystem/ServerWorldAccess
	System.Void Dispose()
		Unity.Entities.World world = this.World

		System.Boolean isCreated = world.IsCreated

		if (isCreated != False)

		    .Dispose()

		    .Dispose()

		    .Dispose()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



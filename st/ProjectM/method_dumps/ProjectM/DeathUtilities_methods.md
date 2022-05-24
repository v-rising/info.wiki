Type: DeathUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.DeathUtilities
	static System.Void Kill(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity killed, ProjectM.Dead dead, ProjectM.DeathEvent deathEvent)
		Unity.Entities.Entity killer = dead.Killer

		System.Boolean boolean = .AddComponentData<ProjectM.Dead>()
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DeathEvent>()
		local7[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local7) //(ComponentType[] types)

		.SetComponentData<ProjectM.DeathEvent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathUtilities
	System.Void .ctor()

		base..ctor()
		return



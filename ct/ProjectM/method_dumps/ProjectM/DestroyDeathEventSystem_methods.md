Type: DestroyDeathEventSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDeathEventSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DeathEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._DeathEventQuery = constant12

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDeathEventSystem
	System.Void OnUpdate()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _DeathEventQuery = this._DeathEventQuery

		.DestroyEntity(_DeathEventQuery) //(EntityQuery entityQuery)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDeathEventSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDeathEventSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



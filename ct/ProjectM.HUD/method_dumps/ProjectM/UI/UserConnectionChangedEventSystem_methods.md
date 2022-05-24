Type: UserConnectionChangedEventSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UserConnectionChangedEventSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UserConnectionChangedEvent>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._NewQuery = constant15
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UserConnectionChangedEvent>()
		local5[0] = componentType3

		[instruction error - managed method being called is null]
		this._OldQuery = constant22
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UserConnectionChangedEventSystem
	System.Void OnUpdate()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _OldQuery = this._OldQuery

		.DestroyEntity(_OldQuery) //(EntityQuery entityQuery)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.EntityQuery _NewQuery = this._NewQuery

		.RemoveComponent<Unity.Entities.Disabled>(_NewQuery) //(EntityQuery entityQuery)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UserConnectionChangedEventSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UserConnectionChangedEventSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



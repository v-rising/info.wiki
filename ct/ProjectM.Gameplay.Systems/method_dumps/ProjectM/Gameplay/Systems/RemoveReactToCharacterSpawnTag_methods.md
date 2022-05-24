Type: RemoveReactToCharacterSpawnTag


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RemoveReactToCharacterSpawnTag
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CharacterRespawnedEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant12

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RemoveReactToCharacterSpawnTag
	System.Void OnUpdate()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _Query = this._Query

		.DestroyEntity(_Query) //(EntityQuery entityQuery)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RemoveReactToCharacterSpawnTag
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RemoveReactToCharacterSpawnTag
	System.Void OnCreateForCompiler()

		base..ctor()
		return



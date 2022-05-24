Type: CheckBadDestroyTagsSystem_OnPersistenceLoad


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyTagsSystem_OnPersistenceLoad
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceV2/LoadedTag>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._RequiredQuery = constant15
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local5[0] = componentType3

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _RequiredQuery = this._RequiredQuery
		this._DestroyTagQuery = constant22

		base.RequireForUpdate(_RequiredQuery) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyTagsSystem_OnPersistenceLoad
	System.Void OnUpdate()

		Unity.Entities.World world = base.World

		ProjectM.Gameplay.CheckBadDestroyTagsSystem_AddTag existingSystem = world.GetExistingSystem<ProjectM.Gameplay.CheckBadDestroyTagsSystem_AddTag>()
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		existingSystem.UpdateDestroyedEntities()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyTagsSystem_OnPersistenceLoad
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyTagsSystem_OnPersistenceLoad
	System.Void OnCreateForCompiler()

		base..ctor()
		return



Type: StripPersistenceEntitiesAndComponentsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripPersistenceEntitiesAndComponentsSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.LoadToTargetWorld>()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceV2/StoreSubSceneEntity>()
		local2[0] = componentType
		System.Int32 3 = 3

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(3, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_1836B7CE9
            endif
		endif
        
		local1[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._PersistentSubSceneObjects2 = constant24
		return
		throw new System.NullReferenceException()

		INSN_1836B7CE9:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripPersistenceEntitiesAndComponentsSystem
	System.Void OnUpdate()

		ProjectM.LoadToTargetWorld singleton = .GetSingleton<ProjectM.LoadToTargetWorld>()

		if (singleton != 0)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.EntityQuery _PersistentSubSceneObjects2 = this._PersistentSubSceneObjects2

		    .DestroyEntity(_PersistentSubSceneObjects2) //(EntityQuery entityQuery)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripPersistenceEntitiesAndComponentsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripPersistenceEntitiesAndComponentsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.LoadToTargetWorld>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LoadToTargetWorld_5 = constant12
		return
		throw new System.NullReferenceException()



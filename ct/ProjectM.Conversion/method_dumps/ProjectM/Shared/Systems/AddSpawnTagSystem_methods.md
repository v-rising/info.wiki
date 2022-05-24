Type: AddSpawnTagSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.AddSpawnTagSystem
	System.Void OnCreate()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShouldHaveSpawnTag>()
		local2[0] = componentType
		System.Int32 27 = 27

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(27, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_1836A8CCA
            endif
		endif
        
		local1[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._ShouldHaveSpawnTagQuery = constant24
		Unity.Entities.EntityQueryDesc[] local7 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local8[0] = componentType2
		System.Int32 27 = 27

		Unity.Entities.EntityQueryDesc entityQueryDesc2 = SystemUtilities.CreateEntityQueryDesc(27, local8) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc2 == 0)
            goto INSN_1836A8C63
        endif

		if (entityQueryDesc2 == 0)
            goto INSN_1836A8CFA
        endif

		INSN_1836A8C63:
		local7[0] = entityQueryDesc2

		[instruction error - managed method being called is null]
		this._SpawnTagQuery = constant39

		base.RequireSingletonForUpdate<ProjectM.LoadToTargetWorld>()
		return
		throw new System.NullReferenceException()

		INSN_1836A8CCA:

		INSN_1836A8CFA:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.AddSpawnTagSystem
	System.Void OnUpdate()

		ProjectM.LoadToTargetWorld singleton = .GetSingleton<ProjectM.LoadToTargetWorld>()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _ShouldHaveSpawnTagQuery = this._ShouldHaveSpawnTagQuery

		if (singleton == 8)

		    .RemoveComponent<Unity.Entities.SpawnTag>(_ShouldHaveSpawnTagQuery) //(EntityQuery entityQuery)
		else

		    .AddComponent<Unity.Entities.SpawnTag>(_ShouldHaveSpawnTagQuery) //(EntityQuery entityQuery)
		endif
        

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.EntityQuery _ShouldHaveSpawnTagQuery2 = this._ShouldHaveSpawnTagQuery

		.RemoveComponent<ProjectM.ShouldHaveSpawnTag>(_ShouldHaveSpawnTagQuery2) //(EntityQuery entityQuery)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.AddSpawnTagSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.AddSpawnTagSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.LoadToTargetWorld>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LoadToTargetWorld_0 = constant12
		return
		throw new System.NullReferenceException()



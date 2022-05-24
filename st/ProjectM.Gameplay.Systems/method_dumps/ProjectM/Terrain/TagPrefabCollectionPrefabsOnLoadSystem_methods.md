Type: TagPrefabCollectionPrefabsOnLoadSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TagPrefabCollectionPrefabsOnLoadSystem
	System.Void OnCreate()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabCollectionTag>()
		local2[0] = componentType
		System.Int32 3 = 3

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(3, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_180B84E90
            endif
		endif
        
		local1[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._PrefabCollectionQuery = constant23
		Unity.Entities.EntityQueryDesc[] local7 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local8[0] = componentType2
		System.Int32 3 = 3

		Unity.Entities.EntityQueryDesc entityQueryDesc2 = SystemUtilities.CreateEntityQueryDesc(3, local8) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc2 == 0)
            goto INSN_180B84E37
        endif

		if (entityQueryDesc2 == 0)
            goto INSN_180B84EC0
        endif

		INSN_180B84E37:
		local7[0] = entityQueryDesc2

		[instruction error - managed method being called is null]
		this._PrefabGuidQuery = constant39
		return
		throw new System.NullReferenceException()

		INSN_180B84E90:

		INSN_180B84EC0:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TagPrefabCollectionPrefabsOnLoadSystem
	System.Void OnUpdate()

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.EntityQuery _PrefabGuidQuery = this._PrefabGuidQuery

		    .AddComponent<ProjectM.PrefabCollectionPrefabTag>(_PrefabGuidQuery) //(EntityQuery entityQuery)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TagPrefabCollectionPrefabsOnLoadSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TagPrefabCollectionPrefabsOnLoadSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



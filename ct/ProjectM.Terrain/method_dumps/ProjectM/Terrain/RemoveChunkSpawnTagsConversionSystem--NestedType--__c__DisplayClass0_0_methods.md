Type: <>c__DisplayClass0_0


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.RemoveChunkSpawnTagsConversionSystem/<>c__DisplayClass0_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.RemoveChunkSpawnTagsConversionSystem/<>c__DisplayClass0_0
	System.Void <OnUpdate>b__0(ProjectM.PrefabGuidComponent prefabGuidComponent)
		System.Collections.Generic.HashSet`1<System.String> names = this.names

		System.String name = prefabGuidComponent.name

		System.Boolean boolean = names.Add(name) //(T item)
		ProjectM.Terrain.RemoveChunkSpawnTagsConversionSystem <>4__this = this.<>4__this

		Unity.Entities.Entity primaryEntity = <>4__this.GetPrimaryEntity(prefabGuidComponent) //(Component component)
		ProjectM.Terrain.RemoveChunkSpawnTagsConversionSystem <>4__this2 = this.<>4__this

		Unity.Entities.EntityManager dstEntityManager = <>4__this2.DstEntityManager

		System.Boolean boolean2 = .RemoveComponent<ProjectM.ShouldHaveSpawnTag>(primaryEntity) //(Entity entity)
		return
		throw new System.NullReferenceException()



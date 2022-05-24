Type: WorldZoneCollectionQueries


	Generated Pseudocode:

	Declaring Type: ProjectM.WorldZoneCollectionQueries
	static ProjectM.WorldZoneCollectionQueries Create(Unity.Entities.EntityManager entityManager)
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunkMetadata>()
		local1[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldZoneId>()
		local6[0] = componentType2

		Unity.Entities.EntityQuery entityQuery2 = .CreateEntityQuery()
		entityManager.m_EntityDataAccess = local5
		entityManager. = constant22
		return entityManager
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldZoneCollectionQueries
	System.Void Dispose()

		this.Dispose()

		.Dispose()
		return



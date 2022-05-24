Type: SceneSystemExtensions


	Generated Pseudocode:

	Declaring Type: ProjectM.SceneSystemExtensions
	static System.Boolean IsSceneMetadataLoaded(Unity.Scenes.SceneSystem sceneSystem, Unity.Entities.Entity metadataEntity)
		ulong local2 = 0

		Unity.Entities.EntityManager entityManager = sceneSystem.EntityManager

		System.Boolean boolean = .HasComponent<Unity.Entities.SceneReference>(metadataEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = sceneSystem.EntityManager

		    System.Boolean boolean2 = .HasComponent<Unity.Scenes.ResolvedSectionEntity>(metadataEntity) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = sceneSystem.EntityManager

		        Unity.Entities.DynamicBuffer`1<Unity.Scenes.ResolvedSectionEntity> buffer = .GetBuffer<Unity.Scenes.ResolvedSectionEntity>()

		        System.Int32 length = .Length
		        System.Boolean local14 = length > 0
		        return local14
		    endif
            
		    ulong local15 = 0
		    return local15
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneSystemExtensions
	static System.Boolean IsSceneMetadataLoaded(Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.SceneReference> getSceneReference, Unity.Entities.BufferFromEntity`1<Unity.Scenes.ResolvedSectionEntity> getResolvedSections, Unity.Entities.Entity metadataEntity)
		ulong local3 = 0

		System.Boolean boolean = getSceneReference.HasComponent(metadataEntity) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = getResolvedSections.HasComponent(metadataEntity) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        System.Int32 length = .Length
		        System.Boolean local9 = length > 0
		        return local9
		    endif
            
		    ulong local10 = 0
		    return local10



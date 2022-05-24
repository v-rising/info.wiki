Type: StaticTransformIndexLookup


	Generated Pseudocode:

	Declaring Type: ProjectM.StaticTransformIndexLookup
	static ProjectM.StaticTransformIndexLookup Create(Unity.Entities.ComponentSystemBase system, ProjectM.Terrain.TerrainChunkLookup terrainChunks)

		Unity.Entities.BufferFromEntity`1<ProjectM.StaticTransformElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.StaticTransformElement>()
		  = bufferFromEntity.
		system. = constant8
		system.m_StatePtr = constant10
		system. = 
		return system
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticTransformIndexLookup
	System.Boolean TryFindTransform(ProjectM.StaticTransformIndex transformIndex, ProjectM.StaticTransformElement& staticTransform)

		System.Boolean boolean = this.TryGetChunk()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        System.Int32 length = .Length

		        if (constant21 < length)

		            T item2 = .Item
		              = .
		              = .
		              = .
		            staticTransform.TRS = constant27
		            staticTransform. = constant17
		            staticTransform. = 
		            staticTransform. = 
		        else
		            ulong local11 = 0
		            staticTransform.TRS = local11
		            staticTransform. = local11
		            staticTransform. = local11
		            staticTransform. = local11
		            staticTransform. = local11
		            staticTransform. = local11
		            staticTransform. = local11
		            staticTransform. = local11
		        endif
                
		        return local11



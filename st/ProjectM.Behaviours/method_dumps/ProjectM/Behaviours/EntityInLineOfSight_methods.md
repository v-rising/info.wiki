Type: EntityInLineOfSight


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInLineOfSight
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    T item2 = .Item
		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight> getChunkLineOfSight = jobData.GetChunkLineOfSight
		      = jobData.
		    ProjectM.Terrain.TerrainChunkLookup terrainChunks = jobData.TerrainChunks
		      = .

		    System.Boolean boolean2 = ProjectM.LineOfSightUtility.AiLineOfSight()
		else
		    ulong local12 = 0
		endif
        
		return local12



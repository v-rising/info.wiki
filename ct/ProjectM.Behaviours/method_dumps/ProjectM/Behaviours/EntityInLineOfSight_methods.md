Type: EntityInLineOfSight


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInLineOfSight
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		if (constant1 == 0)
		endif
        

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)
            goto INSN_18283A60D
        endif

		T item = .Item
		  = .

		T item2 = .Item
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight> getChunkLineOfSight = jobData.GetChunkLineOfSight
		  = jobData.
		ProjectM.Terrain.TerrainChunkLookup terrainChunks = jobData.TerrainChunks
		  = .

		System.Boolean boolean2 = ProjectM.LineOfSightUtility.AiLineOfSight()

		INSN_18283A60D:
		ulong local12 = 0
		return local12



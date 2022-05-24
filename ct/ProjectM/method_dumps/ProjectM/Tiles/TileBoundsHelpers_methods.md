Type: TileBoundsHelpers


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBoundsHelpers
	static ProjectM.BoundsMinMax GetMergedBounds(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)
		ulong local2 = 0

		System.Boolean boolean = ProjectM.Tiles.TileBoundsHelpers.TryGetCombinedNestedBounds()
		entityManager.m_EntityDataAccess = local2
		return entityManager



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBoundsHelpers
	static ProjectM.BoundsMinMax GetMergedBounds(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeArray`1<Unity.Entities.Entity> entities)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		if ( > 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean = ProjectM.Tiles.TileBoundsHelpers.TryGetCombinedNestedBounds()

		    if (boolean != False)

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean == False)

		            ProjectM.BoundsMinMax boundsMinMax = ProjectM.BoundsMinMax.Combine()
		        else
		        endif
                
		         += 8

		        if (boolean == False)
		        endif
                
		        entityManager.m_EntityDataAccess = constant2
		        return entityManager



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBoundsHelpers
	static System.Boolean TryGetCombinedNestedBounds(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity parentEntity, ProjectM.BoundsMinMax& bounds)

		[instruction error - managed method being called is null]
		bounds.Min = constant10

		System.Boolean boolean = .HasComponent<ProjectM.TileBounds>(parentEntity) //(Entity entity)

		if (boolean != False)

		    ProjectM.TileBounds componentData = .GetComponentData<ProjectM.TileBounds>(parentEntity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (componentData == 0)
		        bounds.Min = constant14
		    endif
            
		endif
        

		System.Boolean boolean2 = .HasComponent<Unity.Entities.LinkedEntityGroup>(parentEntity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_182C2BBF5
        endif

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>(parentEntity) //(Entity entity)
		ulong local11 = 0

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_182C2BBED
        endif

		Unity.Entities.LinkedEntityGroup item = .Item

		[instruction error - managed method being called is null]

		if (item != 0)
            goto INSN_182C2BBCB
        endif

		System.Boolean boolean3 = ProjectM.Tiles.TileBoundsHelpers.TryGetCombinedNestedBounds()

		if (boolean3 == False)
            goto INSN_182C2BBCB
        endif

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean3 != False)
            goto INSN_182C2BBC7
        endif

		ProjectM.BoundsMinMax boundsMinMax = ProjectM.BoundsMinMax.Combine()

		INSN_182C2BBC7:
		bounds.Min = constant31

		INSN_182C2BBCB:
		local11 += 1

		System.Int32 length2 = item.Length

		INSN_182C2BBED:

		INSN_182C2BBF5:

		[instruction error - managed method being called is null]

		System.Boolean boolean4 = ProjectM.BoundsMinMax.op_Inequality()
		return boolean4



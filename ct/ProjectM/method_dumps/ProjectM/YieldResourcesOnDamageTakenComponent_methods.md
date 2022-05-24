Type: YieldResourcesOnDamageTakenComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesOnDamageTakenComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent<ProjectM.DropTableBuffer>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> dynamicBuffer = .AddBuffer<ProjectM.DropTableBuffer>()
		endif
        
		ProjectM.YieldResourcesOnDamageTakenComponent/YieldResourceOnDamageTakenArray_Editor yieldResources = this.YieldResources
		ulong local8 = 0

		System.Int32 length = yieldResources.Length

		if (local8 >= length)
            goto INSN_18272D5C1
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> buffer = .GetBuffer<ProjectM.DropTableBuffer>()
		ProjectM.YieldResourcesOnDamageTakenComponent/YieldResourceOnDamageTakenArray_Editor yieldResources2 = this.YieldResources

		ProjectM.YieldResourcesOnDamageTaken_Editor item = yieldResources2.Item

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		if (boolean2 == False)
            goto INSN_18272D575
        endif

		[instruction error - managed method being called is null]

		INSN_18272D575:
		ulong local18 = 0

		[instruction error - managed method being called is null]

		System.Int32 int32 = .Add()
		ProjectM.YieldResourcesOnDamageTakenComponent/YieldResourceOnDamageTakenArray_Editor yieldResources3 = this.YieldResources
		local8 += 1

		INSN_18272D5C1:

		Unity.Entities.DynamicBuffer`1<ProjectM.YieldResourcesOnDamageTaken> dynamicBuffer2 = .AddBuffer<ProjectM.YieldResourcesOnDamageTaken>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesOnDamageTakenComponent
	System.Void ProjectM.Shared.IChunkSummaryDataSource.FillTree(ProjectM.Shared.ChunkSummaryBuilder summary)
		ulong local3 = 0
		ProjectM.YieldResourcesOnDamageTakenComponent/YieldResourceOnDamageTakenArray_Editor yieldResources = this.YieldResources

		System.Collections.Generic.IEnumerator`1<ProjectM.YieldResourcesOnDamageTaken_Editor> enumerator = yieldResources.GetEnumerator()

		if (enumerator != 0)

		    if (local3 < local7)
		        local3 += local3

		        if (local3 == local7)
                    goto INSN_18272D769
                endif
		        local3 += 1
		    endif
            
		      = enumerator.

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean == False)
                goto INSN_18272D783
            endif
		    ulong local12 = 0

		    [instruction error - managed method being called is null]

		    INSN_18272D769:
		    local12 += local12
		    boolean += constant15

		    INSN_18272D783:
		    ulong local13 = 0

		    System.Int64 workingSet = System.Environment.WorkingSet

		    ProjectM.DropTableDataAsset dropTableDataAsset = summary.AdjustForRemapping<ProjectM.DropTableDataAsset>()
		    System.Int64 local16 = 1

		    summary.ProcessChild(dropTableDataAsset, local16, 1) //(Object obj, Int32 quantity, Single resourceMultiplier)
		endwhile
        
		goto INSN_18272D81B
        

		if (enumerator == 0)
            goto INSN_18272D7F8
        endif

		INSN_18272D7F8:

		if (local17 != 0)
            goto INSN_18272D821
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18272D81B:
		throw new System.NullReferenceException()

		INSN_18272D821:



	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesOnDamageTakenComponent
	System.Void .ctor()

		base..ctor()
		return



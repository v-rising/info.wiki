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
            goto INSN_184A75311
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> buffer = .GetBuffer<ProjectM.DropTableBuffer>()
		ProjectM.YieldResourcesOnDamageTakenComponent/YieldResourceOnDamageTakenArray_Editor yieldResources2 = this.YieldResources

		ProjectM.YieldResourcesOnDamageTaken_Editor item = yieldResources2.Item

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		if (boolean2 == False)
            goto INSN_184A752C5
        endif

		[instruction error - managed method being called is null]

		INSN_184A752C5:
		ulong local18 = 0

		[instruction error - managed method being called is null]

		System.Int32 int32 = .Add()
		ProjectM.YieldResourcesOnDamageTakenComponent/YieldResourceOnDamageTakenArray_Editor yieldResources3 = this.YieldResources
		local8 += 1

		INSN_184A75311:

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
                    goto INSN_184A754B9
                endif
		        local3 += 1
		    endif
            
		      = enumerator.

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean == False)
                goto INSN_184A754D3
            endif
		    ulong local12 = 0

		    [instruction error - managed method being called is null]

		    INSN_184A754B9:
		    local12 += local12
		    boolean += constant15

		    INSN_184A754D3:
		    ulong local13 = 0

		    System.Int64 workingSet = System.Environment.WorkingSet

		    ProjectM.DropTableDataAsset dropTableDataAsset = summary.AdjustForRemapping<ProjectM.DropTableDataAsset>()
		    System.Int64 local16 = 1

		    summary.ProcessChild(dropTableDataAsset, local16, 1) //(Object obj, Int32 quantity, Single resourceMultiplier)
		endwhile
        
		goto INSN_184A7556B
        

		if (enumerator == 0)
            goto INSN_184A75548
        endif

		INSN_184A75548:

		if (local17 != 0)
            goto INSN_184A75571
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184A7556B:
		throw new System.NullReferenceException()

		INSN_184A75571:



	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesOnDamageTakenComponent
	System.Void .ctor()

		base..ctor()
		return



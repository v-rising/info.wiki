Type: YieldResourcesOnPickupComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesOnPickupComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent<ProjectM.DropTableBuffer>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> dynamicBuffer = .AddBuffer<ProjectM.DropTableBuffer>()
		endif
        

		System.Boolean boolean2 = .AddComponent<ProjectM.YieldResourcesOnPickup>(entity) //(Entity entity)
		ProjectM.YieldResourcesOnPickupComponent/YieldResourceOnDamageTakenArray_Editor yieldResources = this.YieldResources
		ulong local9 = 0

		System.Int32 length = yieldResources.Length

		if (local9 >= length)
            goto INSN_18272DAC2
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> buffer = .GetBuffer<ProjectM.DropTableBuffer>()
		ProjectM.YieldResourcesOnPickupComponent/YieldResourceOnDamageTakenArray_Editor yieldResources2 = this.YieldResources

		ProjectM.YieldResourcesOnPickup_Editor item = yieldResources2.Item

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		if (boolean3 == False)
            goto INSN_18272DA76
        endif

		[instruction error - managed method being called is null]

		INSN_18272DA76:
		ulong local19 = 0

		[instruction error - managed method being called is null]

		System.Int32 int32 = .Add()
		ProjectM.YieldResourcesOnPickupComponent/YieldResourceOnDamageTakenArray_Editor yieldResources3 = this.YieldResources
		local9 += 1

		INSN_18272DAC2:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesOnPickupComponent
	System.Void FillTree(ProjectM.Shared.ChunkSummaryBuilder summary)
		ProjectM.YieldResourcesOnPickupComponent/YieldResourceOnDamageTakenArray_Editor yieldResources = this.YieldResources
		ulong local3 = 0

		System.Int32 count = yieldResources.Count

		if (local3 < count)
		    ProjectM.YieldResourcesOnPickupComponent/YieldResourceOnDamageTakenArray_Editor yieldResources2 = this.YieldResources

		    ProjectM.YieldResourcesOnPickup_Editor item = yieldResources2.Item

		    [instruction error - managed method being called is null]
		    ProjectM.DropTableDataAsset local8 = item.DropTableAsset

		    ProjectM.DropTableDataAsset dropTableDataAsset = summary.AdjustForRemapping<ProjectM.DropTableDataAsset>()

		    summary.ProcessChild(dropTableDataAsset, 1, 1) //(Object obj, Int32 quantity, Single resourceMultiplier)
		    ProjectM.YieldResourcesOnPickupComponent/YieldResourceOnDamageTakenArray_Editor yieldResources3 = this.YieldResources
		    local3 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesOnPickupComponent
	System.Void .ctor()

		base..ctor()
		return



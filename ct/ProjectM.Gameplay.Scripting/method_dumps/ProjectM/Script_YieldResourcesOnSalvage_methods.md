Type: Script_YieldResourcesOnSalvage


	Generated Pseudocode:

	Declaring Type: ProjectM.Script_YieldResourcesOnSalvage
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Int32 salvageHits = this.SalvageHits
		ulong local6 = 0
		ProjectM.ImpactEffectsMappingAsset impactMapping = this.ImpactMapping

		ProjectM.PrefabGUID prefabGUID = impactMapping.PrefabGUID

		System.Boolean boolean = impactMapping.AddComponentData<ProjectM.YieldResourcesOnSalvage>()

		System.Boolean boolean2 = impactMapping.HasComponent<ProjectM.DropTableBuffer>(entity) //(Entity entity)

		if (boolean2 == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> dynamicBuffer = impactMapping.AddBuffer<ProjectM.DropTableBuffer>(entity) //(Entity entity)
		endif
        
		ProjectM.Script_YieldResourcesOnSalvage/YieldResourceOnSalvageArray_Editor yieldResources = this.YieldResources

		System.Int32 length = yieldResources.Length

		if (local6 >= length)
            goto INSN_182517548
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> buffer = yieldResources.GetBuffer<ProjectM.DropTableBuffer>()
		ProjectM.Script_YieldResourcesOnSalvage/YieldResourceOnSalvageArray_Editor yieldResources2 = this.YieldResources

		ProjectM.Script_YieldResourcesOnSalvage_Editor item = yieldResources2.Item

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		if (boolean3 == False)
            goto INSN_182517503
        endif
		ulong local21 = 0

		[instruction error - managed method being called is null]

		INSN_182517503:
		ulong local22 = 0

		[instruction error - managed method being called is null]

		System.Int32 int32 = local22.Add(local21) //(T elem)
		ProjectM.Script_YieldResourcesOnSalvage/YieldResourceOnSalvageArray_Editor yieldResources3 = this.YieldResources
		local6 += 1

		INSN_182517548:

		Unity.Entities.DynamicBuffer`1<ProjectM.Script_YieldResourcesOnSalvageElement> dynamicBuffer2 = local22.AddBuffer<ProjectM.Script_YieldResourcesOnSalvageElement>(local21) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_YieldResourcesOnSalvage
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		if (constant1 == 0)
		endif
        

		syncedCollection.Include<ProjectM.YieldResourcesOnSalvage>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_YieldResourcesOnSalvage
	System.Void ProjectM.Shared.IChunkSummaryDataSource.FillTree(ProjectM.Shared.ChunkSummaryBuilder summary)
		ProjectM.Script_YieldResourcesOnSalvage/YieldResourceOnSalvageArray_Editor yieldResources = this.YieldResources
		ulong local3 = 0

		System.Int32 count = yieldResources.Count

		if (local3 < count)
		    ProjectM.Script_YieldResourcesOnSalvage/YieldResourceOnSalvageArray_Editor yieldResources2 = this.YieldResources

		    ProjectM.Script_YieldResourcesOnSalvage_Editor item = yieldResources2.Item

		    [instruction error - managed method being called is null]
		    ProjectM.DropTableDataAsset local8 = item.DropTableAsset

		    ProjectM.DropTableDataAsset dropTableDataAsset = summary.AdjustForRemapping<ProjectM.DropTableDataAsset>()

		    summary.ProcessChild(dropTableDataAsset, 1, 1) //(Object obj, Int32 quantity, Single resourceMultiplier)
		    ProjectM.Script_YieldResourcesOnSalvage/YieldResourceOnSalvageArray_Editor yieldResources3 = this.YieldResources
		    local3 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_YieldResourcesOnSalvage
	System.Void .ctor()

		base..ctor()
		return



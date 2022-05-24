Type: YieldResourcesOnRepairComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesOnRepairComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.YieldResourcesOnRepair> dynamicBuffer = .AddBuffer<ProjectM.YieldResourcesOnRepair>()
		ulong local5 = 0
		ProjectM.YieldResourcesOnRepairComponent/YieldResourceOnDamageTakenArray resources = this.Resources

		System.Int32 length = resources.Length

		if (local5 < length)
		    ProjectM.YieldResourcesOnRepairComponent/YieldResourceOnDamageTakenArray resources2 = this.Resources

		    ProjectM.YieldResourcesOnRepair item = resources2.Item

		    System.Int32 int32 = .Add(item) //(T elem)
		    ProjectM.YieldResourcesOnRepairComponent/YieldResourceOnDamageTakenArray resources3 = this.Resources
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesOnRepairComponent
	System.Void .ctor()

		base..ctor()
		return



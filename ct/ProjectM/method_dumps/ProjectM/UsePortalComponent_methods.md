Type: UsePortalComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.UsePortalComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		[instruction error - managed method being called is null]
		ProjectM.PrefabGuidComponent customTravelBuff = this.CustomTravelBuff
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(customTravelBuff, local7) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.PrefabGuidComponent customTravelBuff2 = this.CustomTravelBuff

		    System.Int32 guidHash = customTravelBuff2.GuidHash
		endif
        

		System.Boolean boolean2 = .AddComponentData<ProjectM.UsePortal>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UsePortalComponent
	System.Void .ctor()

		base..ctor()
		return



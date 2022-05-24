Type: AbilityGroupSlotComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityGroupSlotComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.AbilityGroupSlot>(entity, local4) //(Entity entity, T componentData)
		ulong local6 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.AbilityGroupSlot/DirtyTag>(entity, local6) //(Entity entity, T componentData)
		ulong local8 = 0

		System.Boolean boolean3 = .AddComponentData<ProjectM.Attach>(entity, local8) //(Entity entity, T componentData)
		ProjectM.WorldType[] local10 = new ProjectM.WorldType[1]
		local10[0] = 2

		ProjectM.ConversionUtilities.StripComponentFromWorldsExcept<ProjectM.Attach>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityGroupSlotComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.AbilityGroupSlot>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityGroupSlotComponent
	System.Void .ctor()

		base..ctor()
		return



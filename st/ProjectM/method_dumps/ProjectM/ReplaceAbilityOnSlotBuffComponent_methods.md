Type: ReplaceAbilityOnSlotBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.ReplaceAbilityOnSlotBuff> dynamicBuffer = .AddBuffer<ProjectM.ReplaceAbilityOnSlotBuff>(entity) //(Entity entity)
		ProjectM.ReplaceAbilityOnSlotBuff_Editor[] replaceEntries = this.ReplaceEntries

		if (replaceEntries != 0)
		    ulong local7 = 0

		    while (local7 < replaceEntries.Length)
		        System.Int32 1 = 1
		        System.Int32 0 = 0

		        ProjectM.ReplaceAbilityOnSlotBuff replaceAbilityOnSlotBuff = local7.Convert()

		        Unity.Entities.DynamicBuffer`1<ProjectM.ReplaceAbilityOnSlotBuff> buffer = local7.GetBuffer<ProjectM.ReplaceAbilityOnSlotBuff>()

		        System.Int32 int32 = local7.Add()
		        ProjectM.ReplaceAbilityOnSlotBuff_Editor[] replaceEntries2 = this.ReplaceEntries
		        local7 += 1
		    endwhile
            

		    System.Boolean boolean = replaceEntries2.AddComponentData<ProjectM.ReplaceAbilityOnSlotData>()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotBuffComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		ProjectM.BuffComponent component = base.GetComponent<ProjectM.BuffComponent>()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local4) //(Object x, Object y)

		if (boolean != False)

		    syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotBuffComponent
	System.Void .ctor()

		base..ctor()
		return



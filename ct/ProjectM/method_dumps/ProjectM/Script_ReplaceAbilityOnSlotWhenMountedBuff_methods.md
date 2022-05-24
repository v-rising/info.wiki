Type: Script_ReplaceAbilityOnSlotWhenMountedBuff


	Generated Pseudocode:

	Declaring Type: ProjectM.Script_ReplaceAbilityOnSlotWhenMountedBuff
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffElement> dynamicBuffer = .AddBuffer<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffElement>()
		ProjectM.Script_ReplaceAbilityOnSlotWhenMountedBuff/ReplaceAbilityOnSlotWhenMountedBuffElement_Editor[] replacements = this.Replacements
		ulong local6 = 0
		System.Int32 length = replacements.Length

		if (local6 < length)
		    ProjectM.Script_ReplaceAbilityOnSlotWhenMountedBuff/ReplaceAbilityOnSlotWhenMountedBuffElement_Editor replaceAbilityOnSlotWhenMountedBuffElement_Editor = replacements[local6]
		    ProjectM.PrefabGuidComponent abilityGroupGuid = replaceAbilityOnSlotWhenMountedBuffElement_Editor.AbilityGroupGuid
		    System.Int32 abilitySlotIndex = replaceAbilityOnSlotWhenMountedBuffElement_Editor.AbilitySlotIndex

		    System.Int32 guidHash = abilityGroupGuid.GuidHash
		    System.Int32 priority = replaceAbilityOnSlotWhenMountedBuffElement_Editor.Priority

		    System.Int32 int32 = .Add()
		    local6 += 1
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffModificationElement> dynamicBuffer2 = .AddBuffer<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffModificationElement>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_ReplaceAbilityOnSlotWhenMountedBuff
	System.Void .ctor()

		base..ctor()
		return



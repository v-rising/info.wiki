Type: <>c__DisplayClass33_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityTab/<>c__DisplayClass33_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityTab/<>c__DisplayClass33_0
	System.Void <InitializeUI>b__0()
		ProjectM.UI.SelectAbilityTab <>4__this = this.<>4__this
		System.Int32 index = this.index
		<>4__this.SelectedActiveAbilityIndex = index
		ProjectM.UI.SelectAbilityTab <>4__this2 = this.<>4__this
		ulong local4 = 0
		<>4__this2.SelectedAbility = local4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityTab/<>c__DisplayClass33_0
	System.Void <InitializeUI>b__1(UnityEngine.EventSystems.PointerEventData evtData)
		ProjectM.UI.VBloodAbilityEntry entry = this.entry
		ProjectM.UI.AbilityBarEntry abilityEntry = entry.AbilityEntry
		ProjectM.PrefabGUID abilityId = abilityEntry.AbilityId
		ulong local6 = 0

		System.Boolean boolean = ProjectM.PrefabGUID.op_Inequality(abilityId, local6) //(PrefabGUID guid1, PrefabGUID guid2)

		if (boolean != False)
		    ProjectM.UI.VBloodAbilityEntry entry2 = this.entry
		    ProjectM.UI.AbilityBarEntry abilityEntry2 = entry2.AbilityEntry
		    UnityEngine.UI.Image abilityIconImage = abilityEntry2.AbilityIconImage
		    UnityEngine.Sprite m_Sprite = abilityIconImage.m_Sprite
		    ProjectM.PrefabGUID abilityId2 = abilityEntry2.AbilityId
		    ProjectM.UI.VBloodAbilityType abilityType = entry2.AbilityType

		    ProjectM.UI.StunDragData.SetData(m_Sprite, "SelectAbilityDrag", abilityId2) //(Sprite viewIcon, String type, Object data)
		endif
        
		return
		throw new System.NullReferenceException()



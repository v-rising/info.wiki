Type: <>c__DisplayClass15_1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectEmoteTab/<>c__DisplayClass15_1
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectEmoteTab/<>c__DisplayClass15_1
	System.Void <InitializeUI>b__2(UnityEngine.EventSystems.PointerEventData evtData)
		ProjectM.UI.VBloodEmoteEntry entry = this.entry

		if (entry.IsUnlocked != False)
		    ProjectM.UI.AbilityBarEntry abilityEntry = entry.AbilityEntry
		    UnityEngine.UI.Image abilityIconImage = abilityEntry.AbilityIconImage
		    UnityEngine.Sprite m_Sprite = abilityIconImage.m_Sprite
		    ProjectM.PrefabGUID abilityId = abilityEntry.AbilityId

		    ProjectM.UI.StunDragData.SetData(m_Sprite, "SelectPowerDrag", abilityId) //(Sprite viewIcon, String type, Object data)
		endif
        
		return
		throw new System.NullReferenceException()



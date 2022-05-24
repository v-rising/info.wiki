Type: <>c__DisplayClass16_2


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectShapeshiftTab/<>c__DisplayClass16_2
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectShapeshiftTab/<>c__DisplayClass16_2
	System.Void <InitializeUI>b__4(UnityEngine.EventSystems.PointerEventData evtData)
		ProjectM.UI.VBloodShapeshiftEntry entry = this.entry

		if (entry.IsUnlocked != False)
		    ProjectM.UI.AbilityBarEntry abilityEntry = entry.AbilityEntry
		    UnityEngine.UI.Image abilityIconImage = abilityEntry.AbilityIconImage
		    UnityEngine.Sprite m_Sprite = abilityIconImage.m_Sprite
		    ProjectM.PrefabGUID abilityId = abilityEntry.AbilityId

		    ProjectM.UI.StunDragData.SetData(m_Sprite, "SelectPowerDrag", abilityId) //(Sprite viewIcon, String type, Object data)
		endif
        
		return
		throw new System.NullReferenceException()



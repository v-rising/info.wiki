Type: <>c__DisplayClass16_1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectShapeshiftTab/<>c__DisplayClass16_1
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectShapeshiftTab/<>c__DisplayClass16_1
	System.Void <InitializeUI>b__2()
		ProjectM.UI.VBloodShapeshiftEntry entry = this.entry
		ProjectM.UI.AbilityBarEntry abilityEntry = entry.AbilityEntry
		ProjectM.UI.SelectShapeshiftTab <>4__this = this.<>4__this
		ProjectM.PrefabGUID abilityId = abilityEntry.AbilityId
		<>4__this.SelectedPower = abilityId
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectShapeshiftTab/<>c__DisplayClass16_1
	System.Void <InitializeUI>b__3(UnityEngine.EventSystems.PointerEventData evtData)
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



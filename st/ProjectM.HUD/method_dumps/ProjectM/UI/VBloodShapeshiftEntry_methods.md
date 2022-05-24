Type: VBloodShapeshiftEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VBloodShapeshiftEntry
	System.Void SetData(ProjectM.UI.VBloodShapeshiftEntry/Data& data, ProjectM.InputSystem inputSystem)
		ulong local3 = 0
		ProjectM.InputFlag keyBind = data.KeyBind

		inputSystem.GetKeyInputMap(keyBind, local3, local3, local5) //(InputFlag input, String& inputText, Sprite& inputIcon, Boolean primary)
		ProjectM.InputFlag modifier = data.Modifier

		inputSystem.GetKeyInputMap(modifier, local3, local3, local7) //(InputFlag input, String& inputText, Sprite& inputIcon, Boolean primary)
		ProjectM.UI.AbilityBarEntry abilityEntry = this.AbilityEntry
		UnityEngine.UI.Image emptyAblityIconImage = abilityEntry.EmptyAblityIconImage

		UnityEngine.GameObject gameObject = emptyAblityIconImage.gameObject
		ulong local13 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local13) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image selectedBackground = this.SelectedBackground
		System.Boolean isUnlocked = data.IsUnlocked
		this.IsUnlocked = isUnlocked

		UnityEngine.GameObject gameObject2 = selectedBackground.gameObject
		System.Boolean isSelected = data.IsSelected

		StunShared.UI.UIHelper.SetActive(gameObject2, isSelected) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image selectedBackground2 = this.SelectedBackground

		if (data.IsUnlocked != local3)

		    UnityEngine.Color white = UnityEngine.Color.white
		else
		    ulong local23 = 0

		    [instruction error - managed method being called is null]
		endif
        

		UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit(local23) //(Color c)
		System.Int32 local28 = color32.rgba

		StunShared.UI.UIHelper.SetColor()
		ProjectM.UI.AbilityBarEntry abilityEntry2 = this.AbilityEntry

		abilityEntry2.SetData()
		ProjectM.UI.AbilityBarEntry abilityEntry3 = this.AbilityEntry

		if ( != local3)
            goto INSN_1805D96D6
        endif
		UnityEngine.UI.Image abilityIconImage = abilityEntry3.AbilityIconImage

		UnityEngine.Color white2 = UnityEngine.Color.white

		INSN_1805D96D6:
		  = white2.

		T value = .Value

		abilityIconImage.set_color()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VBloodShapeshiftEntry
	System.Void .ctor()

		base..ctor()
		return



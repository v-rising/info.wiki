Type: VBloodEmoteEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VBloodEmoteEntry
	System.Void SetData(ProjectM.UI.VBloodEmoteEntry/Data& data, ProjectM.InputSystem inputSystem)
		ulong local3 = 0

		inputSystem.GetKeyInputMap()

		inputSystem.GetKeyInputMap()
		ProjectM.UI.AbilityBarEntry abilityEntry = this.AbilityEntry
		UnityEngine.UI.Image emptyAblityIconImage = abilityEntry.EmptyAblityIconImage

		UnityEngine.GameObject gameObject = emptyAblityIconImage.gameObject
		ulong local13 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local13) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image keybindImage = this.KeybindImage
		ulong local16 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(keybindImage, local16) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.UI.Image keybindImage2 = this.KeybindImage

		    keybindImage2.sprite = local16
		    UnityEngine.UI.Image keybindImage3 = this.KeybindImage

		    UnityEngine.GameObject gameObject2 = keybindImage3.gameObject

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		    StunShared.UI.UIHelper.SetActive(gameObject2, boolean2) //(GameObject gameObject, Boolean isActive)
		endif
        
		LocalizedText keybindText = this.KeybindText
		ulong local29 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(keybindText, local29) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_1805D6EEA
        endif

		[instruction error - managed method being called is null]
		LocalizedText keybindText2 = this.KeybindText

		if (boolean3 == False)
            goto INSN_1805D6E66
        endif

		INSN_1805D6E66:

		System.String string = System.String.Concat()

		keybindText2.ForceSet(string) //(String text)
		LocalizedText keybindText3 = this.KeybindText

		UnityEngine.GameObject gameObject3 = keybindText3.gameObject

		System.Boolean boolean4 = UnityEngine.Object.op_Equality()

		StunShared.UI.UIHelper.SetActive(gameObject3, boolean4) //(GameObject gameObject, Boolean isActive)

		INSN_1805D6EEA:
		UnityEngine.UI.Image keybindBackground = this.KeybindBackground

		UnityEngine.GameObject gameObject4 = keybindBackground.gameObject
		ulong local47 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(gameObject3, local47) //(Object x, Object y)

		if (boolean5 == False)
            goto INSN_1805D6F3D
        endif

		INSN_1805D6F3D:

		[instruction error - managed method being called is null]
		System.Boolean local50 = boolean5 == False

		StunShared.UI.UIHelper.SetActive(gameObject4, local50) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image selectedBackground = this.SelectedBackground
		System.Boolean isUnlocked = data.IsUnlocked
		this.IsUnlocked = isUnlocked

		UnityEngine.GameObject gameObject5 = selectedBackground.gameObject
		System.Boolean isSelected = data.IsSelected

		StunShared.UI.UIHelper.SetActive(gameObject5, isSelected) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image selectedBackground2 = this.SelectedBackground

		if (data.IsUnlocked == local3)
            goto INSN_1805D6FAC
        endif

		UnityEngine.Color white = UnityEngine.Color.white

		INSN_1805D6FAC:

		[instruction error - managed method being called is null]

		UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		System.Int32 local66 = color32.rgba

		StunShared.UI.UIHelper.SetColor()
		ProjectM.UI.AbilityBarEntry abilityEntry2 = this.AbilityEntry

		abilityEntry2.SetData()
		ProjectM.UI.AbilityBarEntry abilityEntry3 = this.AbilityEntry

		if ( != local3)
            goto INSN_1805D7043
        endif
		UnityEngine.UI.Image abilityIconImage = abilityEntry3.AbilityIconImage

		UnityEngine.Color white2 = UnityEngine.Color.white

		INSN_1805D7043:
		  = white2.

		T value = abilityEntry2.Value

		abilityIconImage.set_color()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VBloodEmoteEntry
	System.Void .ctor()

		base..ctor()
		return



Type: VBloodAbilityEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VBloodAbilityEntry
	System.Void SetData(ProjectM.UI.VBloodAbilityEntry/Data& data, System.Nullable`1<System.Single> currentMana, ProjectM.InputSystem inputSystem)
		ProjectM.UI.SimpleStunButton button = this.Button
		ulong local5 = 0
		System.Boolean interactable = data.Interactable

		button.interactable = interactable
		LocalizedText header = this.Header
		System.Boolean local9 = data.Interactable == local5
		this.IsDisabled = local9
		System.Boolean isUnlocked = data.IsUnlocked
		this.IsUnlocked = isUnlocked
		ProjectM.UI.VBloodAbilityType abilityType = data.AbilityType
		this.AbilityType = abilityType
		ulong local13 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(header, local13) //(Object x, Object y)

		if (boolean != False)
		    LocalizedText header2 = this.Header

		    header2.Set(local13) //(LocalizationKey localizationKey)
		endif
        
		ProjectM.UI.AbilityBarEntry abilityEntry = this.AbilityEntry

		abilityEntry.SetData()
		UnityEngine.UI.Image selectedBackground = this.SelectedBackground

		if (data.IsUnlocked == local5)
            goto INSN_1805D688B
        endif

		UnityEngine.Color white = UnityEngine.Color.white

		INSN_1805D688B:

		[instruction error - managed method being called is null]

		UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		System.Int32 local27 = color32.rgba

		StunShared.UI.UIHelper.SetColor()
		UnityEngine.UI.Image selectedBackground2 = this.SelectedBackground

		UnityEngine.GameObject gameObject = selectedBackground2.gameObject

		StunShared.UI.UIHelper.SetActive()
		UnityEngine.UI.Image highlightedBackground = this.HighlightedBackground

		UnityEngine.GameObject gameObject2 = highlightedBackground.gameObject
		System.Boolean isHighlighted = data.IsHighlighted

		StunShared.UI.UIHelper.SetActive(gameObject2, isHighlighted) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.AbilityBarEntry abilityEntry2 = this.AbilityEntry

		if ( != local5)
            goto INSN_1805D694D
        endif
		UnityEngine.UI.Image abilityIconImage = abilityEntry2.AbilityIconImage

		UnityEngine.Color white2 = UnityEngine.Color.white

		INSN_1805D694D:
		  = white2.

		T value = gameObject2.Value

		abilityIconImage.set_color()

		inputSystem.GetKeyInputMap()
		ProjectM.UI.AbilityBarEntry abilityEntry3 = this.AbilityEntry
		UnityEngine.UI.Image keybindImage = abilityEntry3.KeybindImage
		ulong local47 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(keybindImage, local47) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1805D6A86
        endif
		ProjectM.UI.AbilityBarEntry abilityEntry4 = this.AbilityEntry
		UnityEngine.UI.Image keybindImage2 = abilityEntry4.KeybindImage

		keybindImage2.sprite = local47
		ProjectM.UI.AbilityBarEntry abilityEntry5 = this.AbilityEntry
		UnityEngine.UI.Image keybindImage3 = abilityEntry5.KeybindImage

		UnityEngine.GameObject gameObject3 = keybindImage3.gameObject

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		StunShared.UI.UIHelper.SetActive(gameObject3, boolean3) //(GameObject gameObject, Boolean isActive)

		INSN_1805D6A86:
		ProjectM.UI.VBloodAbilityType abilityType2 = data.AbilityType

		if (abilityType2 != 1)
            goto INSN_1805D6AB2
        endif
		ProjectM.UI.AbilityBarEntry abilityEntry6 = this.AbilityEntry
		UnityEngine.UI.Image emptyAblityIconImage = abilityEntry6.EmptyAblityIconImage

		INSN_1805D6AB2:

		if (abilityEntry6 != 3)
            goto INSN_1805D6AE0
        endif
		ProjectM.UI.AbilityBarEntry abilityEntry7 = this.AbilityEntry
		UnityEngine.UI.Image emptyAblityIconImage2 = abilityEntry7.EmptyAblityIconImage
		UnityEngine.Sprite emptyBackgroundSprite_Ultimate = this.EmptyBackgroundSprite_Ultimate

		emptyAblityIconImage2.sprite = emptyBackgroundSprite_Ultimate

		INSN_1805D6AE0:
		ProjectM.UI.AbilityBarEntry abilityEntry8 = this.AbilityEntry
		TMPro.TextMeshProUGUI keybindText = abilityEntry8.KeybindText
		ulong local71 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(keybindText, local71) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_1805D6BCB
        endif
		ProjectM.UI.AbilityBarEntry abilityEntry9 = this.AbilityEntry
		TMPro.TextMeshProUGUI keybindText2 = abilityEntry9.KeybindText

		keybindText2.text = local71
		ProjectM.UI.AbilityBarEntry abilityEntry10 = this.AbilityEntry
		TMPro.TextMeshProUGUI keybindText3 = abilityEntry10.KeybindText

		UnityEngine.GameObject gameObject4 = keybindText3.gameObject
		ulong local80 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Equality(keybindText, local80) //(Object x, Object y)

		if (boolean5 != False)
            goto INSN_1805D6BAB
        endif

		INSN_1805D6BAB:

		[instruction error - managed method being called is null]
		System.Boolean local83 = boolean5 == False

		StunShared.UI.UIHelper.SetActive(gameObject4, local83) //(GameObject gameObject, Boolean isActive)

		INSN_1805D6BCB:
		UnityEngine.RectTransform keybindRect = this.KeybindRect
		ulong local87 = 0

		System.Boolean boolean6 = UnityEngine.Object.op_Inequality(this, local87) //(Object x, Object y)

		if (boolean6 == False)
            goto INSN_1805D6C0B
        endif

		INSN_1805D6C0B:

		[instruction error - managed method being called is null]
		System.Boolean local90 = boolean6 == False

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VBloodAbilityEntry
	System.Void .ctor()

		base..ctor()
		return



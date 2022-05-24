Type: InputContextEntry


	Generated Pseudocode:

	Declaring Type: InputContextEntry
	System.Void RefreshData(InputContextEntry/Data data)
		LocalizedText actionText = this.ActionText

		actionText.Set()

		if ( != 0)
		    LocalizedText actionText2 = this.ActionText

		    System.Single value = .Value

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		    actionText2.SetKeyValue()
		endif
        
		LocalizedText actionText3 = this.ActionText

		actionText3.SetColor()
		LocalizedText keybindText = this.KeybindText

		UnityEngine.GameObject gameObject = keybindText.gameObject

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)
            goto INSN_180CBB603
        endif
		ulong local23 = 0

		INSN_180CBB603:

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(local23) //(String value)
		System.Boolean local27 = isNullOrEmpty == False

		StunShared.UI.UIHelper.SetActive(gameObject, local27) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image keybindImage = this.KeybindImage

		UnityEngine.GameObject gameObject2 = keybindImage.gameObject

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		StunShared.UI.UIHelper.SetActive(gameObject2, boolean2) //(GameObject gameObject, Boolean isActive)
		LocalizedText keybindText2 = this.KeybindText

		keybindText2.ForceSet()
		UnityEngine.UI.Image keybindImage2 = this.KeybindImage

		StunShared.UI.UIHelper.SetSprite()

		UnityEngine.GameObject gameObject3 = base.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject3, True) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: InputContextEntry
	System.Void .ctor()

		base..ctor()
		return



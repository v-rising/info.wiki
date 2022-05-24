Type: RecipeRequirementEntry


	Generated Pseudocode:

	Declaring Type: RecipeRequirementEntry
	System.Void SetData(CostData requirementData)
		LocalizedText amountText = this.AmountText

		System.String string = .ToString()

		System.String string2 = System.String.Concat(string, "x") //(String str0, String str1)

		amountText.ForceSet(string2) //(String text)
		LocalizedText itemNameText = this.ItemNameText

		itemNameText.Set()
		UnityEngine.UI.Image itemIcon = this.ItemIcon

		itemIcon.set_sprite()
		LocalizedText amountText2 = this.AmountText

		if ( != 0)
		else
		endif
        

		UnityEngine.Color color = UnityEngine.Color32.op_Implicit()

		amountText2.SetColor()
		LocalizedText itemNameText2 = this.ItemNameText

		if ( == 0)
            goto INSN_180F9155D
        endif

		INSN_180F9155D:

		UnityEngine.Color color2 = UnityEngine.Color32.op_Implicit()

		itemNameText2.SetColor()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RecipeRequirementEntry
	System.Void .ctor()

		UnityEngine.Color white = UnityEngine.Color.white

		UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		this.RequirementMetColor = color32

		UnityEngine.Color red = UnityEngine.Color.red

		UnityEngine.Color32 color322 = UnityEngine.Color32.op_Implicit()
		this.RequirementNotMetColor = color322

		base..ctor()
		return



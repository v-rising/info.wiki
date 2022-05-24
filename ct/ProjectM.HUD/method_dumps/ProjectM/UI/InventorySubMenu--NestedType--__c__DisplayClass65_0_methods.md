Type: <>c__DisplayClass65_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu/<>c__DisplayClass65_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenu/<>c__DisplayClass65_0
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__8()
		ProjectM.UI.InventorySubMenu <>4__this = this.<>4__this
		System.Int32 CurrentTab = <>4__this.<CurrentTab>k__BackingField
		System.Int32 index = this.index
		<>4__this.<CurrentTab>k__BackingField = index

		if (CurrentTab != index)
		    ProjectM.UI.InventorySubMenu <>4__this2 = this.<>4__this

		    <>4__this2.OnTabChanged()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



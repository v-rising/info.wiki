Type: <>c__DisplayClass62_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass62_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass62_0
	System.Void <AddFSRQualityDropdown>b__0(System.Int32 newIndex)
		System.Collections.Generic.List`1<ProjectM.FSRQualityMode> values = this.values
		ulong local3 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = values._items
		T t = _items[newIndex]

		ProjectM.GraphicsSettingsManager.SetFSRQuality()
		ProjectM.UI.OptionsPanel_Graphics <>4__this = this.<>4__this

		<>4__this.CheckForGraphicsPresetChanges()
		return
		throw new System.NullReferenceException()



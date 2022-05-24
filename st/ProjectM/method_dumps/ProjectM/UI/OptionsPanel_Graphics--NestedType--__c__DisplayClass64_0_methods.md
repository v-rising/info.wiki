Type: <>c__DisplayClass64_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass64_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass64_0
	System.Void <AddGraphicsPresetDropdown>b__0(System.Int32 newIndex)
		System.Collections.Generic.List`1<ProjectM.PresetMode> values = this.values
		ulong local3 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		UnityEngine.Events.UnityAction`1<ProjectM.PresetMode> onValueChange = this.onValueChange
		T[] _items = values._items
		T t = _items[newIndex]

		onValueChange.Invoke()
		return
		throw new System.NullReferenceException()



Type: <>c__DisplayClass61_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass61_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass61_0
	System.Void <AddAntiAliasingDropdown>b__0(System.Int32 newIndex)
		System.Collections.Generic.List`1<ProjectM.AntiAliasingMode> values = this.values
		ulong local3 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		ProjectM.UI.OptionsPanel_Graphics <>4__this = this.<>4__this
		T[] _items = values._items
		T t = _items[newIndex]

		<>4__this.OnAntiAliasingModeChange()
		ProjectM.UI.OptionsPanel_Graphics <>4__this2 = this.<>4__this
		ProjectM.UI.Options_Control_Dropdown _FSR = <>4__this2._FSR

		<>4__this2.InitializeFSR(_FSR) //(Options_Control_Dropdown entry)
		ProjectM.UI.OptionsPanel_Graphics <>4__this3 = this.<>4__this

		<>4__this3.CheckForGraphicsPresetChanges()
		return
		throw new System.NullReferenceException()



Type: <>c__DisplayClass29_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface/<>c__DisplayClass29_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface/<>c__DisplayClass29_0
	System.Void <AddLocalizationDropdown>b__0(System.Int32 newIndex)
		System.Collections.Generic.List`1<System.String> localizations = this.localizations
		ulong local3 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = localizations._items
		T t = _items[newIndex]

		StunLocalization.Localization.LoadLanguage()
		ProjectM.UI.OptionsPanel_Interface <>4__this = this.<>4__this
		ProjectM.InterfaceSettings _Settings = <>4__this._Settings
		_Settings.Language = t
		throw new System.NullReferenceException()



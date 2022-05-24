Type: MagicaQualitySettingsComponent


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaQualitySettingsComponent
	System.Void Reset()
		System.Collections.Generic.List`1<MagicaCloth.MagicaQualitySettingsComponent/MagicaQualitySetting> list = new System.Collections.Generic.List`1<MagicaCloth.MagicaQualitySettingsComponent/MagicaQualitySetting>()

		list..ctor()

		MagicaCloth.CoreComponent[] componentsInChildren = base.GetComponentsInChildren<MagicaCloth.CoreComponent>()
		ulong local3 = 0
		System.Int32 length = componentsInChildren.Length

		if (local3 < length)
		    MagicaCloth.CoreComponent coreComponent = componentsInChildren[local3]
		    MagicaCloth.MagicaQualitySettingsComponent/MagicaQualitySetting magicaQualitySetting = new MagicaCloth.MagicaQualitySettingsComponent/MagicaQualitySetting()

		    magicaQualitySetting..ctor()
		    magicaQualitySetting.MagicaComponent = coreComponent
		    magicaQualitySetting.QualityFlags = 7

		    list.Add(magicaQualitySetting) //(T item)
		    local3 += 1
		endif
        

		MagicaCloth.MagicaQualitySettingsComponent/MagicaQualitySetting[] magicaQualitySettingArray = list.ToArray()
		this.MagicaQualitySettings = magicaQualitySettingArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaQualitySettingsComponent
	System.Void .ctor()

		base..ctor()
		return



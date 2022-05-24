Type: CharacterCreationMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenu
	System.Void InitalizeUI()
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		this._FeaturesList = list
		TMPro.TMP_Dropdown featuresDropdown = this.FeaturesDropdown
		System.Collections.Generic.List`1<System.String> _FeaturesList = this._FeaturesList

		featuresDropdown.AddOptions(_FeaturesList) //(List`1 options)
		TMPro.TMP_Dropdown featuresDropdown2 = this.FeaturesDropdown
		ulong local7 = 0

		featuresDropdown2.interactable = local7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenu
	System.Void .ctor()
		this.RotationSpeedDragFactor = 15
		this.RotationSpeedDecreaseFactor = 0.925

		base..ctor()
		return



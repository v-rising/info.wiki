Type: AchievementSubEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementSubEntry
	System.Void SetQuestText(StunLocalization.LocalizationKey questKey, System.String color, System.Int32 value1, System.Int32 value2)

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create("color", "color") //(String key, String value)

		StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()

		StunLocalization.LocalizedKeyValue localizedKeyValue4 = StunLocalization.LocalizedKeyValue.Create()
		System.String format = localizedKeyValue4.IntValue.Format
		System.String format2 = localizedKeyValue4.FloatValue.Format

		System.Boolean boolean = .Set()
		LocalizedText text = this.Text
		StunLocalization.LocalizedString _HeaderTextString = this._HeaderTextString
		ProjectM.AssetGuid _LocalizationGUID = this._HeaderTextString._LocalizationGUID

		text.Set(_HeaderTextString) //(LocalizedString localizedString)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementSubEntry
	System.Void SetQuestText(StunLocalization.LocalizationKey questKey)
		LocalizedText text = this.Text

		text.Set()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementSubEntry
	System.Void .ctor()

		base..ctor()
		return



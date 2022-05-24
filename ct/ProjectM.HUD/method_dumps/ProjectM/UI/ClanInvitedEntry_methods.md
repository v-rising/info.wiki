Type: ClanInvitedEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanInvitedEntry
	System.Void UpdateEntry(System.Nullable`1<ProjectM.UI.ClanInvitedEntry/Data>& data)
		ulong local3 = 0

		UnityEngine.GameObject gameObject = base.gameObject
		  = data.

		StunShared.UI.UIHelper.SetActive(gameObject, local3) //(GameObject gameObject, Boolean isActive)

		if ( != 0)
		    LocalizedText text = this.Text
		    StunLocalization.LocalizedKeyValue[] local9 = new StunLocalization.LocalizedKeyValue[2]

		    T value = .Value
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.String string = .ToString()

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		    local9[0] = constant22
		    local9[0] = local19
		    local9[0] = local20
		    System.Type _ValueType = localizedKeyValue._ValueType
		    local9[0] = _ValueType

		    T value2 = .Value
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.String string2 = .ToString("N0") //(String format)

		    StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		    ulong local30 = 0
		    local9[8] = constant29
		    local9[8] = local31
		    local9[8] = local32
		    System.Type _ValueType2 = localizedKeyValue2._ValueType
		    local9[8] = _ValueType2

		    System.Boolean boolean = .Set(local30, local9) //(LocalizationKey key, LocalizedKeyValue[] values)
		    LocalizedText text2 = this.Text

		    text2.Set(local30) //(LocalizedString localizedString)
		    LocalizedText clanNameText = this.ClanNameText

		    T value3 = text2.Value
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.String string3 = .ToString()

		    clanNameText.ForceSet(string3) //(String text)

		    T value4 = clanNameText.Value
		    this.ClanEntity = value4
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanInvitedEntry
	System.Void .ctor()

		base..ctor()
		return



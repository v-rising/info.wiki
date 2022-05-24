Type: <>c__DisplayClass134_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c__DisplayClass134_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c__DisplayClass134_0
	System.Void <AddCheckbox>b__0(System.Boolean v)
		System.Action`1<System.Boolean> onValueChange = this.onValueChange

		if (onValueChange != 0)

		    onValueChange.Invoke(v) //(T obj)
		endif
        
		ProjectM.UI.PlayHostMenuView <>4__this = this.<>4__this

		<>4__this.CheckForSettingsChanges()
		ProjectM.UI.CustomGameSettings_Checkbox entry = this.entry
		System.Boolean local6 = v != this.initValue
		System.Boolean local7 = v != this.defValue

		entry.SetModified(local7, local6) //(Boolean modified, Boolean initDiff)
		return
		throw new System.NullReferenceException()



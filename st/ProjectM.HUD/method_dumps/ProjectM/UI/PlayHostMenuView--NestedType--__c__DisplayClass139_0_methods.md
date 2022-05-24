Type: <>c__DisplayClass139_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c__DisplayClass139_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c__DisplayClass139_0
	System.Void <AddSelector>b__0(System.Int32 v0, System.Int32 v1)
		System.Action`2<System.Int32,System.Int32> onValueChange = this.onValueChange

		if (onValueChange != 0)

		    onValueChange.Invoke(v0, v1) //(T1 arg1, T2 arg2)
		endif
        
		ProjectM.UI.PlayHostMenuView <>4__this = this.<>4__this

		<>4__this.CheckForSettingsChanges()
		ProjectM.UI.CustomGameSettings_Selector entry = this.entry
		System.Boolean local7 = v1 != this.initValue
		System.Boolean local8 = v1 != this.defValue

		entry.SetModified(local8, local7) //(Boolean modified, Boolean initDiff)
		return
		throw new System.NullReferenceException()



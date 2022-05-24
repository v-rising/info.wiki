Type: <>c__DisplayClass136_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c__DisplayClass136_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c__DisplayClass136_0
	System.Void <AddSlider>b__0(System.Single v)
		System.Action`1<System.Single> onValueChange = this.onValueChange

		if (onValueChange != 0)

		    onValueChange.Invoke(null) //(T obj)
		endif
        
		ProjectM.UI.PlayHostMenuView <>4__this = this.<>4__this

		<>4__this.CheckForSettingsChanges()
		ProjectM.UI.CustomGameSettings_Slider entry = this.entry

		if (entry != 0)
            goto INSN_18282191B
        endif

		INSN_18282191B:

		if (entry != 0)
            goto INSN_18282193A
        endif
		ulong local7 = 0

		entry.SetModified(local7, True) //(Boolean modified, Boolean initDiff)
		return

		INSN_18282193A:

		entry.SetModified(True, True) //(Boolean modified, Boolean initDiff)
		return
		throw new System.NullReferenceException()



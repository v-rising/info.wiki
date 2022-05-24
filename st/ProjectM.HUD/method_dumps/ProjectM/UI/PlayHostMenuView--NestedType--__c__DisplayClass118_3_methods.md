Type: <>c__DisplayClass118_3


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_3
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_3
	System.Void <Init_CustomSettings>b__92(System.Boolean v)
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0 cS$<>8__locals3 = this.CS$<>8__locals3

		if (v != False)
		    ProjectM.ServerGameSettings serverGameSettings = cS$<>8__locals3.sgs
		    System.Collections.Generic.List`1<System.Int32> unlockedResearchs = serverGameSettings.UnlockedResearchs
		    System.Int32 guidHash = this.guidHash

		    System.Boolean boolean = unlockedResearchs.Contains(guidHash) //(T item)

		    if (boolean != False)
                goto INSN_18102144B
            endif
		    ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0 cS$<>8__locals32 = this.CS$<>8__locals3
		    ProjectM.ServerGameSettings serverGameSettings2 = cS$<>8__locals32.sgs
		    System.Collections.Generic.List`1<System.Int32> unlockedResearchs2 = serverGameSettings2.UnlockedResearchs
		    System.Int32 guidHash2 = this.guidHash

		    unlockedResearchs2.Add(guidHash2) //(T item)
		else
		    ProjectM.ServerGameSettings serverGameSettings3 = cS$<>8__locals3.sgs
		    System.Collections.Generic.List`1<System.Int32> unlockedResearchs3 = serverGameSettings3.UnlockedResearchs
		    System.Int32 guidHash3 = this.guidHash

		    System.Boolean boolean2 = unlockedResearchs3.Contains(guidHash3) //(T item)

		    if (boolean2 != False)
		        ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0 cS$<>8__locals33 = this.CS$<>8__locals3
		        ProjectM.ServerGameSettings serverGameSettings4 = cS$<>8__locals33.sgs
		        System.Collections.Generic.List`1<System.Int32> unlockedResearchs4 = serverGameSettings4.UnlockedResearchs
		        System.Int32 guidHash4 = this.guidHash

		        System.Boolean boolean3 = unlockedResearchs4.Remove(guidHash4) //(T item)
		    endif
            
		    ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0 cS$<>8__locals34 = this.CS$<>8__locals3
		    ProjectM.UI.PlayHostMenuView <>4__this = cS$<>8__locals34.<>4__this

		    <>4__this.CheckForSettingsChanges()
		    ProjectM.UI.CustomGameSettings_Checkbox unlockedByDefaultEntry = this.unlockedByDefaultEntry
		    System.Boolean local24 = v != this.initialSetting

		    unlockedByDefaultEntry.SetModified(v, local24) //(Boolean modified, Boolean initDiff)
		    return
		    throw new System.NullReferenceException()



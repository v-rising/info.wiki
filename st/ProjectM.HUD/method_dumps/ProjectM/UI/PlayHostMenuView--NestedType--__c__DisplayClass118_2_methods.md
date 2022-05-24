Type: <>c__DisplayClass118_2


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_2
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_2
	System.Void <Init_CustomSettings>b__91(System.Boolean v)
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0 cS$<>8__locals2 = this.CS$<>8__locals2

		if (v != False)
		    ProjectM.ServerGameSettings serverGameSettings = cS$<>8__locals2.sgs
		    System.Collections.Generic.List`1<System.Int32> unlockedAchievements = serverGameSettings.UnlockedAchievements
		    System.Int32 achievementHash = this.achievementHash

		    System.Boolean boolean = unlockedAchievements.Contains(achievementHash) //(T item)

		    if (boolean != False)
                goto INSN_1810212CB
            endif
		    ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0 cS$<>8__locals22 = this.CS$<>8__locals2
		    ProjectM.ServerGameSettings serverGameSettings2 = cS$<>8__locals22.sgs
		    System.Collections.Generic.List`1<System.Int32> unlockedAchievements2 = serverGameSettings2.UnlockedAchievements
		    System.Int32 achievementHash2 = this.achievementHash

		    unlockedAchievements2.Add(achievementHash2) //(T item)
		else
		    ProjectM.ServerGameSettings serverGameSettings3 = cS$<>8__locals2.sgs
		    System.Collections.Generic.List`1<System.Int32> unlockedAchievements3 = serverGameSettings3.UnlockedAchievements
		    System.Int32 achievementHash3 = this.achievementHash

		    System.Boolean boolean2 = unlockedAchievements3.Contains(achievementHash3) //(T item)

		    if (boolean2 != False)
		        ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0 cS$<>8__locals23 = this.CS$<>8__locals2
		        ProjectM.ServerGameSettings serverGameSettings4 = cS$<>8__locals23.sgs
		        System.Collections.Generic.List`1<System.Int32> unlockedAchievements4 = serverGameSettings4.UnlockedAchievements
		        System.Int32 achievementHash4 = this.achievementHash

		        System.Boolean boolean3 = unlockedAchievements4.Remove(achievementHash4) //(T item)
		    endif
            
		    ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0 cS$<>8__locals24 = this.CS$<>8__locals2
		    ProjectM.UI.PlayHostMenuView <>4__this = cS$<>8__locals24.<>4__this

		    <>4__this.CheckForSettingsChanges()
		    ProjectM.UI.CustomGameSettings_Checkbox unlockedByDefaultEntry = this.unlockedByDefaultEntry
		    System.Boolean local24 = v != this.initialSetting

		    unlockedByDefaultEntry.SetModified(v, local24) //(Boolean modified, Boolean initDiff)
		    return
		    throw new System.NullReferenceException()



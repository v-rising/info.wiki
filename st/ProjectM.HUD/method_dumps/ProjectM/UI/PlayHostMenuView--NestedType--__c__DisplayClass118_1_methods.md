Type: <>c__DisplayClass118_1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_1
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_1
	System.Void <Init_CustomSettings>b__89(System.Boolean v)
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0 cS$<>8__locals1 = this.CS$<>8__locals1
		ProjectM.PrefabGuidComponent bloodHunt = this.bloodHunt
		ProjectM.UI.PlayHostMenuView <>4__this = cS$<>8__locals1.<>4__this

		System.Boolean boolean = <>4__this.TryGetVBloodUnitSetting()

		if (boolean == False)
		    ProjectM.VBloodUnitSetting vBloodUnitSetting = new ProjectM.VBloodUnitSetting()

		    vBloodUnitSetting..ctor()
		    ProjectM.PrefabGuidComponent bloodHunt2 = this.bloodHunt
		    System.Int32 _GuidHash = bloodHunt2._GuidHash
		    vBloodUnitSetting.UnitId = _GuidHash
		    vBloodUnitSetting.DefaultUnlocked = v
		    ProjectM.UnitLevelComponent unitLevelComponent = this.unitLevelComponent
		    System.Int32 level = unitLevelComponent.Level
		    vBloodUnitSetting.UnitLevel = level
		else
		    local3. = v
		endif
        
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0 cS$<>8__locals12 = this.CS$<>8__locals1
		ProjectM.UnitLevelComponent unitLevelComponent2 = this.unitLevelComponent
		ProjectM.UI.PlayHostMenuView <>4__this2 = cS$<>8__locals12.<>4__this

		<>4__this2.AddOrSetVBloodUnitSetting()
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0 cS$<>8__locals13 = this.CS$<>8__locals1
		ProjectM.UI.PlayHostMenuView <>4__this3 = cS$<>8__locals13.<>4__this

		<>4__this3.CheckForSettingsChanges()
		ProjectM.VBloodUnitSetting initSetting = this.initSetting
		ProjectM.UI.CustomGameSettings_Checkbox unlockedByDefaultEntry = this.unlockedByDefaultEntry
		System.Boolean local27 = v != initSetting.DefaultUnlocked

		unlockedByDefaultEntry.SetModified(v, local27) //(Boolean modified, Boolean initDiff)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_1
	System.Void <Init_CustomSettings>b__90(System.Single v)
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0 cS$<>8__locals1 = this.CS$<>8__locals1
		ProjectM.PrefabGuidComponent bloodHunt = this.bloodHunt
		ProjectM.UI.PlayHostMenuView <>4__this = cS$<>8__locals1.<>4__this

		System.Boolean boolean = <>4__this.TryGetVBloodUnitSetting()

		if (boolean == False)
		    ProjectM.VBloodUnitSetting vBloodUnitSetting = new ProjectM.VBloodUnitSetting()

		    vBloodUnitSetting..ctor()
		    ProjectM.PrefabGuidComponent bloodHunt2 = this.bloodHunt
		    System.Int32 _GuidHash = bloodHunt2._GuidHash
		    vBloodUnitSetting.UnitId = _GuidHash
		    vBloodUnitSetting.DefaultUnlocked = False
		    vBloodUnitSetting.UnitLevel = _GuidHash
		else
		    local3. = boolean
		endif
        
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0 cS$<>8__locals12 = this.CS$<>8__locals1
		ProjectM.UnitLevelComponent unitLevelComponent = this.unitLevelComponent
		ProjectM.UI.PlayHostMenuView <>4__this2 = cS$<>8__locals12.<>4__this

		<>4__this2.AddOrSetVBloodUnitSetting()
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0 cS$<>8__locals13 = this.CS$<>8__locals1
		ProjectM.UI.PlayHostMenuView <>4__this3 = cS$<>8__locals13.<>4__this

		<>4__this3.CheckForSettingsChanges()
		ProjectM.UnitLevelComponent unitLevelComponent2 = this.unitLevelComponent
		ProjectM.VBloodUnitSetting initSetting = this.initSetting
		ProjectM.UI.CustomGameSettings_Slider entry = this.entry
		System.Byte unitLevel = initSetting.UnitLevel

		if (entry != 0)
            goto INSN_181021160
        endif

		INSN_181021160:

		if (entry != 0)
            goto INSN_181021175
        endif

		INSN_181021175:

		entry.SetModified(True, True) //(Boolean modified, Boolean initDiff)
		return
		throw new System.NullReferenceException()



Type: ServerGameSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettings
	System.Void .ctor()
		this.CastleDamageMode = 513
		this.CanLootEnemyContainers = True
		this.InactivityKillEnabled = True
		this.InactivityKillTimeMin = 3600
		this.InactivityKillTimeMax = 604800
		this.InactivityKillSafeTimeAddition = 172800
		this.InactivityKillTimerMaxItemLevel = 84
		this.DisableDisconnectedDeadEnabled = True
		this.DisableDisconnectedDeadTimer = 60
		this.InventoryStacksModifier = 1
		this.DropTableModifier_General = 1
		this.DropTableModifier_Missions = 1
		this.MaterialYieldModifier_Global = 1
		this.BloodEssenceYieldModifier = 1
		this.JournalVBloodSourceUnitMaxDistance = 40
		this.PvPVampireRespawnModifier = 1
		this.CastleMinimumDistanceInFloors = 2
		this.ClanSize = 4
		this.BloodDrainModifier = 1
		this.DurabilityDrainModifier = 1
		this.GarlicAreaStrengthModifier = 1
		this.HolyAreaStrengthModifier = 1
		this.SilverStrengthModifier = 1
		this.SunDamageModifier = 1
		this.CastleDecayRateModifier = 1
		this.CastleBloodEssenceDrainModifier = 1
		this.CastleSiegeTimer = 420
		this.CastleUnderAttackTimer = 60
		this.AnnounceSiegeWeaponSpawn = True
		this.BuildCostModifier = 1
		this.RecipeCostModifier = 1
		this.CraftRateModifier = 1
		this.ResearchCostModifier = 1
		this.RefinementCostModifier = 1
		this.RefinementRateModifier = 1
		this.ResearchTimeModifier = 1
		this.DismantleResourceModifier = 0.75
		this.ServantConvertRateModifier = 1
		this.RepairCostModifier = 1
		this.Death_DurabilityFactorLoss = 0.25
		this.Death_DurabilityLossFactorAsResources = 0.6
		System.Collections.Generic.List`1<ProjectM.VBloodUnitSetting> list = new System.Collections.Generic.List`1<ProjectM.VBloodUnitSetting>()

		list..ctor()
		this.VBloodUnitSettings = list
		System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		list2..ctor()
		this.UnlockedAchievements = list2
		System.Collections.Generic.List`1<System.Int32> list3 = new System.Collections.Generic.List`1<System.Int32>()

		list3..ctor()
		this.UnlockedResearchs = list3
		ProjectM.GameTimeModifiers gameTimeModifiers = new ProjectM.GameTimeModifiers()

		gameTimeModifiers..ctor()
		gameTimeModifiers.DayDurationInSeconds = 1080
		gameTimeModifiers.DayStartHour = 1179657
		gameTimeModifiers.BloodMoonFrequency_Min = 4618
		gameTimeModifiers.BloodMoonBuff = 0.2
		this.GameTimeModifiers = gameTimeModifiers
		ProjectM.VampireStatModifiers vampireStatModifiers = new ProjectM.VampireStatModifiers()

		vampireStatModifiers..ctor()
		vampireStatModifiers.DamageReceivedModifier = 1
		vampireStatModifiers.MaxHealthModifier = 1
		vampireStatModifiers.MaxEnergyModifier = 1
		vampireStatModifiers.PhysicalPowerModifier = 1
		vampireStatModifiers.SpellPowerModifier = 1
		vampireStatModifiers.ResourcePowerModifier = 1
		vampireStatModifiers.SiegePowerModifier = 1
		vampireStatModifiers.ReviveCancelDelay = 5
		this.VampireStatModifiers = vampireStatModifiers
		ProjectM.UnitStatModifiers unitStatModifiers = new ProjectM.UnitStatModifiers()

		unitStatModifiers..ctor()
		unitStatModifiers.MaxHealthModifier = 1
		unitStatModifiers.PowerModifier = 1
		this.UnitStatModifiers_Global = unitStatModifiers
		ProjectM.UnitStatModifiers unitStatModifiers2 = new ProjectM.UnitStatModifiers()

		unitStatModifiers2..ctor()
		unitStatModifiers2.MaxHealthModifier = 1
		unitStatModifiers2.PowerModifier = 1
		this.UnitStatModifiers_VBlood = unitStatModifiers2
		ProjectM.EquipmentStatModifiers equipmentStatModifiers = new ProjectM.EquipmentStatModifiers()

		equipmentStatModifiers..ctor()
		equipmentStatModifiers.MaxHealthModifier = 1
		equipmentStatModifiers.MaxEnergyModifier = 1
		equipmentStatModifiers.PhysicalPowerModifier = 1
		equipmentStatModifiers.SpellPowerModifier = 1
		equipmentStatModifiers.SiegePowerModifier = 1
		equipmentStatModifiers.ResourceYieldModifier = 1
		equipmentStatModifiers.MovementSpeedModifier = 1
		this.EquipmentStatModifiers_Global = equipmentStatModifiers
		ProjectM.CastleStatModifiersEditor castleStatModifiersEditor = new ProjectM.CastleStatModifiersEditor()

		castleStatModifiersEditor..ctor()
		castleStatModifiersEditor.TickPeriod = 300
		castleStatModifiersEditor.DamageResistance = 0.75
		castleStatModifiersEditor.SafetyBoxLimit = 3073
		castleStatModifiersEditor.VerminNestLimit = 4
		ProjectM.RangePenalties rangePenalties = new ProjectM.RangePenalties()

		rangePenalties..ctor()
		ProjectM.CastlePenaltyRange castlePenaltyRange = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange..ctor()
		rangePenalties.Range1 = castlePenaltyRange
		ProjectM.CastlePenaltyRange castlePenaltyRange2 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange2..ctor()
		rangePenalties.Range2 = castlePenaltyRange2
		ProjectM.CastlePenaltyRange castlePenaltyRange3 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange3..ctor()
		rangePenalties.Range3 = castlePenaltyRange3
		ProjectM.CastlePenaltyRange castlePenaltyRange4 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange4..ctor()
		rangePenalties.Range4 = castlePenaltyRange4
		ProjectM.CastlePenaltyRange castlePenaltyRange5 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange5..ctor()
		rangePenalties.Range5 = castlePenaltyRange5
		castleStatModifiersEditor.PylonPenalties = rangePenalties
		ProjectM.RangePenalties rangePenalties2 = new ProjectM.RangePenalties()

		rangePenalties2..ctor()
		ProjectM.CastlePenaltyRange castlePenaltyRange6 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange6..ctor()
		rangePenalties2.Range1 = castlePenaltyRange6
		ProjectM.CastlePenaltyRange castlePenaltyRange7 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange7..ctor()
		rangePenalties2.Range2 = castlePenaltyRange7
		ProjectM.CastlePenaltyRange castlePenaltyRange8 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange8..ctor()
		rangePenalties2.Range3 = castlePenaltyRange8
		ProjectM.CastlePenaltyRange castlePenaltyRange9 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange9..ctor()
		rangePenalties2.Range4 = castlePenaltyRange9
		ProjectM.CastlePenaltyRange castlePenaltyRange10 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange10..ctor()
		rangePenalties2.Range5 = castlePenaltyRange10
		castleStatModifiersEditor.FloorPenalties = rangePenalties2
		ProjectM.HeartLimits heartLimits = new ProjectM.HeartLimits()

		heartLimits..ctor()
		ProjectM.HeartLevelLimit heartLevelLimit = new ProjectM.HeartLevelLimit()

		heartLevelLimit..ctor()
		heartLevelLimit.Level = 7681
		heartLevelLimit.ServantLimit = 3
		heartLimits.Level1 = heartLevelLimit
		ProjectM.HeartLevelLimit heartLevelLimit2 = new ProjectM.HeartLevelLimit()

		heartLevelLimit2..ctor()
		heartLevelLimit2.Level = 20482
		heartLevelLimit2.ServantLimit = 5
		heartLimits.Level2 = heartLevelLimit2
		ProjectM.HeartLevelLimit heartLevelLimit3 = new ProjectM.HeartLevelLimit()

		heartLevelLimit3..ctor()
		heartLevelLimit3.Level = 38403
		heartLevelLimit3.ServantLimit = 7
		heartLimits.Level3 = heartLevelLimit3
		ProjectM.HeartLevelLimit heartLevelLimit4 = new ProjectM.HeartLevelLimit()

		heartLevelLimit4..ctor()
		heartLevelLimit4.Level = 64004
		heartLevelLimit4.ServantLimit = 9
		heartLimits.Level4 = heartLevelLimit4
		castleStatModifiersEditor.HeartLimits = heartLimits
		castleStatModifiersEditor.CastleLimit = 2
		this.CastleStatModifiers_Global = castleStatModifiersEditor
		ProjectM.PlayerInteractionSettings playerInteractionSettings = new ProjectM.PlayerInteractionSettings()

		playerInteractionSettings..ctor()
		ProjectM.StartEndTimeData startEndTimeData = new ProjectM.StartEndTimeData()

		startEndTimeData..ctor()
		startEndTimeData.StartHour = 1507345
		playerInteractionSettings.VSCastleWeekdayTime = startEndTimeData
		ProjectM.StartEndTimeData startEndTimeData2 = new ProjectM.StartEndTimeData()

		startEndTimeData2..ctor()
		startEndTimeData2.StartHour = 1507345
		playerInteractionSettings.VSCastleWeekendTime = startEndTimeData2
		ProjectM.StartEndTimeData startEndTimeData3 = new ProjectM.StartEndTimeData()

		startEndTimeData3..ctor()
		startEndTimeData3.StartHour = 1507345
		playerInteractionSettings.VSPlayerWeekdayTime = startEndTimeData3
		ProjectM.StartEndTimeData startEndTimeData4 = new ProjectM.StartEndTimeData()

		startEndTimeData4..ctor()
		startEndTimeData4.StartHour = 1507345
		playerInteractionSettings.VSPlayerWeekendTime = startEndTimeData4
		this.PlayerInteractionSettings = playerInteractionSettings
		System.String defaultPath = ProjectM.ServerGameSettings.DefaultPath

		base..ctor(defaultPath, True, True) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettings
	System.Void .ctor(System.Boolean loadDefault)
		this.CastleDamageMode = 513
		this.CanLootEnemyContainers = True
		this.InactivityKillEnabled = True
		this.InactivityKillTimeMin = 3600
		this.InactivityKillTimeMax = 604800
		this.InactivityKillSafeTimeAddition = 172800
		this.InactivityKillTimerMaxItemLevel = 84
		this.DisableDisconnectedDeadEnabled = True
		this.DisableDisconnectedDeadTimer = 60
		this.InventoryStacksModifier = 1
		this.DropTableModifier_General = 1
		this.DropTableModifier_Missions = 1
		this.MaterialYieldModifier_Global = 1
		this.BloodEssenceYieldModifier = 1
		this.JournalVBloodSourceUnitMaxDistance = 40
		this.PvPVampireRespawnModifier = 1
		this.CastleMinimumDistanceInFloors = 2
		this.ClanSize = 4
		this.BloodDrainModifier = 1
		this.DurabilityDrainModifier = 1
		this.GarlicAreaStrengthModifier = 1
		this.HolyAreaStrengthModifier = 1
		this.SilverStrengthModifier = 1
		this.SunDamageModifier = 1
		this.CastleDecayRateModifier = 1
		this.CastleBloodEssenceDrainModifier = 1
		this.CastleSiegeTimer = 420
		this.CastleUnderAttackTimer = 60
		this.AnnounceSiegeWeaponSpawn = True
		this.BuildCostModifier = 1
		this.RecipeCostModifier = 1
		this.CraftRateModifier = 1
		this.ResearchCostModifier = 1
		this.RefinementCostModifier = 1
		this.RefinementRateModifier = 1
		this.ResearchTimeModifier = 1
		this.DismantleResourceModifier = 0.75
		this.ServantConvertRateModifier = 1
		this.RepairCostModifier = 1
		this.Death_DurabilityFactorLoss = 0.25
		this.Death_DurabilityLossFactorAsResources = 0.6
		System.Collections.Generic.List`1<ProjectM.VBloodUnitSetting> list = new System.Collections.Generic.List`1<ProjectM.VBloodUnitSetting>()

		list..ctor()
		this.VBloodUnitSettings = list
		System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		list2..ctor()
		this.UnlockedAchievements = list2
		System.Collections.Generic.List`1<System.Int32> list3 = new System.Collections.Generic.List`1<System.Int32>()

		list3..ctor()
		this.UnlockedResearchs = list3
		ProjectM.GameTimeModifiers gameTimeModifiers = new ProjectM.GameTimeModifiers()

		gameTimeModifiers..ctor()
		gameTimeModifiers.DayDurationInSeconds = 1080
		gameTimeModifiers.DayStartHour = 1179657
		gameTimeModifiers.BloodMoonFrequency_Min = 4618
		gameTimeModifiers.BloodMoonBuff = 0.2
		this.GameTimeModifiers = gameTimeModifiers
		ProjectM.VampireStatModifiers vampireStatModifiers = new ProjectM.VampireStatModifiers()

		vampireStatModifiers..ctor()
		vampireStatModifiers.DamageReceivedModifier = 1
		vampireStatModifiers.MaxHealthModifier = 1
		vampireStatModifiers.MaxEnergyModifier = 1
		vampireStatModifiers.PhysicalPowerModifier = 1
		vampireStatModifiers.SpellPowerModifier = 1
		vampireStatModifiers.ResourcePowerModifier = 1
		vampireStatModifiers.SiegePowerModifier = 1
		vampireStatModifiers.ReviveCancelDelay = 5
		this.VampireStatModifiers = vampireStatModifiers
		ProjectM.UnitStatModifiers unitStatModifiers = new ProjectM.UnitStatModifiers()

		unitStatModifiers..ctor()
		unitStatModifiers.MaxHealthModifier = 1
		unitStatModifiers.PowerModifier = 1
		this.UnitStatModifiers_Global = unitStatModifiers
		ProjectM.UnitStatModifiers unitStatModifiers2 = new ProjectM.UnitStatModifiers()

		unitStatModifiers2..ctor()
		unitStatModifiers2.MaxHealthModifier = 1
		unitStatModifiers2.PowerModifier = 1
		this.UnitStatModifiers_VBlood = unitStatModifiers2
		ProjectM.EquipmentStatModifiers equipmentStatModifiers = new ProjectM.EquipmentStatModifiers()

		equipmentStatModifiers..ctor()
		equipmentStatModifiers.MaxHealthModifier = 1
		equipmentStatModifiers.MaxEnergyModifier = 1
		equipmentStatModifiers.PhysicalPowerModifier = 1
		equipmentStatModifiers.SpellPowerModifier = 1
		equipmentStatModifiers.SiegePowerModifier = 1
		equipmentStatModifiers.ResourceYieldModifier = 1
		equipmentStatModifiers.MovementSpeedModifier = 1
		this.EquipmentStatModifiers_Global = equipmentStatModifiers
		ProjectM.CastleStatModifiersEditor castleStatModifiersEditor = new ProjectM.CastleStatModifiersEditor()

		castleStatModifiersEditor..ctor()
		castleStatModifiersEditor.TickPeriod = 300
		castleStatModifiersEditor.DamageResistance = 0.75
		castleStatModifiersEditor.SafetyBoxLimit = 3073
		castleStatModifiersEditor.VerminNestLimit = 4
		ProjectM.RangePenalties rangePenalties = new ProjectM.RangePenalties()

		rangePenalties..ctor()
		ProjectM.CastlePenaltyRange castlePenaltyRange = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange..ctor()
		rangePenalties.Range1 = castlePenaltyRange
		ProjectM.CastlePenaltyRange castlePenaltyRange2 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange2..ctor()
		rangePenalties.Range2 = castlePenaltyRange2
		ProjectM.CastlePenaltyRange castlePenaltyRange3 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange3..ctor()
		rangePenalties.Range3 = castlePenaltyRange3
		ProjectM.CastlePenaltyRange castlePenaltyRange4 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange4..ctor()
		rangePenalties.Range4 = castlePenaltyRange4
		ProjectM.CastlePenaltyRange castlePenaltyRange5 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange5..ctor()
		rangePenalties.Range5 = castlePenaltyRange5
		castleStatModifiersEditor.PylonPenalties = rangePenalties
		ProjectM.RangePenalties rangePenalties2 = new ProjectM.RangePenalties()

		rangePenalties2..ctor()
		ProjectM.CastlePenaltyRange castlePenaltyRange6 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange6..ctor()
		rangePenalties2.Range1 = castlePenaltyRange6
		ProjectM.CastlePenaltyRange castlePenaltyRange7 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange7..ctor()
		rangePenalties2.Range2 = castlePenaltyRange7
		ProjectM.CastlePenaltyRange castlePenaltyRange8 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange8..ctor()
		rangePenalties2.Range3 = castlePenaltyRange8
		ProjectM.CastlePenaltyRange castlePenaltyRange9 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange9..ctor()
		rangePenalties2.Range4 = castlePenaltyRange9
		ProjectM.CastlePenaltyRange castlePenaltyRange10 = new ProjectM.CastlePenaltyRange()

		castlePenaltyRange10..ctor()
		rangePenalties2.Range5 = castlePenaltyRange10
		castleStatModifiersEditor.FloorPenalties = rangePenalties2
		ProjectM.HeartLimits heartLimits = new ProjectM.HeartLimits()

		heartLimits..ctor()
		ProjectM.HeartLevelLimit heartLevelLimit = new ProjectM.HeartLevelLimit()

		heartLevelLimit..ctor()
		heartLevelLimit.Level = 7681
		heartLevelLimit.ServantLimit = 3
		heartLimits.Level1 = heartLevelLimit
		ProjectM.HeartLevelLimit heartLevelLimit2 = new ProjectM.HeartLevelLimit()

		heartLevelLimit2..ctor()
		heartLevelLimit2.Level = 20482
		heartLevelLimit2.ServantLimit = 5
		heartLimits.Level2 = heartLevelLimit2
		ProjectM.HeartLevelLimit heartLevelLimit3 = new ProjectM.HeartLevelLimit()

		heartLevelLimit3..ctor()
		heartLevelLimit3.Level = 38403
		heartLevelLimit3.ServantLimit = 7
		heartLimits.Level3 = heartLevelLimit3
		ProjectM.HeartLevelLimit heartLevelLimit4 = new ProjectM.HeartLevelLimit()

		heartLevelLimit4..ctor()
		heartLevelLimit4.Level = 64004
		heartLevelLimit4.ServantLimit = 9
		heartLimits.Level4 = heartLevelLimit4
		castleStatModifiersEditor.HeartLimits = heartLimits
		castleStatModifiersEditor.CastleLimit = 2
		this.CastleStatModifiers_Global = castleStatModifiersEditor
		ProjectM.PlayerInteractionSettings playerInteractionSettings = new ProjectM.PlayerInteractionSettings()

		playerInteractionSettings..ctor()
		ProjectM.StartEndTimeData startEndTimeData = new ProjectM.StartEndTimeData()

		startEndTimeData..ctor()
		startEndTimeData.StartHour = 1507345
		playerInteractionSettings.VSCastleWeekdayTime = startEndTimeData
		ProjectM.StartEndTimeData startEndTimeData2 = new ProjectM.StartEndTimeData()

		startEndTimeData2..ctor()
		startEndTimeData2.StartHour = 1507345
		playerInteractionSettings.VSCastleWeekendTime = startEndTimeData2
		ProjectM.StartEndTimeData startEndTimeData3 = new ProjectM.StartEndTimeData()

		startEndTimeData3..ctor()
		startEndTimeData3.StartHour = 1507345
		playerInteractionSettings.VSPlayerWeekdayTime = startEndTimeData3
		ProjectM.StartEndTimeData startEndTimeData4 = new ProjectM.StartEndTimeData()

		startEndTimeData4..ctor()
		startEndTimeData4.StartHour = 1507345
		playerInteractionSettings.VSPlayerWeekendTime = startEndTimeData4
		this.PlayerInteractionSettings = playerInteractionSettings
		System.String defaultPath = ProjectM.ServerGameSettings.DefaultPath

		base..ctor(defaultPath, loadDefault, True) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettings
	System.Boolean get_Verbose()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettings
	System.String ToTemplateHash()
		ulong local1 = 0

		System.Object object = this.Clone()
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local4 = 0
		object. = 1
		object. = 0

		System.String string = object.FullJsonHash()
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettings
	System.String ToTemplateHash(System.String& json)
		ulong local2 = 0

		System.Object object = this.Clone()
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local4 = 0
		object. = 1
		object. = 0

		System.String string = object.FullJsonHash(json) //(String& jsonString)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettings
	System.Object Clone()

		System.Object object = base.MemberwiseClone()

		if (object == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local5 = 0
		    ulong local6 = 0
		endif
        
		System.Collections.Generic.List`1<ProjectM.VBloodUnitSetting> list = new System.Collections.Generic.List`1<ProjectM.VBloodUnitSetting>()

		list..ctor()
		object. = list
		System.Collections.Generic.List`1<ProjectM.VBloodUnitSetting> vBloodUnitSettings = this.VBloodUnitSettings
		System.Int64 local9 = 32

		while (local6 < )
		      = object.
		    ulong local10 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = vBloodUnitSettings._items
		     local12 = _items[local9]

		    [instruction error - managed method being called is null]

		    if (_items == 0)
		    else
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local15 = 0
		    endif
            

		    local12.Add()
		    System.Collections.Generic.List`1<ProjectM.VBloodUnitSetting> vBloodUnitSettings2 = this.VBloodUnitSettings
		    local6 += 1
		    local9 += 8
		endwhile
        
		System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		list2..ctor()
		object. = list2
		System.Collections.Generic.List`1<System.Int32> unlockedAchievements = this.UnlockedAchievements
		System.Int64 local19 = 32

		if (local6 < )
		      = object.
		    ulong local20 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    local6.Add(list2) //(T item)
		    System.Collections.Generic.List`1<System.Int32> unlockedAchievements2 = this.UnlockedAchievements
		    local6 += 1
		    local19 += 4

		    if (unlockedAchievements2 == 0)
		    endwhile
            
		    goto INSN_182EEB12D
            
		else
		    System.Collections.Generic.List`1<System.Int32> list3 = new System.Collections.Generic.List`1<System.Int32>()

		    list3..ctor()
		    object. = list3
		    System.Collections.Generic.List`1<System.Int32> unlockedResearchs = this.UnlockedResearchs

		    if (local6 < )
		          = object.
		        ulong local25 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        local6.Add(list3) //(T item)
		        System.Collections.Generic.List`1<System.Int32> unlockedResearchs2 = this.UnlockedResearchs
		        local9 += 4
		        local6 += 1

		        if (unlockedResearchs2 == 0)
		        endwhile
                
		        goto INSN_182EEB1DE
                
		    else
		        ProjectM.GameTimeModifiers gameTimeModifiers = this.GameTimeModifiers

		        System.Object object2 = gameTimeModifiers.Clone()

		        if (object2 == 0)
		        else
		            //UNKNOWN CLASS OFFSET READ HERE
		            ulong local32 = 0
		        endif
                
		        gameTimeModifiers. = object2
		        ProjectM.VampireStatModifiers vampireStatModifiers = this.VampireStatModifiers

		        System.Object object3 = vampireStatModifiers.Clone()

		        if (object3 != 0)
                    goto INSN_182EEB26E
                endif

		        INSN_182EEB26E:
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local37 = 0
		        vampireStatModifiers. = object3
		        ProjectM.UnitStatModifiers unitStatModifiers_Global = this.UnitStatModifiers_Global

		        System.Object object4 = unitStatModifiers_Global.Clone()

		        if (object4 != 0)
                    goto INSN_182EEB2DA
                endif

		        INSN_182EEB2DA:
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local42 = 0
		        unitStatModifiers_Global. = object4
		        ProjectM.UnitStatModifiers unitStatModifiers_VBlood = this.UnitStatModifiers_VBlood

		        System.Object object5 = unitStatModifiers_VBlood.Clone()

		        if (object5 != 0)
                    goto INSN_182EEB346
                endif

		        INSN_182EEB346:
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local47 = 0
		        unitStatModifiers_VBlood. = object5
		        ProjectM.EquipmentStatModifiers equipmentStatModifiers_Global = this.EquipmentStatModifiers_Global

		        System.Object object6 = equipmentStatModifiers_Global.Clone()

		        if (object6 != 0)
                    goto INSN_182EEB3B2
                endif

		        INSN_182EEB3B2:
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local52 = 0
		        equipmentStatModifiers_Global. = object6
		        ProjectM.CastleStatModifiersEditor castleStatModifiers_Global = this.CastleStatModifiers_Global

		        System.Object object7 = castleStatModifiers_Global.Clone()

		        if (object7 != 0)
                    goto INSN_182EEB41E
                endif

		        INSN_182EEB41E:
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local57 = 0
		        castleStatModifiers_Global. = object7
		        ProjectM.PlayerInteractionSettings playerInteractionSettings = this.PlayerInteractionSettings

		        System.Object object8 = playerInteractionSettings.Clone()

		        if (object8 == 0)
                    goto INSN_182EEB4B8
                endif
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local62 = 0

		        INSN_182EEB4B8:
		        playerInteractionSettings. = object8
		        return object
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettings
	ProjectM.ServerGameBalanceSettings ToStruct()
		ulong local2 = 0
		ulong local3 = 0

		[instruction error - managed method being called is null]

		if (local2 == 0)
		endif
        
		ulong local6 = 0

		[instruction error - managed method being called is null]

		if (local2 != 0)
            goto INSN_182EEB68C
        endif

		INSN_182EEB68C:

		ProjectM.PlayerInteractionSettings/StructData structData = .Convert()

		System.Boolean isNaN = System.Single.IsNaN(0.10000000149011612) //(Single f)

		if (isNaN != False)
            goto INSN_182EEB787
        endif

		INSN_182EEB787:

		System.Boolean isNaN2 = System.Single.IsNaN(10) //(Single f)

		if (isNaN2 != False)
            goto INSN_182EEB79F
        endif

		if (0.10000000149011612 <= 10)
            goto INSN_182EEB7A3
        endif

		INSN_182EEB79F:

		INSN_182EEB7A3:

		System.Boolean isNaN3 = System.Single.IsNaN(0.10000000149011612) //(Single f)

		if (isNaN3 != False)
            goto INSN_182EEB7E2
        endif

		if (0.10000000149011612 <= 5)
            goto INSN_182EEB7E5
        endif

		INSN_182EEB7E2:

		INSN_182EEB7E5:

		System.Boolean isNaN4 = System.Single.IsNaN(5) //(Single f)

		if (isNaN4 != False)
            goto INSN_182EEB800
        endif

		INSN_182EEB800:

		System.Boolean isNaN5 = System.Single.IsNaN(0.20000000298023224) //(Single f)

		if (isNaN5 != False)
            goto INSN_182EEB843
        endif

		if (0.20000000298023224 <= 10)
            goto INSN_182EEB847
        endif

		INSN_182EEB843:

		INSN_182EEB847:

		System.Boolean isNaN6 = System.Single.IsNaN(10) //(Single f)

		if (isNaN6 != False)
            goto INSN_182EEB85B
        endif

		if (0.10000000149011612 <= 10)
            goto INSN_182EEB85F
        endif

		INSN_182EEB85B:

		INSN_182EEB85F:

		System.Boolean isNaN7 = System.Single.IsNaN(0.10000000149011612) //(Single f)

		if (isNaN7 != False)
            goto INSN_182EEB89F
        endif

		if (0.10000000149011612 <= 10)
            goto INSN_182EEB8A3
        endif

		INSN_182EEB89F:

		INSN_182EEB8A3:
		ulong local28 = 0

		System.Boolean isNaN8 = System.Single.IsNaN(10) //(Single f)

		if (isNaN8 != False)
            goto INSN_182EEB8B7
        endif

		if (0.10000000149011612 <= 10)
            goto INSN_182EEB8BB
        endif

		INSN_182EEB8B7:

		INSN_182EEB8BB:

		ProjectM.GameTimeModifiers/StructData structData2 = .Convert()
		System.Byte dayEndHour = structData2.DayEndHour

		.ClampValues()

		if (dayEndHour <= constant32)
            goto INSN_182EEB933
        endif

		INSN_182EEB933:

		if (10 >= 1)
            goto INSN_182EEB93D
        endif

		INSN_182EEB93D:

		System.Boolean isNaN9 = System.Single.IsNaN(10) //(Single f)

		if (isNaN9 != False)
            goto INSN_182EEB972
        endif

		if ( <= 5)
            goto INSN_182EEB976
        endif

		INSN_182EEB972:

		INSN_182EEB976:

		System.Boolean isNaN10 = System.Single.IsNaN(5) //(Single f)
		ulong local39 = 0

		if (isNaN10 != False)
            goto INSN_182EEB98E
        endif

		if (local39 <= 5)
            goto INSN_182EEB992
        endif

		INSN_182EEB98E:
		ulong local40 = 0

		INSN_182EEB992:

		System.Boolean isNaN11 = System.Single.IsNaN(local40) //(Single f)

		if (isNaN11 != False)
            goto INSN_182EEB9D5
        endif

		if (local40 <= 5)
            goto INSN_182EEB9D9
        endif

		INSN_182EEB9D5:

		INSN_182EEB9D9:

		System.Boolean isNaN12 = System.Single.IsNaN(5) //(Single f)

		if (isNaN12 != False)
            goto INSN_182EEB9EE
        endif

		if (local39 <= 5)
            goto INSN_182EEB9F2
        endif

		INSN_182EEB9EE:
		ulong local46 = 0

		INSN_182EEB9F2:

		System.Boolean isNaN13 = System.Single.IsNaN(local46) //(Single f)

		if (isNaN13 != False)
            goto INSN_182EEBA35
        endif

		if (local46 <= 5)
            goto INSN_182EEBA39
        endif

		INSN_182EEBA35:

		INSN_182EEBA39:

		System.Boolean isNaN14 = System.Single.IsNaN(5) //(Single f)

		if (isNaN14 != False)
            goto INSN_182EEBA4E
        endif

		if (local39 <= 5)
            goto INSN_182EEBA52
        endif

		INSN_182EEBA4E:
		ulong local52 = 0

		INSN_182EEBA52:

		System.Boolean isNaN15 = System.Single.IsNaN(local52) //(Single f)

		if (isNaN15 != False)
            goto INSN_182EEBA95
        endif

		if (local52 <= 5)
            goto INSN_182EEBA99
        endif

		INSN_182EEBA95:

		INSN_182EEBA99:

		System.Boolean isNaN16 = System.Single.IsNaN(5) //(Single f)

		if (isNaN16 != False)
            goto INSN_182EEBAAE
        endif

		if (local39 <= 5)
            goto INSN_182EEBAB2
        endif

		INSN_182EEBAAE:
		ulong local58 = 0

		INSN_182EEBAB2:

		System.Boolean isNaN17 = System.Single.IsNaN(local58) //(Single f)

		if (isNaN17 != False)
            goto INSN_182EEBAF5
        endif

		if (local58 <= 5)
            goto INSN_182EEBAF9
        endif

		INSN_182EEBAF5:

		INSN_182EEBAF9:

		System.Boolean isNaN18 = System.Single.IsNaN(5) //(Single f)

		if (isNaN18 != False)
            goto INSN_182EEBB0E
        endif

		if (local39 <= 5)
            goto INSN_182EEBB12
        endif

		INSN_182EEBB0E:
		ulong local64 = 0

		INSN_182EEBB12:

		System.Boolean isNaN19 = System.Single.IsNaN(local64) //(Single f)

		if (isNaN19 != False)
            goto INSN_182EEBB58
        endif

		if (local64 <= 5)
            goto INSN_182EEBB5C
        endif

		INSN_182EEBB58:

		INSN_182EEBB5C:

		System.Boolean isNaN20 = System.Single.IsNaN(5) //(Single f)

		if (isNaN20 != False)
            goto INSN_182EEBB71
        endif

		if (local39 <= 5)
            goto INSN_182EEBB75
        endif

		INSN_182EEBB71:
		ulong local70 = 0

		INSN_182EEBB75:

		ProjectM.UnitStatModifiers/StructData structData3 = .Convert()

		.ClampValues()

		ProjectM.UnitStatModifiers/StructData structData4 = .Convert()
		ulong local77 = 0

		.ClampValues()

		ProjectM.VampireStatModifiers/StructData structData5 = .Convert()
		ulong local80 = 0

		.ClampValues()

		ProjectM.EquipmentStatModifiers/StructData structData6 = .Convert()
		Unity.Mathematics.half spellPowerModifier = structData6.SpellPowerModifier

		spellPowerModifier.ClampValues()

		System.Boolean isNaN21 = System.Single.IsNaN(local70) //(Single f)

		if (isNaN21 != False)
            goto INSN_182EEBCC1
        endif

		if (local70 <= 5)
            goto INSN_182EEBCC5
        endif

		INSN_182EEBCC1:

		INSN_182EEBCC5:

		System.Boolean isNaN22 = System.Single.IsNaN(5) //(Single f)

		if (isNaN22 != False)
            goto INSN_182EEBCDA
        endif

		if (local39 <= 5)
            goto INSN_182EEBCDE
        endif

		INSN_182EEBCDA:
		ulong local91 = 0

		INSN_182EEBCDE:

		System.Boolean isNaN23 = System.Single.IsNaN(local91) //(Single f)

		if (isNaN23 != False)
            goto INSN_182EEBD24
        endif

		if (local91 <= 5)
            goto INSN_182EEBD28
        endif

		INSN_182EEBD24:

		INSN_182EEBD28:

		System.Boolean isNaN24 = System.Single.IsNaN(5) //(Single f)

		if (isNaN24 != False)
            goto INSN_182EEBD45
        endif

		INSN_182EEBD45:

		System.Boolean isNaN25 = System.Single.IsNaN(0.009999999776482582) //(Single f)

		if (isNaN25 != False)
            goto INSN_182EEBD8F
        endif

		if (0.009999999776482582 <= 5)
            goto INSN_182EEBD93
        endif

		INSN_182EEBD8F:

		INSN_182EEBD93:

		System.Boolean isNaN26 = System.Single.IsNaN(5) //(Single f)

		if (isNaN26 != False)
            goto INSN_182EEBDA8
        endif

		if (local39 <= 5)
            goto INSN_182EEBDAC
        endif

		INSN_182EEBDA8:

		INSN_182EEBDAC:

		System.Boolean isNaN27 = System.Single.IsNaN(5) //(Single f)

		if (isNaN27 != False)
            goto INSN_182EEBDF7
        endif

		INSN_182EEBDF7:

		System.Boolean isNaN28 = System.Single.IsNaN(0x44E10000) //(Single f)

		if (isNaN28 != False)
            goto INSN_182EEBE0D
        endif

		if (local39 <= 0x44E10000)
            goto INSN_182EEBE10
        endif

		INSN_182EEBE0D:
		ulong local108 = 0

		INSN_182EEBE10:

		System.Boolean isNaN29 = System.Single.IsNaN(local108) //(Single f)

		if (isNaN29 != False)
            goto INSN_182EEBE5A
        endif

		INSN_182EEBE5A:

		System.Boolean isNaN30 = System.Single.IsNaN(0x42700000) //(Single f)

		if (isNaN30 != False)
            goto INSN_182EEBE70
        endif

		if (local39 <= 0x42700000)
            goto INSN_182EEBE73
        endif

		INSN_182EEBE70:
		ulong local114 = 0

		INSN_182EEBE73:

		System.Boolean isNaN31 = System.Single.IsNaN(local114) //(Single f)

		if (isNaN31 != False)
            goto INSN_182EEBEB6
        endif

		if (local114 <= 10)
            goto INSN_182EEBEBA
        endif

		INSN_182EEBEB6:

		INSN_182EEBEBA:

		System.Boolean isNaN32 = System.Single.IsNaN(10) //(Single f)

		if (isNaN32 != False)
            goto INSN_182EEBECD
        endif

		if (local39 <= 10)
            goto INSN_182EEBED0
        endif

		INSN_182EEBECD:
		ulong local120 = 0

		INSN_182EEBED0:

		System.Boolean isNaN33 = System.Single.IsNaN(local120) //(Single f)

		if (isNaN33 != False)
            goto INSN_182EEBF13
        endif

		if (local120 <= 10)
            goto INSN_182EEBF17
        endif

		INSN_182EEBF13:

		INSN_182EEBF17:

		System.Boolean isNaN34 = System.Single.IsNaN(10) //(Single f)

		if (isNaN34 != False)
            goto INSN_182EEBF2A
        endif

		if (local39 <= 10)
            goto INSN_182EEBF2D
        endif

		INSN_182EEBF2A:
		ulong local126 = 0

		INSN_182EEBF2D:

		System.Boolean isNaN35 = System.Single.IsNaN(local126) //(Single f)

		if (isNaN35 != False)
            goto INSN_182EEBF70
        endif

		if (local126 <= 10)
            goto INSN_182EEBF74
        endif

		INSN_182EEBF70:

		INSN_182EEBF74:

		System.Boolean isNaN36 = System.Single.IsNaN(10) //(Single f)

		if (isNaN36 != False)
            goto INSN_182EEBF87
        endif

		if (local39 <= 10)
            goto INSN_182EEBF8A
        endif

		INSN_182EEBF87:
		ulong local132 = 0

		INSN_182EEBF8A:

		System.Boolean isNaN37 = System.Single.IsNaN(local132) //(Single f)

		if (isNaN37 != False)
            goto INSN_182EEBFCD
        endif

		if (local132 <= 10)
            goto INSN_182EEBFD1
        endif

		INSN_182EEBFCD:

		INSN_182EEBFD1:

		System.Boolean isNaN38 = System.Single.IsNaN(10) //(Single f)

		if (isNaN38 != False)
            goto INSN_182EEBFE4
        endif

		if (local39 <= 10)
            goto INSN_182EEBFE7
        endif

		INSN_182EEBFE4:
		ulong local138 = 0

		INSN_182EEBFE7:

		System.Boolean isNaN39 = System.Single.IsNaN(local138) //(Single f)

		if (isNaN39 != False)
            goto INSN_182EEC02A
        endif

		if (local138 <= 10)
            goto INSN_182EEC02E
        endif

		INSN_182EEC02A:

		INSN_182EEC02E:

		System.Boolean isNaN40 = System.Single.IsNaN(10) //(Single f)

		if (isNaN40 != False)
            goto INSN_182EEC041
        endif

		if (local39 <= 10)
            goto INSN_182EEC044
        endif

		INSN_182EEC041:
		ulong local144 = 0

		INSN_182EEC044:

		System.Boolean isNaN41 = System.Single.IsNaN(local144) //(Single f)

		if (isNaN41 != False)
            goto INSN_182EEC090
        endif

		INSN_182EEC090:

		System.Boolean isNaN42 = System.Single.IsNaN(0x3F800000) //(Single f)

		if (isNaN42 != False)
            goto INSN_182EEC0A7
        endif

		if (local39 <= 0x3F800000)
            goto INSN_182EEC0AA
        endif

		INSN_182EEC0A7:
		ulong local150 = 0

		INSN_182EEC0AA:

		System.Boolean isNaN43 = System.Single.IsNaN(local150) //(Single f)

		if (isNaN43 != False)
            goto INSN_182EEC0ED
        endif

		if (local150 <= 10)
            goto INSN_182EEC0F1
        endif

		INSN_182EEC0ED:

		INSN_182EEC0F1:

		System.Boolean isNaN44 = System.Single.IsNaN(10) //(Single f)

		if (isNaN44 != False)
            goto INSN_182EEC104
        endif

		if (local39 <= 10)
            goto INSN_182EEC107
        endif

		INSN_182EEC104:
		ulong local156 = 0

		INSN_182EEC107:

		System.Boolean isNaN45 = System.Single.IsNaN(local156) //(Single f)

		if (isNaN45 != False)
            goto INSN_182EEC14A
        endif

		if (local156 <= 0x3F800000)
            goto INSN_182EEC14E
        endif

		INSN_182EEC14A:

		INSN_182EEC14E:

		System.Boolean isNaN46 = System.Single.IsNaN(0x3F800000) //(Single f)

		if (isNaN46 != False)
            goto INSN_182EEC161
        endif

		if (local39 <= 0x3F800000)
            goto INSN_182EEC164
        endif

		INSN_182EEC161:
		ulong local162 = 0

		INSN_182EEC164:

		System.Boolean isNaN47 = System.Single.IsNaN(local162) //(Single f)

		if (isNaN47 != False)
            goto INSN_182EEC1A7
        endif

		if (local162 <= 0x3F800000)
            goto INSN_182EEC1AB
        endif

		INSN_182EEC1A7:

		INSN_182EEC1AB:

		System.Boolean isNaN48 = System.Single.IsNaN(0x3F800000) //(Single f)

		if (isNaN48 != False)
            goto INSN_182EEC1BE
        endif

		if (local39 <= 0x3F800000)
            goto INSN_182EEC1C1
        endif

		INSN_182EEC1BE:

		INSN_182EEC1C1:

		System.Boolean isNaN49 = System.Single.IsNaN(local39) //(Single f)

		if (isNaN49 != False)
            goto INSN_182EEC204
        endif

		if (local39 <= 10)
            goto INSN_182EEC208
        endif

		INSN_182EEC204:

		INSN_182EEC208:

		System.Boolean isNaN50 = System.Single.IsNaN(10) //(Single f)

		if (isNaN50 != False)
            goto INSN_182EEC21C
        endif

		if (0.10000000149011612 <= 10)
            goto INSN_182EEC220
        endif

		INSN_182EEC21C:

		INSN_182EEC220:

		System.Boolean isNaN51 = System.Single.IsNaN(0.10000000149011612) //(Single f)

		if (isNaN51 != False)
            goto INSN_182EEC263
        endif

		if (0.10000000149011612 <= 10)
            goto INSN_182EEC267
        endif

		INSN_182EEC263:

		INSN_182EEC267:

		System.Boolean isNaN52 = System.Single.IsNaN(10) //(Single f)

		if (isNaN52 != False)
            goto INSN_182EEC27B
        endif

		if (0.10000000149011612 <= 10)
            goto INSN_182EEC27F
        endif

		INSN_182EEC27B:

		INSN_182EEC27F:

		System.Boolean isNaN53 = System.Single.IsNaN(0.10000000149011612) //(Single f)

		if (isNaN53 != False)
            goto INSN_182EEC2C2
        endif

		if (0.10000000149011612 <= 10)
            goto INSN_182EEC2C6
        endif

		INSN_182EEC2C2:

		INSN_182EEC2C6:

		System.Boolean isNaN54 = System.Single.IsNaN(10) //(Single f)

		if (isNaN54 != False)
            goto INSN_182EEC2DA
        endif

		if (0.10000000149011612 <= 10)
            goto INSN_182EEC2DE
        endif

		INSN_182EEC2DA:

		INSN_182EEC2DE:
		  = spellPowerModifier.
		  = spellPowerModifier.
		  = spellPowerModifier.
		  = spellPowerModifier.
		  = spellPowerModifier.
		  = spellPowerModifier.

		ProjectM.CastlePenaltyRange/StructData structData7 = spellPowerModifier.Convert()

		spellPowerModifier.Add()
		  = structData7.
		  = structData7.

		ProjectM.CastlePenaltyRange/StructData structData8 = spellPowerModifier.Convert()

		spellPowerModifier.Add()
		  = structData8.
		  = structData8.

		ProjectM.CastlePenaltyRange/StructData structData9 = spellPowerModifier.Convert()

		spellPowerModifier.Add()
		  = structData9.
		  = structData9.

		ProjectM.CastlePenaltyRange/StructData structData10 = spellPowerModifier.Convert()

		spellPowerModifier.Add()
		  = structData10.
		  = structData10.

		ProjectM.CastlePenaltyRange/StructData structData11 = spellPowerModifier.Convert()

		spellPowerModifier.Add()
		ulong local196 = 0
		  = local196.
		  = local196.

		ProjectM.CastlePenaltyRange/StructData structData12 = spellPowerModifier.Convert()

		spellPowerModifier.Add()
		  = structData12.
		  = structData12.

		ProjectM.CastlePenaltyRange/StructData structData13 = spellPowerModifier.Convert()

		spellPowerModifier.Add()
		  = structData13.
		  = structData13.

		ProjectM.CastlePenaltyRange/StructData structData14 = spellPowerModifier.Convert()

		spellPowerModifier.Add()
		  = structData14.
		  = structData14.

		ProjectM.CastlePenaltyRange/StructData structData15 = spellPowerModifier.Convert()

		spellPowerModifier.Add()
		  = structData15.
		  = structData15.

		ProjectM.CastlePenaltyRange/StructData structData16 = spellPowerModifier.Convert()

		spellPowerModifier.Add()
		ulong local207 = 0
		  = local207.
		  = local207.

		ProjectM.HeartLevelLimit/StructData structData17 = spellPowerModifier.Convert()
		System.Byte servantLimit = structData17.ServantLimit

		.Add()
		  = servantLimit.
		  = servantLimit.

		ProjectM.HeartLevelLimit/StructData structData18 = .Convert()
		System.Byte servantLimit2 = structData18.ServantLimit

		.Add()
		  = servantLimit2.
		  = servantLimit2.

		ProjectM.HeartLevelLimit/StructData structData19 = .Convert()
		System.Byte servantLimit3 = structData19.ServantLimit

		.Add()
		  = servantLimit3.
		  = servantLimit3.

		ProjectM.HeartLevelLimit/StructData structData20 = .Convert()

		.Add()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettings
	System.Boolean IsHardCore()

		if (this.BloodBoundEquipment == False)
		    return True
		endif
        
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettings
	static System.Void .cctor()
		System.String gameSettingsDefaultFolder = ProjectM.Shared.SettingsConstants.GameSettingsDefaultFolder

		System.String string = System.IO.Path.Combine(gameSettingsDefaultFolder, "ServerGameSettings") //(String path1, String path2)
		ProjectM.ServerGameSettings.DefaultPath = string
		System.String gameSettingsLocalFolder = ProjectM.Shared.SettingsConstants.GameSettingsLocalFolder

		System.String string2 = System.IO.Path.Combine(gameSettingsLocalFolder, "ServerGameSettings") //(String path1, String path2)
		 += 8
		ProjectM.ServerGameSettings.DefaultPath = string2



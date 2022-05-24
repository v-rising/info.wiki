Type: SyncedServerDebugSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedServerDebugSettings
	ProjectM.ServerDebugSettings GetSettingsFromDisk()
		ProjectM.ServerDebugSettings serverDebugSettings = new ProjectM.ServerDebugSettings()

		serverDebugSettings..ctor()
		ulong local4 = 0
		System.String localPath = ProjectM.ServerDebugSettings.LocalPath

		serverDebugSettings.LoadFromFile(localPath, local4) //(String filePath, Boolean logIfFileDoesntExist)
		return serverDebugSettings
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedServerDebugSettings
	System.Void Initialize(System.Boolean disableDebugEvents, System.Boolean adminOnlyDebugEvents, System.Boolean everyoneIsAdmin)

		if (this._Initialized == False)
		    this._Initialized = True
		    this.DisableDebugEvents = disableDebugEvents
		    this.AdminOnlyDebugEvents = adminOnlyDebugEvents
		    this.EveryoneIsAdmin = everyoneIsAdmin

		    Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Server", True) //(String name, Boolean includeInactive)

		    System.Boolean boolean = this.TryGetServerDebugSettings()

		    if (boolean != False)

		        this.ApplyFromSettings()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedServerDebugSettings
	System.Boolean TryGetServerDebugSettings(ProjectM.ServerDebugSettings& settings)

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Server", True) //(String name, Boolean includeInactive)

		System.Boolean boolean = this.TryGetServerDebugSettings(world, settings) //(World serverWorld, ServerDebugSettings& settings)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedServerDebugSettings
	System.Boolean TryGetServerDebugSettings(Unity.Entities.World serverWorld, ProjectM.ServerDebugSettings& settings)

		if (serverWorld != 0)

		    System.Boolean isCreated = serverWorld.IsCreated

		    if (isCreated != False)

		        ProjectM.ServerDebugSettingsSystem existingSystem = serverWorld.GetExistingSystem<ProjectM.ServerDebugSettingsSystem>()

		        if (existingSystem != 0)
		            ProjectM.ServerDebugSettings _ServerDebugSettings = existingSystem._ServerDebugSettings
		            settings. = _ServerDebugSettings
		            return True
		        endif
                
		        ulong local8 = 0
		        return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedServerDebugSettings
	System.Void ApplyFromSettings(ProjectM.ServerDebugSettings settings)
		System.Boolean sunDamageDisabled = settings.SunDamageDisabled
		this.SunDamageDisabled = sunDamageDisabled
		System.Boolean durabilityDisabled = settings.DurabilityDisabled
		this.DurabilityDisabled = durabilityDisabled
		System.Boolean bloodDrainDisabled = settings.BloodDrainDisabled
		this.BloodDrainDisabled = bloodDrainDisabled
		System.Boolean cooldownsDisabled = settings.CooldownsDisabled
		this.CooldownsDisabled = cooldownsDisabled
		System.Boolean buildCostsDisabled = settings.BuildCostsDisabled
		this.BuildCostsDisabled = buildCostsDisabled
		System.Boolean tutorialPopupsDisabled = settings.TutorialPopupsDisabled
		this.TutorialPopupsDisabled = tutorialPopupsDisabled
		System.Boolean allProgressionUnlocked = settings.AllProgressionUnlocked
		this.AllProgressionUnlocked = allProgressionUnlocked
		System.Boolean playersInvulernabilityEnabled = settings.PlayersInvulernabilityEnabled
		this.PlayersInvulnerabilityEnabled = playersInvulernabilityEnabled
		System.Boolean dayNightCycleDisabled = settings.DayNightCycleDisabled
		this.DayNightCycleDisabled = dayNightCycleDisabled
		System.Boolean nPCsDisabled = settings.NPCsDisabled
		this.NPCsDisabled = nPCsDisabled
		System.Boolean buildingAreaRestrictionDisabled = settings.BuildingAreaRestrictionDisabled
		this.BuildingAreaRestrictionDisabled = buildingAreaRestrictionDisabled
		System.Boolean buildingPlacementRestrictionsDisabled = settings.BuildingPlacementRestrictionsDisabled
		this.BuildingPlacementRestrictionsDisabled = buildingPlacementRestrictionsDisabled
		System.Boolean castleLimitsDisabled = settings.CastleLimitsDisabled
		this.CastleLimitsDisabled = castleLimitsDisabled
		System.Boolean freeBuildingPlacementEnabled = settings.FreeBuildingPlacementEnabled
		this.FreeBuildingPlacementEnabled = freeBuildingPlacementEnabled
		System.Boolean buildingReplacementDisabled = settings.BuildingReplacementDisabled
		this.BuildingReplacementDisabled = buildingReplacementDisabled
		System.Boolean buildingFloorTerritoryDisabled = settings.BuildingFloorTerritoryDisabled
		this.BuildingFloorTerritoryDisabled = buildingFloorTerritoryDisabled
		System.Boolean buildingEnableDebugging = settings.BuildingEnableDebugging
		this.BuildingEnableDebugging = buildingEnableDebugging
		System.Boolean allWaypointsUnlocked = settings.AllWaypointsUnlocked
		this.AllWaypointsUnlocked = allWaypointsUnlocked
		System.Boolean aggroDisabled = settings.AggroDisabled
		this.AggroDisabled = aggroDisabled
		System.Boolean useDeathSequencesInsteadOfRagdolls = settings.UseDeathSequencesInsteadOfRagdolls
		this.UseDeathSequencesInsteadOfRagdolls = useDeathSequencesInsteadOfRagdolls
		System.Boolean dropsDisabled = settings.DropsDisabled
		this.DropsDisabled = dropsDisabled
		System.Boolean dynamicCloudsDisabled = settings.DynamicCloudsDisabled
		this.DynamicCloudsDisabled = dynamicCloudsDisabled
		System.Boolean hitEffectsDisabled = settings.HitEffectsDisabled
		this.HitEffectsDisabled = hitEffectsDisabled
		System.Boolean highCastleRoofsEnabled = settings.HighCastleRoofsEnabled
		this.HighCastleRoofsEnabled = highCastleRoofsEnabled
		System.Boolean linnCastleRoofsEnabled = settings.LinnCastleRoofsEnabled
		this.LinnCastleRoofsEnabled = linnCastleRoofsEnabled
		System.Boolean useSunblockerChecksForFly = settings.UseSunblockerChecksForFly
		this.UseSunblockerChecksForFly = useSunblockerChecksForFly
		System.Boolean castleHeartBloodEssenceDisabled = settings.CastleHeartBloodEssenceDisabled
		this.CastleHeartBloodEssenceDisabled = castleHeartBloodEssenceDisabled
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedServerDebugSettings
	System.Void SetSetting(Unity.Entities.World serverWorld, ProjectM.DebugSettingType type, System.Boolean value)

		if ( <= 30)
		     += constant2
		    this.SunDamageDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.DurabilityDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.BloodDrainDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.CooldownsDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.BuildCostsDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.AllProgressionUnlocked = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.PlayersInvulnerabilityEnabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.DayNightCycleDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.NPCsDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.BuildingAreaRestrictionDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.AllWaypointsUnlocked = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.AggroDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.UseDeathSequencesInsteadOfRagdolls = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.DropsDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.TutorialPopupsDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.BuildingPlacementRestrictionsDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.Use3DHeight = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.TileCollisionDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.DynamicCollisionDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.BuildingReplacementDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.DynamicCloudsDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.HitEffectsDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.HighCastleRoofsEnabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.FeedWoundedRequirementDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.LinnCastleRoofsEnabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.FreeBuildingPlacementEnabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.BuildingFloorTerritoryDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.BuildingEnableDebugging = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.UseSunblockerChecksForFly = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.CastleHeartBloodEssenceDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		    return
		    this.CastleLimitsDisabled = value

		    this.SaveToSettingsFile(serverWorld, type, value) //(World serverWorld, DebugSettingType type, Boolean value)
		endif
        
		return
		 += 104

		if ( > 103)
            goto INSN_181C76A7A
        endif
		System.Int64 local35 =  * 0xC7694601
		  = this.
		System.Int64 local36 =  * 0xCCCCCC01

		INSN_181C76A7A:
		ulong local37 = 0
		System.Int64 local38 = 1

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Server", local38) //(String name, Boolean includeInactive)

		System.Boolean boolean = .TryGetServerDebugSettings(world, local37) //(World serverWorld, ServerDebugSettings& settings)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedServerDebugSettings
	System.Void SaveToSettingsFile(Unity.Entities.World serverWorld, ProjectM.DebugSettingType type, System.Boolean value)
		System.Int32 local4 = type.value__

		if (serverWorld != 0)

		    System.Boolean isCreated = serverWorld.IsCreated

		    if (isCreated != False)

		        ProjectM.ServerDebugSettingsSystem existingSystem = serverWorld.GetExistingSystem<ProjectM.ServerDebugSettingsSystem>()

		        if (existingSystem != 0)
		            System.Int32 local10 = local4 - 1

		            if (local10 <= 30)
		                serverWorld += constant12
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                local10. = value
		                ulong local11 = 0
		                System.Int64 local12 = 1
		                System.String localPath = ProjectM.ServerDebugSettings.LocalPath

		                value.SaveToPath(localPath, local12, local11) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedServerDebugSettings
	static ProjectM.SyncedServerDebugSettings Get(Unity.Entities.ComponentSystemBase systemBase)

		if (il2cppMethodInfo != 0)

		    System.Boolean boolean = il2cppMethodInfo.HasSingleton<ProjectM.SyncedServerDebugSettings>()

		    if (boolean != False)

		        ProjectM.SyncedServerDebugSettings singleton = .GetSingleton<ProjectM.SyncedServerDebugSettings>()
		        System.Boolean everyoneIsAdmin = singleton.EveryoneIsAdmin
		        System.Boolean allWaypointsUnlocked = singleton.AllWaypointsUnlocked
		        System.Boolean _Initialized = singleton._Initialized
		        systemBase. = constant10
		        systemBase.m_StatePtr = allWaypointsUnlocked
		        systemBase. = everyoneIsAdmin
		        systemBase. = _Initialized
		        return systemBase
		    endif
            
		    ulong local6 = 0

		    Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Server", True) //(String name, Boolean includeInactive)

		    if (world == 0)
                goto INSN_181C761EB
            endif

		    System.Boolean isCreated = world.IsCreated

		    if (isCreated == False)
                goto INSN_181C761EB
            endif

		    ProjectM.ServerDebugSettingsSystem existingSystem = world.GetExistingSystem<ProjectM.ServerDebugSettingsSystem>()

		    if (existingSystem == 0)
                goto INSN_181C761EB
            endif
		    ProjectM.ServerDebugSettings _ServerDebugSettings = existingSystem._ServerDebugSettings

		    .ApplyFromSettings(_ServerDebugSettings) //(ServerDebugSettings settings)

		    INSN_181C761EB:
		    systemBase. = local6
		    systemBase.m_StatePtr = local6
		    systemBase. = local6
		    systemBase. = local7
		    return systemBase



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedServerDebugSettings
	static ProjectM.SyncedServerDebugSettings Get(Unity.Entities.EntityManager entityManager)
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		      = .
		      = .
		      = .
		else
		    ulong local7 = 0

		    Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Server", True) //(String name, Boolean includeInactive)

		    if (world != 0)

		        System.Boolean isCreated = world.IsCreated

		        if (isCreated != False)

		            ProjectM.ServerDebugSettingsSystem existingSystem = world.GetExistingSystem<ProjectM.ServerDebugSettingsSystem>()

		            if (existingSystem != 0)
		                ProjectM.ServerDebugSettings _ServerDebugSettings = existingSystem._ServerDebugSettings

		                .ApplyFromSettings(_ServerDebugSettings) //(ServerDebugSettings settings)
		            endif
                    
		        endif
                

		        .Dispose()

		        if (local2 != 0)
                    goto INSN_181C76069
                endif
		        return constant33

		        INSN_181C76069:



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedServerDebugSettings
	static ProjectM.SyncedServerDebugSettings GetSmart(SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> serverDebugSettings)

		System.Boolean boolean = il2cppMethodInfo.HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		      = .
		      = .
		      = .
		    serverDebugSettings._SingletonQuery = constant9
		    serverDebugSettings. = 
		    serverDebugSettings. = 0
		    serverDebugSettings. = singleton
		    return serverDebugSettings
		endif
        
		ulong local3 = 0

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Server", True) //(String name, Boolean includeInactive)

		if (world == 0)
            goto INSN_181C75DB6
        endif

		System.Boolean isCreated = world.IsCreated

		if (isCreated == False)
            goto INSN_181C75DB6
        endif

		ProjectM.ServerDebugSettingsSystem existingSystem = world.GetExistingSystem<ProjectM.ServerDebugSettingsSystem>()

		if (existingSystem == 0)
            goto INSN_181C75DB6
        endif
		ProjectM.ServerDebugSettings _ServerDebugSettings = existingSystem._ServerDebugSettings

		.ApplyFromSettings(_ServerDebugSettings) //(ServerDebugSettings settings)

		INSN_181C75DB6:
		serverDebugSettings._SingletonQuery = local3
		serverDebugSettings. = local3
		serverDebugSettings. = local3
		serverDebugSettings. = local4
		return serverDebugSettings



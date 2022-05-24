Type: UnitStatsComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitStatsComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local5 = 0
		System.Single overrideSiegePower = this.OverrideSiegePower

		System.Boolean boolean = base.TryGetComponent<ProjectM.UnitLevelComponent>()

		if (boolean != False)
		    ulong local10 = 0
		    ProjectM.Unit_StatsSettings_Asset unitStatsAssetPhysicalSettings = this.UnitStatsAssetPhysicalSettings
		    System.Single overridePhysicalPower = this.OverridePhysicalPower

		    System.Single single = this.FetchStatValueFromAsset(overrideSiegePower, local10, overridePhysicalPower, unitStatsAssetPhysicalSettings) //(Single unitLevel, Single statValue, Single baseValue, Unit_StatsSettings_Asset statsAsset)
		    ProjectM.Unit_StatsSettings_Asset unitStatsAssetSpellSettings = this.UnitStatsAssetSpellSettings
		    ulong local15 = 0
		    System.Single overrideSpellPower = this.OverrideSpellPower
		    local4 = single

		    System.Single single2 = this.FetchStatValueFromAsset(overrideSiegePower, local15, overrideSpellPower, unitStatsAssetSpellSettings) //(Single unitLevel, Single statValue, Single baseValue, Unit_StatsSettings_Asset statsAsset)
		    ProjectM.Unit_StatsSettings_Asset unitStatsAssetResourceSettings = this.UnitStatsAssetResourceSettings
		    ulong local19 = 0
		    System.Single overrideResourcePower = this.OverrideResourcePower
		    local6 = single2

		    System.Single single3 = this.FetchStatValueFromAsset(overrideSiegePower, local19, overrideResourcePower, unitStatsAssetResourceSettings) //(Single unitLevel, Single statValue, Single baseValue, Unit_StatsSettings_Asset statsAsset)
		    ProjectM.Unit_StatsSettings_Asset unitStatsAssetSiegeSettings = this.UnitStatsAssetSiegeSettings
		    ulong local23 = 0
		    System.Single overrideSiegePower2 = this.OverrideSiegePower
		    local7 = single3

		    System.Single single4 = this.FetchStatValueFromAsset(overrideSiegePower, local23, overrideSiegePower2, unitStatsAssetSiegeSettings) //(Single unitLevel, Single statValue, Single baseValue, Unit_StatsSettings_Asset statsAsset)
		    overrideSiegePower = single4
		endif
        

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.Create()
		local4 = local6
		System.UInt16 _Identifier = modifiableFloat._Identifier

		ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.Create()
		local4 = local7

		ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.Create()
		local4 = overrideSiegePower

		ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableInt modifiableInt = ProjectM.ModifiableInt.Create()

		ProjectM.ModifiableInt modifiableInt2 = ProjectM.ModifiableInt.Create()

		ProjectM.ModifiableInt modifiableInt3 = ProjectM.ModifiableInt.Create()

		ProjectM.ModifiableInt modifiableInt4 = ProjectM.ModifiableInt.Create()

		ProjectM.ModifiableInt modifiableInt5 = ProjectM.ModifiableInt.Create()

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.Create()
		System.UInt16 _Identifier2 = modifiableFloat10._Identifier

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.Create()
		System.UInt16 _Identifier3 = modifiableFloat11._Identifier

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.Create()
		System.UInt16 _Identifier4 = modifiableFloat12._Identifier

		ProjectM.ModifiableFloat modifiableFloat13 = ProjectM.ModifiableFloat.Create()
		System.UInt16 _Identifier5 = modifiableFloat13._Identifier

		ProjectM.ModifiableFloat modifiableFloat14 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat15 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat16 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat17 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat18 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat19 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat20 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat21 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat22 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat23 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat24 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat25 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat26 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat27 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat28 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat29 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat30 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat31 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat32 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat33 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat34 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat35 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat36 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create()
		ulong local147 = 0

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.Create()

		ProjectM.ModifiableFloat modifiableFloat37 = ProjectM.ModifiableFloat.Create()

		if (boolean != False)
            goto INSN_180FE3B90
        endif

		System.Boolean boolean2 = .AddComponentData<ProjectM.UnitStats>(entity, local147) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitStatsComponent
	System.Single FetchStatValueFromAsset(System.Single unitLevel, System.Single statValue, System.Single baseValue, ProjectM.Unit_StatsSettings_Asset statsAsset)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local7 = 0
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean != False)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)
		          = local5.

		        if (boolean2 == this.UnitBaseStatsType)
		            System.Single local14 = unitLevel / 100
		              = local5.
		              = boolean2.
		            unitLevel = local14

		            System.Single single = .Evaluate(unitLevel) //(Single time)

		            System.Single single2 = Unity.Mathematics.math.clamp(single, local7, 1) //(Single x, Single a, Single b)
		              = local5.
		        else
		        endif
                

		        .Dispose()

		        if (local20 != 0)
                    goto INSN_180FE3EAF
                endif
		    endif
            
		    statValue = baseValue
		    return statValue
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_180FE3EAF:



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitStatsComponent
	System.Void .ctor()
		this.ResourceYieldModifier = 1
		this.ReducedResourceDurabilityLoss = 1
		this.PassiveHealthRegen = 1
		this.PhysicalCriticalStrikeDamage = 2
		this.SpellCriticalStrikeDamage = 2
		this.AttackSpeed = 1
		this.PrimaryAttackSpeed = 1
		this.DamageVsUndeads = 1
		this.DamageVsHumans = 1
		this.DamageVsDemons = 1
		this.DamageVsMechanical = 1
		this.DamageVsBeasts = 1
		this.DamageVsCastleObjects = 1
		this.DamageVsPlayerVampires = 1
		this.DamageVsWood = 1
		this.DamageVsMineral = 1
		this.DamageVsVegetation = 1
		this.DamageVsLightArmor = 1
		this.DamageVsHeavyArmor = 1
		this.DamageVsMagic = 1
		this.HealthRecovery = 1

		base..ctor()
		return



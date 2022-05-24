Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c
	static System.Void .cctor()
		ProjectM.UI.PlayHostMenuView/<>c enumeratorInstance = new ProjectM.UI.PlayHostMenuView/<>c()

		enumeratorInstance..ctor()
		ProjectM.UI.PlayHostMenuView/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c
	System.Int32 <Init_HostSavedServer>b__108_0(ProjectM.SaveFileData a, ProjectM.SaveFileData b)
		System.DateTime time = a.Time

		System.Int32 int32 = .CompareTo(time) //(DateTime value)

		if (int32 == 0)
		    System.String name = a.Name
		    System.String name2 = b.Name

		    System.Int32 int322 = name.CompareTo(name2) //(String strB)
		endif
        
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c
	StunLocalization.LocalizationKey <Init_CustomSettings>b__118_1(GameBalanceSettingsMapping/TimeZoneNameMapping x)
		this. = 0
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c
	StunLocalization.LocalizationKey <Init_CustomSettings>b__118_3(GameBalanceSettingsMapping/DeathContainerNameMapping x)
		this. = 0
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c
	StunLocalization.LocalizationKey <Init_CustomSettings>b__118_5(GameBalanceSettingsMapping/PvPProtectionModeMapping x)
		this. = 0
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c
	StunLocalization.LocalizationKey <Init_CustomSettings>b__118_9(GameBalanceSettingsMapping/PlayerDamageModeMapping x)
		this. = 0
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c
	StunLocalization.LocalizationKey <Init_CustomSettings>b__118_13(GameBalanceSettingsMapping/CastleDestroyModeMapping x)
		this. = 0
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c
	StunLocalization.LocalizationKey <Init_CustomSettings>b__118_15(GameBalanceSettingsMapping/BloodFountainDestroyModeMapping x)
		this. = 0
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c
	StunLocalization.LocalizationKey <Init_CustomSettings>b__118_20(GameBalanceSettingsMapping/SiegeWeaponHealthMapping x)
		this. = 0
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c
	StunLocalization.LocalizationKey <Init_CustomSettings>b__118_27(GameBalanceSettingsMapping/RelicTypeMapping x)
		this. = 0
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c
	System.Int32 <Init_CustomSettings>b__118_80(ProjectM.PrefabGuidComponent x)

		System.Boolean boolean = x.TryGetComponent<ProjectM.UnitLevelComponent>()

		if (boolean != False)
		      = local2.
		    return local2
		endif
        
		ulong local4 = 0
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c
	StunLocalization.LocalizationKey <Init_CustomSettings>b__118_83(GameBalanceSettingsMapping/ItemSetMapping x)
		this. = 0
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c
	StunLocalization.LocalizationKey <Init_CustomSettings>b__118_86(GameBalanceSettingsMapping/ItemSetMapping x)
		this. = 0
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayHostMenuView/<>c
	System.String <AddSelector>b__138_0(StunLocalization.LocalizationKey x)

		System.String string = StunLocalization.Localization.Get()
		return string



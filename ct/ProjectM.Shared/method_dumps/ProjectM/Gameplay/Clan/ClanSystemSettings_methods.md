Type: ClanSystemSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystemSettings
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystemSettings
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Stunlock.Fmod.FmodEventGuid fmodEventGuid = .ToFmodEventGuid()

		Stunlock.Fmod.FmodEventGuid fmodEventGuid2 = .ToFmodEventGuid()

		Stunlock.Fmod.FmodEventGuid fmodEventGuid3 = .ToFmodEventGuid()

		Stunlock.Fmod.FmodEventGuid fmodEventGuid4 = .ToFmodEventGuid()

		Stunlock.Fmod.FmodEventGuid fmodEventGuid5 = .ToFmodEventGuid()

		Stunlock.Fmod.FmodEventGuid fmodEventGuid6 = .ToFmodEventGuid()

		Stunlock.Fmod.FmodEventGuid fmodEventGuid7 = .ToFmodEventGuid()
		StunLocalization.LocalizationKey castleAttacked = this.CastleAttacked
		StunLocalization.LocalizationKey newSiegeWeapon = this.NewSiegeWeapon

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()

		System.Boolean boolean = _Guid.AddComponentData<ProjectM.PrefabGUID>()
		ulong local53 = 0

		System.Boolean boolean2 = _Guid.AddComponentData<Unity.Entities.Prefab>(entity, local53) //(Entity entity, T componentData)
		_Guid. = castleAttacked
		_Guid. = newSiegeWeapon
		_Guid. = castleAttacked
		_Guid. = newSiegeWeapon
		_Guid. = castleAttacked
		_Guid. = newSiegeWeapon
		_Guid. = castleAttacked
		_Guid. = newSiegeWeapon

		if (_Guid == 0)
		    _Guid. = castleAttacked
		    _Guid.m_stringLength = newSiegeWeapon
		    _Guid. = castleAttacked
		    _Guid. = newSiegeWeapon

		    System.Boolean boolean3 = _Guid.AddComponentData<ProjectM.Gameplay.Clan.ClanSystemSettingsComponent>(entity, local53) //(Entity entity, T componentData)

		    System.String name = base.name

		    System.String string = System.String.Concat("(ClanSystemSettingsComponent) ", name) //(String str0, String str1)

		    ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()

		    GameDataConversionUtilities.RegisterPrefab()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystemSettings
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystemSettings
	System.Void .ctor()

		base..ctor()
		return



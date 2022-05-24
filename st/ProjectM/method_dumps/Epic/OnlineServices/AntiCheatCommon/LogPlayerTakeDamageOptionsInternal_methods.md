Type: LogPlayerTakeDamageOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_VictimPlayerHandle(System.IntPtr value)
		this.m_VictimPlayerHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_VictimPlayerPosition(Epic.OnlineServices.AntiCheatCommon.Vec3f value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.Vec3fInternal, Epic.OnlineServices.AntiCheatCommon.Vec3f>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_VictimPlayerViewRotation(Epic.OnlineServices.AntiCheatCommon.Quat value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.QuatInternal, Epic.OnlineServices.AntiCheatCommon.Quat>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_AttackerPlayerHandle(System.IntPtr value)
		this.m_AttackerPlayerHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_AttackerPlayerPosition(Epic.OnlineServices.AntiCheatCommon.Vec3f value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.Vec3fInternal, Epic.OnlineServices.AntiCheatCommon.Vec3f>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_AttackerPlayerViewRotation(Epic.OnlineServices.AntiCheatCommon.Quat value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.QuatInternal, Epic.OnlineServices.AntiCheatCommon.Quat>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_IsHitscanAttack(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_HasLineOfSight(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_IsCriticalHit(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_HitBoneId_DEPRECATED(System.UInt32 value)
		this.m_HitBoneId_DEPRECATED = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_DamageTaken(System.Single value)
		this.m_DamageTaken = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_HealthRemaining(System.Single value)
		this.m_HealthRemaining = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_DamageSource(Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageSource value)
		this.m_DamageSource = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_DamageType(Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageType value)
		this.m_DamageType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_DamageResult(Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageResult value)
		this.m_DamageResult = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_PlayerUseWeaponData(Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal, Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_TimeSincePlayerUseWeaponMs(System.UInt32 value)
		this.m_TimeSincePlayerUseWeaponMs = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void set_DamagePosition(Epic.OnlineServices.AntiCheatCommon.Vec3f value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.Vec3fInternal, Epic.OnlineServices.AntiCheatCommon.Vec3f>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptions other)

		if (other != 0)
		    System.IntPtr VictimPlayerHandle = other.<VictimPlayerHandle>k__BackingField
		    this.m_VictimPlayerHandle = VictimPlayerHandle
		    Epic.OnlineServices.AntiCheatCommon.Vec3f VictimPlayerPosition = other.<VictimPlayerPosition>k__BackingField

		    this.VictimPlayerPosition = VictimPlayerPosition
		    Epic.OnlineServices.AntiCheatCommon.Quat VictimPlayerViewRotation = other.<VictimPlayerViewRotation>k__BackingField

		    this.VictimPlayerViewRotation = VictimPlayerViewRotation
		    System.IntPtr AttackerPlayerHandle = other.<AttackerPlayerHandle>k__BackingField
		    this.m_AttackerPlayerHandle = AttackerPlayerHandle
		    Epic.OnlineServices.AntiCheatCommon.Vec3f AttackerPlayerPosition = other.<AttackerPlayerPosition>k__BackingField

		    this.AttackerPlayerPosition = AttackerPlayerPosition
		    Epic.OnlineServices.AntiCheatCommon.Quat AttackerPlayerViewRotation = other.<AttackerPlayerViewRotation>k__BackingField

		    this.AttackerPlayerViewRotation = AttackerPlayerViewRotation

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    local12 = local15

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    local12 = local18

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 HitBoneId_DEPRECATED = other.<HitBoneId_DEPRECATED>k__BackingField
		    this.m_HitBoneId_DEPRECATED = HitBoneId_DEPRECATED
		    System.Single DamageTaken = other.<DamageTaken>k__BackingField
		    this.m_DamageTaken = DamageTaken
		    System.Single HealthRemaining = other.<HealthRemaining>k__BackingField
		    this.m_HealthRemaining = HealthRemaining
		    Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageSource DamageSource = other.<DamageSource>k__BackingField
		    this.m_DamageSource = DamageSource
		    Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageType DamageType = other.<DamageType>k__BackingField
		    this.m_DamageType = DamageType
		    Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerTakeDamageResult DamageResult = other.<DamageResult>k__BackingField
		    this.m_DamageResult = DamageResult
		    Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData PlayerUseWeaponData = other.<PlayerUseWeaponData>k__BackingField

		    this.PlayerUseWeaponData = PlayerUseWeaponData
		    System.UInt32 TimeSincePlayerUseWeaponMs = other.<TimeSincePlayerUseWeaponMs>k__BackingField
		    this.m_TimeSincePlayerUseWeaponMs = TimeSincePlayerUseWeaponMs
		    Epic.OnlineServices.AntiCheatCommon.Vec3f DamagePosition = other.<DamagePosition>k__BackingField

		    this.DamagePosition = DamagePosition
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean8 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return



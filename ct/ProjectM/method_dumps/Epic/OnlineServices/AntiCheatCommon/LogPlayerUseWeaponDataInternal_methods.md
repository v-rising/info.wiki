Type: LogPlayerUseWeaponDataInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal
	System.IntPtr get_PlayerHandle()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal
	System.Void set_PlayerHandle(System.IntPtr value)
		this.m_PlayerHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal
	Epic.OnlineServices.AntiCheatCommon.Vec3f get_PlayerPosition()
		System.IntPtr m_PlayerPosition = this.m_PlayerPosition

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.AntiCheatCommon.Vec3fInternal, Epic.OnlineServices.AntiCheatCommon.Vec3f>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal
	System.Void set_PlayerPosition(Epic.OnlineServices.AntiCheatCommon.Vec3f value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.Vec3fInternal, Epic.OnlineServices.AntiCheatCommon.Vec3f>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal
	Epic.OnlineServices.AntiCheatCommon.Quat get_PlayerViewRotation()
		System.IntPtr m_PlayerViewRotation = this.m_PlayerViewRotation

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.AntiCheatCommon.QuatInternal, Epic.OnlineServices.AntiCheatCommon.Quat>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal
	System.Void set_PlayerViewRotation(Epic.OnlineServices.AntiCheatCommon.Quat value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.QuatInternal, Epic.OnlineServices.AntiCheatCommon.Quat>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal
	System.Boolean get_IsPlayerViewZoomed()
		System.Int32 m_IsPlayerViewZoomed = this.m_IsPlayerViewZoomed

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal
	System.Void set_IsPlayerViewZoomed(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal
	System.Boolean get_IsMeleeAttack()
		System.Int32 m_IsMeleeAttack = this.m_IsMeleeAttack

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal
	System.Void set_IsMeleeAttack(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal
	System.String get_WeaponName()
		System.IntPtr m_WeaponName = this.m_WeaponName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal
	System.Void set_WeaponName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal
	System.Void Set(Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData other)

		if (other != 0)
		    System.IntPtr PlayerHandle = other.<PlayerHandle>k__BackingField
		    this.m_PlayerHandle = PlayerHandle
		    Epic.OnlineServices.AntiCheatCommon.Vec3f PlayerPosition = other.<PlayerPosition>k__BackingField

		    this.PlayerPosition = PlayerPosition
		    Epic.OnlineServices.AntiCheatCommon.Quat PlayerViewRotation = other.<PlayerViewRotation>k__BackingField

		    this.PlayerViewRotation = PlayerViewRotation

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    local7 = local10

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return



Type: LogPlayerUseWeaponData


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
	System.IntPtr get_PlayerHandle()
		System.IntPtr PlayerHandle = this.<PlayerHandle>k__BackingField
		return PlayerHandle



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
	System.Void set_PlayerHandle(System.IntPtr value)
		this.<PlayerHandle>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
	Epic.OnlineServices.AntiCheatCommon.Vec3f get_PlayerPosition()
		Epic.OnlineServices.AntiCheatCommon.Vec3f PlayerPosition = this.<PlayerPosition>k__BackingField
		return PlayerPosition



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
	System.Void set_PlayerPosition(Epic.OnlineServices.AntiCheatCommon.Vec3f value)
		this.<PlayerPosition>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
	Epic.OnlineServices.AntiCheatCommon.Quat get_PlayerViewRotation()
		Epic.OnlineServices.AntiCheatCommon.Quat PlayerViewRotation = this.<PlayerViewRotation>k__BackingField
		return PlayerViewRotation



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
	System.Void set_PlayerViewRotation(Epic.OnlineServices.AntiCheatCommon.Quat value)
		this.<PlayerViewRotation>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
	System.Boolean get_IsPlayerViewZoomed()
		System.Boolean IsPlayerViewZoomed = this.<IsPlayerViewZoomed>k__BackingField
		return IsPlayerViewZoomed



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
	System.Void set_IsPlayerViewZoomed(System.Boolean value)
		this.<IsPlayerViewZoomed>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
	System.Boolean get_IsMeleeAttack()
		System.Boolean IsMeleeAttack = this.<IsMeleeAttack>k__BackingField
		return IsMeleeAttack



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
	System.Void set_IsMeleeAttack(System.Boolean value)
		this.<IsMeleeAttack>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
	System.String get_WeaponName()
		System.String WeaponName = this.<WeaponName>k__BackingField
		return WeaponName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
	System.Void set_WeaponName(System.String value)
		this.<WeaponName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
	System.Void Set(System.Nullable`1<Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponDataInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.AntiCheatCommon.Vec3fInternal, Epic.OnlineServices.AntiCheatCommon.Vec3f>()
		    this.<PlayerPosition>k__BackingField = other

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.AntiCheatCommon.QuatInternal, Epic.OnlineServices.AntiCheatCommon.Quat>()
		    this.<PlayerViewRotation>k__BackingField = other

		    T value4 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<IsPlayerViewZoomed>k__BackingField = boolean3

		    T value5 = .Value
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<IsMeleeAttack>k__BackingField = boolean4

		    T value6 = .Value

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<WeaponName>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182EF9789
            endif
		endif
        

		this.Set()
		return

		INSN_182EF9789:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
	System.Void .ctor()

		base..ctor()
		return



Type: LogPlayerTickOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptionsInternal
	System.Void set_PlayerHandle(System.IntPtr value)
		this.m_PlayerHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptionsInternal
	System.Void set_PlayerPosition(Epic.OnlineServices.AntiCheatCommon.Vec3f value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.Vec3fInternal, Epic.OnlineServices.AntiCheatCommon.Vec3f>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptionsInternal
	System.Void set_PlayerViewRotation(Epic.OnlineServices.AntiCheatCommon.Quat value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.QuatInternal, Epic.OnlineServices.AntiCheatCommon.Quat>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptionsInternal
	System.Void set_IsPlayerViewZoomed(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptionsInternal
	System.Void set_PlayerHealth(System.Single value)
		this.m_PlayerHealth = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptionsInternal
	System.Void set_PlayerMovementState(Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerMovementState value)
		this.m_PlayerMovementState = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptions other)

		if (other != 0)
		    System.IntPtr PlayerHandle = other.<PlayerHandle>k__BackingField
		    this.m_PlayerHandle = PlayerHandle
		    Epic.OnlineServices.AntiCheatCommon.Vec3f PlayerPosition = other.<PlayerPosition>k__BackingField

		    this.PlayerPosition = PlayerPosition
		    Epic.OnlineServices.AntiCheatCommon.Quat PlayerViewRotation = other.<PlayerViewRotation>k__BackingField

		    this.PlayerViewRotation = PlayerViewRotation

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Single PlayerHealth = other.<PlayerHealth>k__BackingField
		    this.m_PlayerHealth = PlayerHealth
		    Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonPlayerMovementState PlayerMovementState = other.<PlayerMovementState>k__BackingField
		    this.m_PlayerMovementState = PlayerMovementState
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return



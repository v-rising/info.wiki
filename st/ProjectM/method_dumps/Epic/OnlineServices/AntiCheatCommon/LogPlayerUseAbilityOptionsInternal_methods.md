Type: LogPlayerUseAbilityOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseAbilityOptionsInternal
	System.Void set_PlayerHandle(System.IntPtr value)
		this.m_PlayerHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseAbilityOptionsInternal
	System.Void set_AbilityId(System.UInt32 value)
		this.m_AbilityId = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseAbilityOptionsInternal
	System.Void set_AbilityDurationMs(System.UInt32 value)
		this.m_AbilityDurationMs = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseAbilityOptionsInternal
	System.Void set_AbilityCooldownMs(System.UInt32 value)
		this.m_AbilityCooldownMs = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseAbilityOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatCommon.LogPlayerUseAbilityOptions other)

		if (other != 0)
		    System.IntPtr PlayerHandle = other.<PlayerHandle>k__BackingField
		    this.m_PlayerHandle = PlayerHandle
		    System.UInt32 AbilityId = other.<AbilityId>k__BackingField
		    this.m_AbilityId = AbilityId
		    System.UInt32 AbilityDurationMs = other.<AbilityDurationMs>k__BackingField
		    this.m_AbilityDurationMs = AbilityDurationMs
		    System.UInt32 AbilityCooldownMs = other.<AbilityCooldownMs>k__BackingField
		    this.m_AbilityCooldownMs = AbilityCooldownMs
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseAbilityOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_PlayerHandle = local2
		          = other.
		        this.m_AbilityId = local2
		          = other.
		        this.m_AbilityDurationMs = local2
		          = other.
		        this.m_AbilityCooldownMs = local2
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseAbilityOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return



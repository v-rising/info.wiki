Type: LogPlayerSpawnOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerSpawnOptionsInternal
	System.Void set_SpawnedPlayerHandle(System.IntPtr value)
		this.m_SpawnedPlayerHandle = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerSpawnOptionsInternal
	System.Void set_TeamId(System.UInt32 value)
		this.m_TeamId = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerSpawnOptionsInternal
	System.Void set_CharacterId(System.UInt32 value)
		this.m_CharacterId = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerSpawnOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatCommon.LogPlayerSpawnOptions other)

		if (other != 0)
		    System.IntPtr SpawnedPlayerHandle = other.<SpawnedPlayerHandle>k__BackingField
		    this.m_SpawnedPlayerHandle = SpawnedPlayerHandle
		    System.UInt32 TeamId = other.<TeamId>k__BackingField
		    this.m_TeamId = TeamId
		    System.UInt32 CharacterId = other.<CharacterId>k__BackingField
		    this.m_CharacterId = CharacterId
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerSpawnOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_SpawnedPlayerHandle = local2
		          = other.
		        this.m_TeamId = local2
		          = other.
		        this.m_CharacterId = local2
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerSpawnOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return



Type: SettingsConstants


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsConstants
	static System.Void .cctor()
		ulong local0 = 0

		System.String streamingAssetsPath = UnityEngine.Application.streamingAssetsPath

		System.String string = System.IO.Path.Combine(streamingAssetsPath, "Settings") //(String path1, String path2)
		ProjectM.Shared.SettingsConstants.GameSettingsDefaultFolder = string
		ulong local4 = 0

		System.String persistentDataPath = ProjectM.StunApplication.persistentDataPath

		System.String string2 = System.IO.Path.Combine(persistentDataPath, "Settings") //(String path1, String path2)
		 += 8
		ProjectM.Shared.SettingsConstants.GameSettingsDefaultFolder = string2
		System.Int64 local8 = 1
		System.String[] local9 = new System.String[1]
		ulong local10 = 0

		System.String dataPath = UnityEngine.Application.dataPath

		if (dataPath != 0)

		    if (dataPath == 0)
                goto INSN_180BCE8D3
            endif
		endif
        
		local9[0] = dataPath

		System.String string3 = System.IO.Path.Combine(local9) //(String[] paths)
		 += 16
		ProjectM.Shared.SettingsConstants.GameSettingsDefaultFolder = string3
		System.String gameSettingsLocalFolder = ProjectM.Shared.SettingsConstants.GameSettingsLocalFolder
		 += 24
		ProjectM.Shared.SettingsConstants.GameSettingsDefaultFolder = gameSettingsLocalFolder
		throw new System.NullReferenceException()

		INSN_180BCE8D3:



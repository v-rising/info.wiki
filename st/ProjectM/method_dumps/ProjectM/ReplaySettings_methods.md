Type: ReplaySettings


	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaySettings
	System.Void .ctor()
		this.Width = 1920
		this.Height = 1080
		this.Framerate = 60
		this.VideoBitrate = 145000000
		this.EncodeAudio = True
		this.AudioBitrate = 192000
		this.Uncompressed = True
		ulong local1 = 0
		System.String sETTINGS_PATH = ProjectM.ReplaySettings.SETTINGS_PATH

		base..ctor(sETTINGS_PATH, True, local1) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaySettings
	static System.Void .cctor()
		System.String gameSettingsDefaultFolder = ProjectM.Shared.SettingsConstants.GameSettingsDefaultFolder

		System.String string = System.IO.Path.Combine(gameSettingsDefaultFolder, "ReplaySettings") //(String path1, String path2)
		ProjectM.ReplaySettings.SETTINGS_PATH = string



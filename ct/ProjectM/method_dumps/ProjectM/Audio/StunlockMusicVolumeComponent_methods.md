Type: StunlockMusicVolumeComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StunlockMusicVolumeComponent
	System.Void .ctor()
		UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockMusicAmbienceAsset> volumeParameter = new UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockMusicAmbienceAsset>()

		volumeParameter..ctor()
		this.Asset = volumeParameter

		base..ctor()
		this.<displayName>k__BackingField = "Play Music"



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StunlockMusicVolumeComponent
	System.String ToString()
		UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockMusicAmbienceAsset> asset = this.Asset

		System.String string = System.String.Format("Music Asset: {0}", asset) //(String format, Object arg0)
		return string



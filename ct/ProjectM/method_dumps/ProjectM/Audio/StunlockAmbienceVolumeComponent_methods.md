Type: StunlockAmbienceVolumeComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StunlockAmbienceVolumeComponent
	System.Void .ctor()
		UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockMusicAmbienceAsset> volumeParameter = new UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockMusicAmbienceAsset>()

		volumeParameter..ctor()
		this.Asset = volumeParameter
		UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockIndoorAmbienceAsset> volumeParameter2 = new UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockIndoorAmbienceAsset>()

		volumeParameter2..ctor()
		this.IndoorAsset = volumeParameter2

		base..ctor()
		this.<displayName>k__BackingField = "Play Ambience"



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StunlockAmbienceVolumeComponent
	System.String ToString()
		UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockIndoorAmbienceAsset> indoorAsset = this.IndoorAsset
		UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockMusicAmbienceAsset> asset = this.Asset

		System.String string = System.String.Format("Ambience Asset: {0} Indoor Asset: {1}", asset, indoorAsset) //(String format, Object arg0, Object arg1)
		return string



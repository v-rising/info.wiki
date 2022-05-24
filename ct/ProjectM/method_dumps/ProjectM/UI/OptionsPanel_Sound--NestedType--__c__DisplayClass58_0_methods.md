Type: <>c__DisplayClass58_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound/<>c__DisplayClass58_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound/<>c__DisplayClass58_0
	System.Single <AddVcaVolumeSlider>b__0()
		ProjectM.UI.OptionsPanel_Sound <>4__this = this.<>4__this
		System.Guid vcaGuid = this.vcaGuid

		System.Single vcaVolume = <>4__this.GetVcaVolume(vcaGuid) //(Guid vcaGuid)
		return vcaVolume
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound/<>c__DisplayClass58_0
	System.Void <AddVcaVolumeSlider>b__1(System.Single vol)
		ProjectM.UI.OptionsPanel_Sound <>4__this = this.<>4__this
		System.Guid vcaGuid = this.vcaGuid

		<>4__this.SetVcaVolume(vcaGuid, vol) //(Guid vcaGuid, Single newValue)
		UnityEngine.Events.UnityAction`1<System.Single> applySetting = this.applySetting

		if (applySetting != 0)

		    applySetting.Invoke()
		endif
        
		return
		throw new System.NullReferenceException()



Type: <>c__DisplayClass57_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound/<>c__DisplayClass57_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound/<>c__DisplayClass57_0
	System.Single <AddBusVolumeSlider>b__0()
		ProjectM.UI.OptionsPanel_Sound <>4__this = this.<>4__this
		System.Guid busGuid = this.busGuid

		System.Single busVolume = <>4__this.GetBusVolume(busGuid) //(Guid busGuid)
		return busVolume
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound/<>c__DisplayClass57_0
	System.Void <AddBusVolumeSlider>b__1(System.Single vol)
		ProjectM.UI.OptionsPanel_Sound <>4__this = this.<>4__this
		System.Guid busGuid = this.busGuid

		<>4__this.SetBusVolume(busGuid, vol) //(Guid busGuid, Single newValue)
		UnityEngine.Events.UnityAction`1<System.Single> applySetting = this.applySetting

		if (applySetting != 0)

		    applySetting.Invoke()
		endif
        
		return
		throw new System.NullReferenceException()



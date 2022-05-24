Type: SetDebugSettingEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetDebugSettingEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetDebugSettingEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Boolean boolean = netBuffer.ReadBoolean()
		this.Value = boolean

		System.Int32 int32 = netBuffer.ReadInt32()
		this.SettingType = int32
		return


